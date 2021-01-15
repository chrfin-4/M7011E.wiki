The default model for prosumer power production is a wind turbine.
Wind turbines generally produce more power with increasing wind speed.
However, there are primarily two parameters corresponding to discontinuities:

- a cut-in speed, below which the wind speed is not sufficient to make the
  turbine spin, and so no power is generated.
- a cut-out speed, above which the turbine switches off as a safety mechanism,
  and so no power is generated.

The model also uses a third parameter that controls when the turbine reaches
its maximum rated power. Between this value and the cut-out, the turbine
produces constant power.

Between cut-in and max, a sigmoid function is used to approximate an S-shaped
power curve. This is a decent but not great approximation to the real curve,
which is slightly more log-shaped.
