Authors: Christoffer Fink, Edvin Åkerström.

Introduction
============

Distributed power production has the potential to solve many problems related
to climate change and sustainable energy. Technologies like solar and wind
power are attractive alternatives for generating electricity, but they both
have the drawback that production is intermittent, depending on the current
weather conditions.

In addition, power demand typically peaks during certain times of the day,
especially in the evening, placing a large demand on the grid, which wind and
solar have difficulties adapting to. This problem can be solved to some extent
by using batteries that can be charged during times of high production and/or
low demand, and then discharged during times of low production and/or high
demand. Other energy storage mechanisms are also being developed, such as
pumping water up into a reservoir.

But even if batteries can solve the mismatch between supply and demand, a
centralized model still has several disadvantages. There is a single point
(or a small number of points) of failure, making the grid less reliable.
It's inefficient to distribute electricity from a central location over long
distances to remote consumers. The brnut of extreme peaks in demand also has to
be borne by the central component.

An analogy can be made to modern cellular networks contrasted with traditional
radio transmission. Having a single transmitter that is responsible for covering
a large area means that it has to be extremely powerful, compared to many small
transmitters that only have to cover a small area each. A small number of cells
can also fail while leaving the rest of the network operational.

By incorporating power production from residences (such as those with solar
panels and/or wind turbines on their roofs), the grid can be, at least partly,
decentralized. To be effective, this requires a [smarter grid][smart_grid] that
is able to coordinate supply and demand.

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
   3. upload a picture of the prosumer's house (which should be visible in the application)
5. When logged in, the manager should be able to see
   1. the power plant's current power production
   2. the power plant's current state (in particular any transitions)
   3. the current marked demand
   4. the current electricity price
   5. a list of consumers experiencing a blackout
   6. information about prosumers
6. When logged in, the manager should be able to
   1. remove the account
   2. turn the power plant on/off
   3. set the charge ratio
   4. set the current electricity price
   5. ban an individual prosumer for 10-100 seconds
   6. upload a picture of the manager (which must be shown in the manager's profile)
7. The simulation should model
   1. the current wind speed
   2. the consumers' (and prosumers') electricity consumption
   3. the current electricity demand


Method
======

This section describes some of the more important design decisions that were
made during development.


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
GraphQL (Graph Query Language). A thorough treatment of REST can be found in
[REST Web APIs][rest].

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

One benefit of React is that it makes it simple to update the application
state, and in particular to update the UI in response to state changes. React
allows the dependencies between UI elements and application state to be
specified explicitly, and then propagation of state updates and rerendering of
the UI is handled automatically.

Using React with JSX (JavaScript XML) makes it particularly simple to define
the UI, since application components can be expressed and composed as if they
were regular HTML elements (but with custom names). So in a sense it's possible
to define a domain-specific XML schema that automatically gets translated
to HTML.

Finally, the rendering of React components automatically handles escaping as a
defence against XSS attacks.


Schema stitching
----------------

When a client accesses information that is being simulated, it is not directly
interacting with the simulator service. Instead, they interact with the
application backend, which in turn uses the simulator API to fetch information.
This is implemented with *schema stitching*, which allows a schema to inherit
another schema.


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
ID. So the session ID needs to have sufficient entropy.

A related problem is session fixation. For example, if a user transitions from
unencrypted traffic to encrypted traffic upon logging in, and the same session
ID is used, then the session ID has already leaked before the user logged in.
This problem is not limited to unencrypted traffic, however. If an attacker can
know the pre-authentication session ID - in which case it is being used merely
to maintain state, without any authentication semantics yet attached - *for any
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

### Express-session and Redis

We chose to use the express-session package for NodeJS. It offers a simple
implementation of session ID cookies that is easy to deploy. However,
refreshing (to avoid session fixation) must be done manually, and
security-related cookie attributes must also be set manually. Defense against
CSRF relies on the `SameSite` attribute.

Compared to a transparent token, such as JWT, this implies an extra round trip
to the database for the purpose of mapping the opaque session ID to a user ID
that can be used in further interactions with the database. To avoid that
overhead, Redis is used as an in-memory database for storing such session data.


Result
======

The resulting system is sketched in the figure below.

![Architecture](img/arch.png)

It's not quite clear to what extent the client application is complete. However,
it is at least possible to interact with the simulation using its GraphQL API.
This includes not only the ability to get information about the grid, such
as market demand and consumption, production, battery state of each prosumer,
but also to make mutations such as setting a new electricity price, turning
the power plant on/off, and banning prosumers. In addition, the simulation
itself (as opposed to the elements it is simulating) can be controlled. This
includes the ability to stop and start (i.e., pause) the simulation, to change
the update interval and passage of time (independently), and stepping the
simulation forward in time.

