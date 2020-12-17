Definition of terms
-------------------

A few terms may sound like synonyms, so it might be useful to define them
clearly here.

- Current power consumption
- Current power production
- Net production
- Net demand
- Market demand

### Current Power Consumption

The current power *consumption* (in W) is the power that is currently needed. This
essentially depends on what is plugged into the outlet. It's the amount of
power the prosumer (as a consumer) would like to have access to.

Note that "consumption" does not mean "using", or "buying". The requirement may
not get fufilled - the consumer may not get what it wants. The grid and/or the
battery may not be able to keep up with the consumption. (I'm avoiding the word
"demand" here, since that is used with a precise meaning below.)

Also, this means that the current power consumption is the same regardless of
whether power is drawn from the grid or from the battery. If it had been used to
mean consumption in the sense of "buying", then it would have depended on how
much is being drawn from the battery.

### Current Power Production

Similarly to consumption, the current power *production* (in W) is the power
that is currently being produced.

Again, this is independent of where it is going - sold to the grid, charging
the battery, or using it to satisfy the prosumer's own needs.

### Net production

Note that, because consumption and production are in Watts, they reference an
instant in time.

*Net production* and *net demand* have units of Ws (or Wh or Joules). In other
words, they relate to electricity produced/consumed over time.

Net production is simply `ΔT(P - C)`, where `P` is current power production and
`C` is current power consumption (and `ΔT` is the update interval).

### Net demand

The net production is not enough to figure out how a prosumer's state should be
updated. In addition to the net production, the charge or discharge ratio is
used to determine how much of the net production should be stored in the
battery vs sold to the grid (in the case where net production is positive) or
how much should be bought from the grid or discharged from the battery (in the
case where net production is negative). The state of the battery is also taken
into account, since it may not be possible to apply the charge/discharge ratios
directly. (For example, we can't charge a full battery.)

So the net demand is the final value that controls how much electricity should
be transferred to/from the grid.

The value either represents what the prosumer is demanding from the grid (when
it is positive) or what it is offering to the grid (when it is negative).

There are `offeringToGrid()` and `demandingFromGrid()` methods that make it
more convenient to access this value. Those convenience methods simply relieve
the caller from the burden of having to handle the negative or positive case.
They always return non-negative values.

```
netDemand   offeringToGrid    demandingFromGrid
+100              0                   100
   0              0                     0
-100            100                     0
```

### Market demand

While market demand is not a concept that exists within the context of
modelling prosumers, the term is similar enough to some of the others that it
might be worth distinguishing it here.

Market demand is defined as "the sum of all households’ demand for market
electricity." In other words, this is the sum of the *net demand* for all
prosumers.  So this applies to the simulation more broadly, and not to
individual prosumers.  (Also worth pointing out is that it's the household's
demand. So if a manager (or the plant it controls) has a demand, it is not
included here.)

Charge/discharge ratio and over/under production policy
-------------------------------------------------------

The *charge ratio* determines how much overproduction to divert to charging the
battery (`1 - chargeRatio` is then the amount that gets offered to the grid).
The *discharge ratio* determines how much underproduction is taken from the
battery (`1 - dischargeRatio` is then the amount that is demanded from the
grid).

A prosumer should be able to control these. Given that this system will not
actually be used by a whole bunch of real prosumers that are controlled by
human usars, if we want the simulation to be able to simulate prosumers, as
opposed to having 1 or 2 active prosumers that are controlled by a tester that
is logged in, and having all others be "dead", then there are two options. One
would be to have separate mock prosumers that run outside of the simulation and
connect like real users to make various automated requests. The other is to
simulate non-controlled prosumers within the simulation.

In an effort to implement the latter, Prosumers can have an
`underproductionPolicy` and an `overproductionPolicy`, which can determine the
ratios to use based on the current state. However, we do of course want the
ratios to be settable manually as well. This is easily implemented by using a
`setChargeRatio` method that sets the over production policy to return the
supplied constant. But the automated ratios are computed at each update. So a
GraphQL mutation that returns the current prosumer state after the mutation
would necessarily get the old value. While this does not in any way affect the
accuracy of the simulation, it may appear strange to the user, because it looks
as though the setting has not taken effect.

There are a couple of ways to solve this. One is to use a subscription. While
setting up a subscription to monitor changes generally is a very reasonable
thing to do, there are two downsides with using this strategy to solve the
original problem. One is that it places a slightly higher burden on both the
client and the server. There is more work involved in setting up a
subscription. The other is that it doesn't really make much sense to subscribe
to a field *that the user itself is in charge of setting*. The solution that is
used instead is to update the policy function and then also immediately set the
ratio variable. That way, the change appears to take effect immediately, which
is true enough to be an appropriate solution.


