Introduction
============

Distributed power production has the potential to solve many problems related
to sustainable power production. Technologies like solar and wind power are
attractive power generation alternatives, but they both have the drawback that
production is intermittent, depending on the current weather conditions.

In addition, power demand peaks during certain times of the day, especially in
the evening, placing a large demand on the grid, which wind and solar have
difficulties adapting to. This problem can be solved to some extent by using
batteries that can be charged during times of high production and/or low
demand, and then discharged during times of low production and/or high demand.

But even if batteries can solve the mismatch between supply and demand, a
centralized model still has several disadvantages. There is a single point
(or a small number of points) of failure, making the grid less reliable.
It's inefficient to distribute electricity from a central location to remote
consumers. The brnut of extreme peaks in demand also has to be borne by the
central component.

An analogy can be made to modern cellular networks contrasted with traditional
radio transmission. Having a single transmitter that is responsible for covering
a large area means that it has to be extremely powerful, compared to many small
transmitters that only have to cover a small area each. A small number of cells
can also fail while leaving the rest of the network operational.

By incorporating power production from residences (such as those with solar
panels and/or wind turbines on their roofs), the grid can be, at least partly,
decentralized. To be effective, this requires a smarter grid that is able to
coordinate supply and demand.

Green Lean Electrics
--------------------

Green Lean Electrics envision a system where some consumers of electricity are
also producers (prosumers). They have asked us to design a system that
simulates a grid with a population of prosumers and regular consumers, as well
as a power plant that can be controlled by a plant manager. In addition, the
system should allow prosumers and plant managers to login to the system to
monitor and control their participation.

### Prosumers

A home owner can have some electricity production capability (i.e., a wind
turbine) and some storage capability (i.e., a battery) that acts as a buffer.
Excess production can be sold to the grid or used to charge the battery (or a
combination of both).  During times of underproduction, the power demand can be
satisfied by buying electricity from the grid or by discharging the battery (or
a combination of both).

### Manager

The manager is very similar to the prosumer in the sense that the managed power
plant has some production and storage capacity, and that the battery can be used
to store excess production or satisfy demand from the grid.

In particular, the power plant can have a significant transition time and may
not be able to react quickly to sudden changes in demand. So the battery may
have to be used to bridge the gap between changes in demand and startup time.

### Simulation

Rather than immediately deploying the system on the real grid, it is run in a
simulated environment. The simulation primarily simulates the consumption and
production behavior of consumers and producers, as well as the operation of the
power plant. The production of prosumers in turn depends on the current weather.

So the developed system relies on simulation of:

- the weather, which primarily determines the production of prosumers
- the electricity demand, which depends on the time of day
- the electricity price, which depends on the net demand
- prosumer behavior in terms of choosing how to use their batteries
- the manager/power plant behavior in terms of turning the plant on/off and how
  to use the battery.

### Requirements

1. Prosumers and managers should be able to create an account.
2. Prosumers and managers should be able to login to their account.
3. When logged in, prosumers should be able to see
  1. the current weather conditions
  2. the current electricity price
  3. their current power production
  4. their current power consumption
  5. their net production
  6. the current battery state
  7. these values should be refreshed at a rate of at least 0.1 Hz.
4. When logged in, prosumers should be able to set
  1. the ratio determining how much of the excess electricity should be sold vs stored when overproducing
  2. the ratio determining how much electricity to buy or discharge from the battery when underproducing
5. When logged in, the manager
  1. ...

TODO: more requirements


Method
======

TODO: some intro here

High-Level Architecture
-----------------------

At the highest level, the system consists of two separate services and a
database. One service runs the simulation. The other service serves the
prosumer and manager web application front ends and uses the simulator service
and database to implement the back end for those front ends.

This positions the architecture somewhere between a monolithic and a
micro-service architecture.

Both services expose their functionality as a GraphQL API.

Especially the simulation could straightforwardly be subdivided further into
multiple services. In particular, the simulation of weather would be a good
candidate for a separate service.

While breaking components up into smaller services has the typical advantages
of greater modularity (such as increased flexibility due to looser coupling),
replacing local function calls with network-based API calls carries an overhead
with it both in terms of complexity and performance.

A major factor determining the architecture is a side effect of how the
implementation work was distributed during development, but we also consider
that this architecture is a reasonable trade-off between a monolithic vs
micro service architecture.

