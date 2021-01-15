Types
=====

Prosumer
--------

Represents the current prosumer or manager state.

| Field                               | Description                                                                                     |
|-------------------------------------|-------------------------------------------------------------------------------------------------|
| `id: ID!`                           | The ID of the prosumer within the simulation.                                                   |
| `powerConsumption: Float!`          | The current power consumption, in Watts.                                                        |
| `powerProduction: Float!`           | The current power production, in Watts.                                                         |
| `chargeRatio: Float!`               | A number in [0,1] controlling how much over production is used to charge the battery.           |
| `dischargeRatio: Float!`            | A number in [0,1] controlling how much under production to satisfy by discharging the battery.  |
| `banned: Boolean`                   | Whether the prosumer is currently banned.                                                       |
| `banDuration: Int`                  | The remaining ban duration. (0 if not currently banned.)                                        |
| `blackout: Boolean!`                | Whether the prosumer is currently experiencing a blackout.                                      |
| `productionStatus: Int!`            | A number in [0,100] indicating the production level. (0 = off, 100 = on)                        |
| `nextProductionTransition: Float`   | The number of milliseconds until the next transition, if any.                                   |
| `battery: Battery`                  | The prosumer's current battery state.                                                           |

Given the similarities/overlap between prosumer and manager, the same type is
used for both. Using inheritance would certainly be a reasonable design
decision and might be considered as a refactoring in the future.

Battery
-------

| Field               | Description                 |
|---------------------|-----------------------------|
| `charge: Float!`    | The current charge, in Ws.  |
| `capacity: Float!`  | The total capacity.         |

Weather
-------

| Field               | Description             |
|---------------------|-------------------------|
| `windSpeed: Float!` | The current wind speed. |

Other weather data, such as temperature and cloud cover, should be added in the
future.

Simulation
----------

Represents information about the simulation itself. Note that `String` is used
for dates. That is the string representation of a double that corresponds to
`date.getTime()`. In other words, it's the number of milliseconds since
midnight on the first of January 1970.

| Field                   | Description                                                             |
|-------------------------|-------------------------------------------------------------------------|
| `time: String!`         | The current simulation time within the simulation.                      |
| `startTime: String!`    | The point in (real) time when the simulation started.                   |
| `duration: Int!`        | The number of (real) milliseconds that the simulation has been running. |
| `updateInterval: Int!`  | The number of (real) milliseconds between updates.                      |
| `speed: Float!`         | An arbitrary time factor that controls the passage of simulated time.   |
| `running: Boolean!`     | Whether the simulation is currently running.                            |
| `prosumers: Int!`       | The number of prosumers being simulated.                                |

For example, if `speed = 0.5`, each second of real time would correspond to 0.5
seconds in the simulation. If `speed = 2.0`, time in the simulation would run
twice as fast.

Queries
=======

| Field                               | Description                               |
|-------------------------------------|-------------------------------------------|
| `prosumerStates: [Prosumer!]!`      | Returns a list of prosumer states.        |
| `prosumerState(id: ID!): Prosumer`  | Returns the state of the given prosumer.  |
| `weather: Weather!`                 | Returns the current weather conditions.   |
| `marketDemand: Float!`              | Returns the current market demand.        |
| `currentPrice: Float!`              | Returns the current electricity price.    |
| `modeledPrice: Float`               | Returns the modeled price.                |
| `simulation: Simulation`            | Returns the current simulation state.     |

Mutations
=========

Apply to prosumer/manager
-------------------------

| Mutation                                                | Description                                                                   |
|---------------------------------------------------------|-------------------------------------------------------------------------------|
| `setChargeRatio(id: ID!, ratio: Float!): Prosumer!`     | Sets the charge ratio of the prosumer with the given ID.                      |
| `setDischargeRatio(id: ID!, ratio: Float!): Prosumer!`  | Sets the discharge ratio of the prosumer with the given ID.                   |
| `banProducer(id: ID!, duration: Int!): Prosumer!`       | Bans the specified prosumer by some duration, in seconds.                     |
| `turnProductionOn(id: ID!): Prosumer!`                  | Turns ON the production of the given prosumer. Idempotent.                    |
| `turnProductionOff(id: ID!): Prosumer!`                 | Turns OFF the production of the given prosumer. Idempotent.                   |
| `setProductionLevel(id: ID!, percent: Int!): Prosumer!` | Allows the production level to be set in [0,100]. For forward compatibility.  |

All of these return the updated prosumer state.

Note that `turnProductionOn/Off` and `setProductionLevel` is in practice (at
the moment) only applied to the manager. However, it would make sense that
prosumers would want to be able to turn their production on/off, possibly
depending on the kind of power production they have - it need not be limited to
wind. Also, these are idempotent. In particular, the transition delay is not
affected by multiple attempts to turn the plan on/off.

`setProductionLevel` is a more general version of turn on/off and exists for
forward compatibility. At the moment, only 0 and 100 are possible.

Apply to the simulation
-----------------------

| Mutation                                                            | Description                                                                                             |
|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| `startSimulation(interval: Int, speed: Float): Simulation!`         | Start the simulation with the specified update interval (in milliseconds) and speed factor. Idempotent. |
| `stopSimulation: Simulation!`                                       | Stops/pauses the simulation. Idempotent.                                                                |
| `advanceBy(interval: Int!, steps: Int): Simulation!`                | Advance by the specified number of steps, each of a certain size (in milliseconds of simulation time).  |
| `setSimulationParameters(interval: Int, speed: Float): Simulation!` | Set update interval and speed factor.                                                                   |

All of these return the updated simulation state.
