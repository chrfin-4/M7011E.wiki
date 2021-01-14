The consumer (and prosumer) power consumption model is primarily optimized to
produce an appropriate power consumption curve when aggregated over many
consumer. But some measures are also taken to make the power consumption of an
individual consumer look reasonable.

The primary way in which consumption is made to vary throughout a day is by
introducing three flat peaks. Second, a smoother, more general tendency to have
a lower consumption early in the day and a higher consumption later in the day
is modeled by a sine wave with a 24 hour period. A sine wave with much shorter
period and lower amplitude is used to add short-term variations. Finally, to
hide the regular pattern of these variations, a small amount of random
(normally distributed) noise is added.

These different terms contributing to the overall consumption of one consumer
are implemented by the functions

- `peaks(t)`
- `backgroundVariance(t)`
- `dayNightVariance(t)`
- `noiseFunction()`

If consumption were only a function of time, all consumers would always have
exactly the same consumption level. Not only would this look unrealistic, but
it would make the total consumption aggregated over all consumers follow
exactly the same shape, but with extreme amplitude. All consumers would
suddenly enter a peak in unison.

So to allow different consumers to have different consumption behaviors,
the contribution of each term can be scaled. In addition, the periodic
functions (all three functions excluding `noiseFunction()`) can use different
offsets.

This means that, effectively, different consumers can have different daily
routines. Not only can their whole day be shifted to simulate that some
consumers wake up and go to work early and some late, or may even have an
inverted schedule, as might be expected for shift work, but their peaks within
that schedule can also be shifted.

Since the scales of each term can be set, it is trivial to completely
turn off some of these contributions, including the random noise.

When the weather model was added, smoothly randomized variations of the wind
speed was achieved by a random walk. The same technique should be added to
the consumption model as well, replacing the Gaussian noise.