One consideration that makes the simulation particularly appropriate to split
off into a separate service is that most of the information it provides is a
function of time, which means that it inherently is fairly independent.
This is particularly relevant when considering how to save or restore state
in the context of crashes or maintenance.


Web API
-------

The alternatives we considered were REST (REpresentational State Transfer) and
GraphQL (Graph Query Language).

The real reason for choosing GraphQL was twofold. It was an unfamiliar
technology and therefore an exciting learning opportunity. In addition, GraphQL
seemed to be easier to use well. But here we will discuss some more objective
reasons why one or the other may be an appropriate choice.

### REST vs GraphQL

It is trivial to expose a collection of endpoints that merely make it possible
to use some URLs to fetch certain information, and other URLs to modify certain
information. This is easily done by defining suitable handlers for GET and POST
requests to different URLs.

The technology required for this is very primitive, and the barrier to entry is
minimal. However, such naive approaches to API design are often called "RESTish",
since they only resemble REST on the surface.

Ultimately, both REST and GraphQL APIs define a graph. There is some way to
obtain information, and, given that information, other information can be
obtained, etc.

The way the graph is defined by even a carefully designed REST API tends to
result in either over- or underfetching. To be flexible, a good REST API should
define some starting point that returns information about further actions that
can be performed. This allows the client to expand one node of the graph at a
time.  While the advantage of this is flexibility - allowing the client to make
decisions about how to traverse the graph and which information to request - it
requires multiple requests where each one may return only a small amount of
information.

A way to avoid a large number of round trips is to return larger chunks of
information. In other words, a larger subgraph is returned rather than just one
node at a time. The client can then traverse the retrieved (sub)graph locally.
However, this means that more information than necessary may be returned, which
is called overfetching.

Over- and underfetching are common problems with REST because the granularity
of requests/responses has to be largely fixed when the API is designed, based
on assumptions about the kinds of requests clients are likely to perform.

GraphQL offers a solution to this problem by allowing the client to request
exactly the information that is relevant. So the granularity can be arbitrarily
chosen by the client.  In other words, clients do not retrieve a graph by making
repeated requests (or receive a predefined sub graph as a large chunk) but
instead describe exactly the (sub)graph they are interested in.

GraphQL still requires that the possible fetch and update operations (called
queries and mutations) be defined in a schema. So clients are not able to
request arbitrary information. But given a predefined query that returns some
information - the root of a graph - it is up to the client to describe the rest
of the graph with that information as its root.

Another advantage of GraphQL is that the schema makes the API inherently self
documenting. Each possible query must be defined, including the data types
involved, which must also be defined as a composition of other types, etc,
until all the leaves consist of primitive types.  In other words, the graph
describing queries/mutations and related types is necessarily available. This
is in contrast to a "RESTish" API, where the available GET and POST endpoints
and their semantics must be discovered out of band.

It is up to the designer of a REST API to choose to make all operations
discoverable, and to reference a schema that specifies types and bridges the
semantic gap.


Database
--------

When deciding on a database, the two alternatives we considered were relational
or document databases in general, and some SQL database or MongoDB in
particular.

A minor advantage of MongoDB is that there is convenient integration with
NodeJS available via the mongoose package.

More importantly, the structure of a document database query matches the
structure of GraphQL queries more naturally, resulting in less cognitive
overhead. In particular, the way GraphQL queries are handled by resolvers is
much more analogous to how information is retrieved from a document database,
making the actual implementation more straightforward.

As a side effect, using GraphQL and MongoDB allows us to circumvent
SQL-injection attacks.  However, performance-based DoS attacks are technically
possible. 


Front end
---------

The prosumer and manager front ends are based on React.

One benefit of React
is that it makes it simple to update the application state, and in particular
to update the UI in response to state changes. React allows the dependencies
between UI elements and application state to be specified explicitly, and then
propagation of state updates and rerendering of the UI is handled automatically.

Using React with JSX (JavaScript XML) makes it particularly simple to define
the UI, since application components can be expressed and composed as if they
were regular HTML elements (but with custom names). So in a sense it's possible
to define a domain-specific XML schema that automatically gets translated
to HTML.

Finally, the rendering of React components automatically handles escaping as a
defence against XSS attacks.


