There are currently two (simple) pricing models: `ConstantPricingModel` and
`LinearPricingModel`.

The constant model just always returns a fixed price. The linear model is
essentially defined by a simple linear function: `a + bx`, except that a
minimum and maximum value can also be defined. The model is meant to be able to
scale based on the power plant's production capability, but in practice the
parameters (including the slope) can be arbitrary.

### How the model is used

Using the pricing model is a bit awkward. Ultimately, the electricity price is
determined by the manager. When the manager is being actively controlled by a
logged in human, this is straightforward, and the most sensible approach is for
an API request from the manager client application to cause the price to be
updated in the simulation. So a mutation resolver would then do something like
`sim.setPrice(price)`. After all, the price does not necessarily sound like an
attribute of a manager, and doing `manager.setPrice(price)` may seem
inappropriate. However, if it should be possible to dynamically simulate the
manager, asking it what the current price should be makes more sense, and from
that perspective, `manager.setPrice(price)` isn't much stranger than
`manager.setChargeRatio(ratio)`. In other words, we update information about
which price the manager has decided on, which in that sense can be viewed as a
property of the manager.

Furthermore, dynamic simulation means that the manager
needs access to a pricing model.

So now we need to model the price twice. First, the "modeled price" is
something that, somehow, exists externally, apparently defined by some electric
company. It's information the manager wants to look up, presumably to somehow
take into consideration when setting the actual price. Second, the manager's
decision needs to be modeled/simulated, just like ratios and plant control can
be modeled (using over/under production policies and a plant controller).

So to support both modes of operation in a consistent way, Sim and Manager each
have a pricing model (which need not necessarily be the same model).  The
simulation sets the current price on each update by asking the manager, which,
by default, generates it based on its model. In addition, the simulation also
uses its own model to update the "modeled price", as it was always supposed to.

When a human user sets a price, the pricing model in Manager is overridden
by a ConstantPricingModel using that price.

The end result is that the actual current price *always* comes from the
manager, one way or another, and whether a manager is actually present or
merely simulated is seemless.
