The manager can be dynamically simulated, meaning that a human user does not
have to be logged in to act as a manager.  Decisions about turning the power
plant on/off can be made by a controller, which takes the current state and
returns the desired power plan state. A pricing model can be used to simulate
the manager making decisions about setting the electricity price.

### Some potential ambiguities in the requirements

One important question is how similar to a prosumer a manager really is.
It's possible to view them conceptually as both being prosumers, where
only certain parameters differ.

However, there are some ambiguities in the requirements that make it unclear
how similar they really are meant to be. In particular, are they so similar
that both could be represented with a general Prosumer that is simply
parameterized so they can be given different power production capabilities?

> Much like the Prosumer, the Power plant can produce electricity to meet its
> own demand, has a connection to the market, and has a buffer Battery for
> storing any excessive produced electricity (market demand + own demand).

This suggests that managers (or the plants they manage) have power consumption.
What's less clear is whether the manager can choose to buy electricity from
prosumers in order to charge its battery.

> The Manager should therefore try to minimize the use of the Power Plant’s
> production, and whenever possible use the Prosumers generated electricity.

A manager should be able to:

> When producing, control a ratio of electricity being sent to the buffer and
> to the market (when stopped the buffer should be used to supply the market
> demand)

A discharge ratio is never mentioned anywhere.

Given that "market demand" is defined as "the sum of all households’ demand for
market electricity", it would appear that the manager cannot place any demands
on the grid for charging its batteries.  So charging from prosumer power seems
to be excluded.

Having either a charge (or discharge) ratio (like a prosumer) also seems odd.
Surely any excess should be stored in the battery? Where else would it go?
And surely the plant should prioritize supplying market demand rather than
charging its batteries? If so, what would a charge/discharge ratio do?

If `x` amount of electricity should be used to charge the battery, and `y`
amount should be sold to the grid, where `x` and `y` depend on the charge
ratio, but then it turns out that the market demand does not equal `y`, what
should happen? Should any excess disappear? Should a deficit simply result in a
blackout rather than reducing `x`?

The manager should be able to see the modeled electricity price (as well as the
current price) and be able to set the actual market price. So if the manager
happens to not currently be logged in, the price doesn't actually change?