The simulation is documented in much more detail in

- [[Simulation]]
- [[Prosumers]]
- [[Manager]]
- [[ConsumptionModel]]
- [[WeatherModel]]
- [[WindTurbine]]
- [[PricingModel]]
- [[Battery]]

The API is documented in [[GraphQL-API]].


Requirements
------------

Exactly which requirements may not be fulfulled is difficult to say at the time
of writing.


### Additional functionality

The simulation includes some extra functionality that is not part of the
original list of requirements.

- Simulation update interval is adjustable.
- Simulation speed can be set arbitrarily to simulate time at different rates.
- Stopping/starting (Pausing) the simulation.
- A paused simulation can be stepped forward by an arbitrary number of steps of an arbitrary size.
- Prosumer and manager behavior can be simulated dynamically.
- Weather simulation based on real-world patterns.
- Weather simulation takes GPS into account to introduce location-based variations.
- Power consumption loosly based on real-world patterns.
- Consumer/prosumer consumption is individualized (systematic per-consumer variations).
- Prosumer production is individualized (depends on GPS coordinates).
- The simulation is thoroughly tested (with close to 200 test cases).


Discussion
==========

Scalability
-----------

In terms of computation, the simulation is likely to be the biggest bottleneck,
since it has to loop through all prosumers several times per update, which
happens several times per second (depending on the update interval).
Most requests from the front end also end up at the simulation, such as when
logged in prosumers want to monitor their current production and consumption.

Caching is not an effective strategy in this case because the very nature of
the application means that the requested information is continually changing.

On the other hand, the simulation performs relatively simple computations that
only scale linearly with the number of consumers and prosumers. All API
operations can be performed in constant time. In practice, hundreds of
thousands of prosumers can be simulated on modest hardware.

To make the simulation scale to millions of prosumers, one could imagine
splitting the simulation up into smaller services that communicate in a way
that more closely mirrors the flow of electricity being simulated. This would
involve collecting net demand data about prosumers from simulations of smaller
subsections of the grid. In other words, prosumers being simulated would then
be partitioned into areas that are each simulated separately. Given the
relatively huge delay of network communication compared to local function calls,
communication would have to be hierarchical rather than flat.

Database access is another bottleneck candidate. In particular,
the use of an opaque session ID (as opposed to a transparent token like JWT)
means that essentially every request involves an extra round trip to the
database. This is mitigated by using an in-memory cache for the purpose of
mapping a session ID to the user ID.

A load balancer is used to spread incoming requests across multiple server
instances. This would again suggest that the database could be a weak
point. To some extent, additional caching could potentially be used, but very
little information actually comes from the MongoDB database, being instead
requested from the simulation.

Taking these considerations into account, the simulation is likely to be the
most important bottleneck if scaling up to a very large number of prosumers.


Security
--------

The system requires users to authenticate and includes defenses against the
most common types of vulnerabilities:

- XSS
- CSRF
- SQL-injection
- Session hijacking

By hashing user passwords with a salt, the potential harm cause by a database
leak is minimized.

There also do not seem to exist any noteworthy Denial of Service vulnerabilities.
Ultimately, a flooding attack can only be dealt with by having more bandwidth
than the attacker, since it is essentially an attack relying on brute force
rather than cleverly exploiting a vulnerability. Since our system employs a
load balancer, there is some limited flooding mitigation in place.


Improvements
------------

A major weakness of the simulation is that several simulated quantities have
not been scaled appropriately. It's not clear which units are used in different
places and what ranges of values are realistic in different situations. However,
this can easily be rectified.

The definition of what a Manager is and how it relates to a Prosumer is not
very clear, and this is also reflected in the API. So much cleanup is possible
here. The API could most certainly be improved by separating Manager and
Prosumer, possibly using interfaces. The choice to use a single type to
represent both was both a result of not being entirely clear on exactly in
which ways they were similar and different, but also of a conscious decision to
start simply and refine the schema iteratively.

The way prosumers and the manager are accessed by ID in the simulation is
particularly ugly.

The documentation of the different models suggest further (usually minor)
improvements.


Work Distribution
-----------------

In broad strokes, the work was distributed such that Christoffer implemented
the simulation with a GraphQL API and wrote this report, while Edvin set
up the infrastructure, including the database, and created the front end.

There was some overlap when implementing the schema stiching.


Time logs and grade
-------------------

### Christoffer

#### Time log

- 2020-11-08 (3 h)
  - Watched presentation on API tech (REST vs GraphQL vs gRPC etc)
  - Re-read assignment description, setup Trello, setup github
  - Group meeting
