Variations over time
--------------------

To be realistic, the wind speed needs to fluctuate, but there are two
constraints. First, it cannot fluctuate too wildly. Second, there are
large-scare periodic variations. The average wind speed forms a very nice
sinusoidal wave over the course of a year. So this shape should be replicated.

The large-scale is easy to capture by literally using the cosine function with
a period of a year and appropriate amplitude, midline, and phase.

The short and medium scale fluctuations are implemented using a random walk.
Each time a wind speed is generated, a state variable is adjusted by a small
randomly generated amount. This allows the randomness to vary over an
arbitrarily large range, but never jump too far from one moment to the next.

Variations over space
---------------------

If only time determines weather conditions, then all prosumers experience the
same wind speed at each moment in time, and hence produce the same amount of
power. This means that the power production variation becomes much more
extreme, since all prosumers increase or decrease their production in unison.
This could be solved by using a separate weather model instance per prosumer
(each containing its own random walk state). However, another feature that
would be nice to have would be to have geographic variations so that prosumers
that are physically closer to each other experience similar weather conditions.
The simulator uses an imperfect but simple and effective way to simulate
location-based variations. Each prosumer has GPS coordinates associated with
it. The weather model extracts the low-order decimals from the longitude and
latitude, adds them together, and multiplies it by an arbitrary constant. This
yields variations of a reasonable size in such a way that prosumers with
similar positions will experience similar wind speeds and thus produce similar
amounts of power.
