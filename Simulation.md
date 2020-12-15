Redistributing electricity
--------------------------

### The reason for dealing with intervals rather than moments of time

One approach for keeping track of power that is being produced and consumed is
to sum up the values for that instant in time. If 300 W are produced in one
place and consumed somewhere else, then the demand can be satisfied. If 300 W
are produced, but 500 W are consumed, or the other way around, then we may
have a blackout, or we may need to charge/discharge batteries. That is where
this approach breaks down, because one cannot store Watts in a battery.
That's like placing fence posts 3 m/s apart.

How much a battery is charged or discharged depends on the amount of time.
So it seems impossible to get around having to deal with intervals of time
rather than moments in time.

Of course, we could imagine treating every update as a unit of time. Then if we
add 50 W to a battery 3 times (and pretend that this statement makes sense), we
could take 50 W from it 3 times, or 25 W 6 times, etc. But then the simulation
would have a few limitations. It would be impossible to change the update
frequency, because a battery that has been charged 3 times would now discharge
more quickly. Well, maybe we say that this makes sense because time is now
moving faster. But now we are mixing the passage of time with the refresh rate.
Updating more often to get a finer resolution should not change the passage of
time. Conversely, changing the passage of time should be independent of refresh
rate.

It is possibly the case that the state would be internally consistent if we
varied the refresh rate and the passage of time independently, but then the
numbers would look strange in absolute time. For example, suppose we simulate
1 minute per second, refreshing every second (of real time). Let's say a
battery is charged using the same excess power each time. After 1 minute of
real time, we have simulated 1 hour, and the battery has had its charge
increased a total of 3600 times.
Now suppose we simulate 1 second per second and refresh every 0.5 seconds.  If
we let the simulation run for 1 hour, the battery would have had its
charge increase 1800 times.

While it is true that a battery that takes a long time to charge would also
take a long time to discharge, and therefore the simulation would be consistent
in that sense, the battery's *capacity* would essentially depend on the refresh
rate.

The production and consumption is the same for each moment in time, no matter
how often we look at the value. So neither a higher/lower refresh rate nor a
faster/slower passage of time will change those values. In other words, if the
production was 300 W at 6:00 in the morning and then 200 W at 7:00 in the
morning, it will still be 300 and 200 even if we also looked to see what the
production was at 6:30. But if we stored 300 W at 6:00 and 200 W at 7:00, then
we will suddenly have a different battery charge if we also look at 6:30.

So depending on the refresh rate, the user could see the battery in very
different ranges of values. Updating every hour (at 6:00 and 7:00) would result
in a battery with 500 imaginary charge units (assuming production = net
production).  But updating every half hour (6:00, 6:30, and 7:00) would result
in a battery with maybe 750 charge units.

While modifying the passage of time may seem like a nonessential feature,
changing the refresh rate seems like an almost essential feature. In
particular, a system that breaks when increasing the time resolution seems like
a very week system.

Of course, it would be possible to fix this by, one way or another, taking the
refresh rate into account, but then we are in fact dealing with intervals.

### Updating the state

Each update, there is a current production and consumption in that moment in
time.  This is assumed to apply to the whole interval. That means we can
translate W into Ws (which can of course be converted into the more typical Wh,
but that results in very small values when dealing with fractions of seconds).

Updating the state of a prosumer happens in two steps. An update is started by
giving it the current state, which includes the current time and weather.
Using the current power production and consumption, and the time interval,
we can compute the Ws produced/consumed over that interval. This also yields
a net production. This is the raw surplus or deficit. Depending on whether
it is positive (surplus) or negative (deficit), some may be destined to be sold
to the grid or stored in the battery (surplus), or bought from the grid or
discharged from the battery (deficit). But the amount depends on the charge
and discharge ratios. Depending on those ratios, the prosumer would like to
either offer a certain amount of its surplus to the grid, or buy a certain
amount from the grid.

This is why there are two steps. The prosumer does not know what the current
market demand is. So it may either have to draw more from the battery than
intended (when the grid cannot supply the demand, since it should use the
battery to avoid a blackout even if the plan was originally to save the battery
for a rainy day), or store more than intended (when the market is saturated).
It's not clear whether this latter point is realistic or not, but it seems
to make sense that one cannot sell electricity when nobody wants to buy it.

So the prosumer calculates how much to offer to the grid, or how much to
demand from the grid. This is the *net demand*. This is based on the net
production, current state of the battery, and the charge/discharge ratios.

The simulation sums up the amounts offered or demanded by prosumers and then
decides how to distribute the available electricity.  After electricity has
been sold to or bought from all the prosumers, the update is finished. This
allows the prosumer to update its battery using the *actual* surplus or
deficit.


### Distribution

Some prosumers will offer to sell electricity, and some will demand to buy
electricity.  The simulation sums up the total supply and the total demand.
The question then is how the supply is to be distributed to attempt to satisfy
the demand.  A simple solution is to loop through prosumers and buy/sell until
the demand has been satisfied.

There is at least one undisirable complications with this solutions.
Some would get all their needs met, while some would not get anything at all.
Similarly, some would get to sell their surplus while others would not.

So the solution that is used instead is to scale the amount each prosumer gets
to buy/sell based on how much of the total supply/demand it is itself
supplying/demanding. In other words, if a prosumer's demand is 10 % of the
total demand, then it will get 10 % of the total supply (capped to it's actual
demand). Similarly, if a prosumer's surplus makes upp 10 % of the total supply,
then it gets to sell 10 % of the demand (capped to the amount it is actually
offering).