- 2020-12-01 (7.5 h)
  - Started modeling prosumers
- 2020-12-02 (9.5 h)
  - Most of the simulation is done
- 2020-12-03 (12.5 h)
  - Started doing major refactoring/redesign
- 2020-12-04 (15 h)
  - Still working on the simulation. I keep re-understanding the problem.
- 2020-12-05 (8.5 h)
  - Started to change how prosumer state is updated.
- 2020-12-06 (4.5 h)
  - Changed how prosumer state is updated.
  - Added banning.
- 2020-12-07 (1.5 h)
  - Group meeting
- 2020-12-10 (7 h)
  - Started reading about GraphQL
  - Cleanup
- 2020-12-11 (4 h)
  - Group meeting
  - Exposed simulation data by adding (temporary) endpoints
  - Tried doing a bit of refactoring
- 2020-12-12 (4 h)
  - Finished adding endpoints and pushed code
  - A handful of endpoints only have stubs
- 2020-12-13 (6 h)
  - Reading about GraphQL and React
  - Setting up GraphQL
  - Implemented a simple simulation and manager control panel using React
- 2020-12-14 (13.5 h)
  - Pushed GraphQL API
  - Documentation for Simulation and Prosumer
  - A tiny bug fix in the resolver
  - Implemented distribution of electricity
- 2020-12-15 (14 h)
  - Bug fixes
  - Group meeting
  - Added WindTurbine as a production model for prosumers
  - Documentation (Battery and WindTurbine)
  - Expanded simulation API
- 2020-12-16/17 (14-24 h)
  - Added a (pure) Consumer
  - Backend API for prosumer and manager web apps
  - Presentation slides
- 2021-01-13 (5 h)
  - Started writing the report
  - Mostly finished the introduction
  - Started writing about REST vs GraphQL
- 2021-01-14 (7 h)
  - Wrote discussions of different decisions in the method section:
    - REST vs GraphQL
    - SQL vs MongoDB
    - Rest
    - Session handling and express-session
- 2021-01-15 (18 h)
  - Added price modeling to the simulation
  - Added documentation
    - consumption model
    - pricing model
    - manager
    - GraphQL API
  - Added discussion section in the report
    - Scalability
    - Security
  - Added result section in the report
  - "Finished" the report (if that's what it can be called)

#### Grade

This is difficult to say. I have been working mostly on the simulation, which
is a pretty large chunk of the whole project. The simulation is also
accompanied by fairly thorough documentation and tests. Most of the "more
advanced functionality" (in terms of extra features) is encompassed by the
simulation portion of the project. On the other hand, it's not a central theme
in the course, since most of it is not directly related to designing web
applications. The only part of it that directly relates to the core course
concepts is the GraphQL API. Then again, I have discussed several of those
concepts in this report.

Given also that the project is not completely finished, a 3-4 sounds reasonable.


### Edvin

#### Time log

- 2020-11-08 (2 h)
  - Created 4 Virtual private servers and started looking into deployment methods
  - Group Meeting
- 2020-11-15 (8 h)
  - Setup deployment operations chain
    - Ansible
    - HAproxy
    - Nginx
    - MongoDB
    - Nodejs
  - "Designed" the Exerge Logo
- 2020-11-20 (6 h)
  - Setup cloudflare dns
  - Fixed HTTPS for HAproxy
- 2020-12-09 (2 h)
  - Researched GraphQL
- 2020-12-14/15/16/17 (60-70 h)
  - MongoDB
  - React
  - Designed database schemas
  - Worked on setting up a frontend
  - Got login, logout and registration working
- 2021-01-12/13 (22 h)
  - Migrated from express-graphql to apollo-server-express
  - Migrated from jwt to express-session with a Redis backend
  - Migrated from create-react-app (pure React) to Next.js
- 2021-01-14 (16 h)
  - Worked on frontend
  - Worked on frontend - backend communication
  - Nothing is working as I want
- 2021-01-15 (16 h)
  - Things have started working! wooo
  - Getting features to work in the frontend
- 2021-01-16 (16 h)
  - Worked on frontend
  - Worked on /statistics endpoint
- 2021-01-17 (20 h)
  - Worked on frontend
  - Worked on /statistics endpoint
  - Gave the site a major visual improvement
  - Darkmode :)
- 2021-01-18 (16 h)
  - Updated the deployment procedure
    - Service files
    - Environment file
    - Site.yml
  - Haproxy doesn't work as it should at the moment
    - Debugging haproxy



[smart_grid]: https://www.smartgrid.gov/the_smart_grid/smart_grid.html "Smart Grid"
[rest]: https://www.oreilly.com/library/view/restful-web-apis/9781449359713/ "RESTful Web APIs"