Session handling
----------------

When we want to limit access to resources to authorized users (as is the case
when only users should be able to access their own accounts), a fundamental
requirement is to be able to identify the user - authentication. Username and
password is still the most common mechanism for doing this and is fairly
straightforward. However, HTTP is a stateless protocol. So unless successive
requests can be tied to a specific user, "logging in" is a meaningless concept.
The standard solution is to use some token, such as a session ID, that is
included with each request. The user can then authenticate once, establish that
a certain value (the session ID) is associated with this now authenticated
user, and then include that value with future requests to allow those to be
associated with the particular user (and thus implicitly be authenticated as
well, but without having to supply a username and password).

(Technically, a session ID is only necessary for the purpose of adding state to
HTTP, and does not necessarily have to be used for authorization purposes.
Though it is common to use it for both, for convenience.)

Including a session ID can be as easy as using a cookie that is included in the
HTTP header of each request. However, there are multiple subtleties to
consider.  What makes handling session tokens particularly precarious is the
fact that they are passed back-and-forth over the network.

The obvious problem is that anyone who can obtain the session ID can
impersonate the user. After all, the session ID is used to mark a request as
coming from a particular, now authenticated user. So just as sending an
unencrypted password would allow anyone in a position to sniff the traffic to
use the password to impersonate the user, sending the session ID in the clear
would allow a session to be hijacked.

Therefore session IDs should only be used with TLS. The `Secure` attribute of
the cookie can be set to enforce this.

Another way to steal a session ID is to read `document.cookie` from JavaScript
by exploiting an XSS vulnerability. Preventing XSS attacks (such as relying on
React's XSS defenses) also prevents this kind if session hijacking, but, as an
additional precaution, setting the `HttpOnly` attribute prevents it from being
read by JavaScript.

It's of course important that session IDs are difficult to guess, since being
able to guess the ID is equivalent to being able to intercept an unencrypted
ID. So the session ID needs to have sufficient entropy. A related problem is
session fixation. For example, if a user transitions from unencrypted traffic
to encrypted traffic upon logging in, and the same session ID is used, then the
session ID has already leaked before the user logged in. This problem is not
limited to unencrypted traffic, however. If an attacker can know the
pre-authentication session ID - in which case it is being used merely to
maintain state, without any authentication semantics yet attached - *for any
reason*, and the same session ID is reused post authentication, then the
attacker can hijack the session and impersonate the user without ever having to
find out the password (nor any related information such as its hash).

Therefore, session IDs should be refreshed (generated from scratch) when a user
logs in.

Finally, there is the issue of Cross-Site Request Forgeries. These attacks rely
on the session ID being automatically included with requests that are sent to
the server. This is a security concern when the request has side effects. A
truly robust defense against CSRF involves generating a difficult-to-guess
token that is included in a *response from the server*. When a request is made,
that special token is included (in addition to the session ID) in the request,
thus allowing the server to verify that the request matches a previous response
from the server (rather than originating with an attacker).

A slightly more limited defense is to use the `SameSite` cookie attribute.

Given that there are many potential circumstances under which a session ID
could be obtained by an attacker - only one type of attack needs to be
successful, which implies an addition of probabilities rather than a
multiplication - limiting the time window during which an ID is valid can
reduce the risk further. The `Expires` and/or `Max-Age` attributes can be used
to limit the life time of session ID cookies. However, this only influences the
behavior of the client's browser. An expired ID should be invalidated on the
server side as well. The server should also invalidate the ID when the user
explicitly logs out.

Limiting the life time serves both as a (rather weak) *prevention* and
*response* mechanism. More powerful response mechanisms would also require some
detection mechanism, such as keeping track of users' IP address and/or device
fingerprint.

### Express-session

We chose to use the express-session package for NodeJS. It offers a simple
implementation of session ID cookies that is easy to deploy. However,
refreshing (to avoid session fixation) must be done manually, and
security-related cookie attributes must also be set manually. Defense against
CSRF relies on the `SameSite` attribute.


Result
======

TODO: summarize the resulting system

Requirements
------------

bla bla

Additional functionality

- Simulation speed
- Stopping/staring (Pausing) the simulation
- Stepping a paused simulation forward by an arbitrary number of steps of an arbitrary size using an arbitrary simulation speed

Discussion
==========
