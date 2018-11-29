_Conditions_ are the core of Reactor's programmable logic. It's hard to imagine a useful ReactorSensor that doesn't have at least one condition. A condition is a logic test that Reactor will perform, so in order to make Reactor do something, you have to have at least one condition to test something.

Conditions are organized into one or more _condition groups_. You may create as many condition groups as you need. For a ReactorSensor to trip, all conditions in the group must be met for the group to be true, so this is a boolean `AND` operation. That is, if a condition group has three tests A, B, and C, the group itself will only be _true_ if the boolean test `A AND B AND C` results in _true_.

Among all of the condition groups, if any condition group is _true_, then the ReactorSensor will be tripped. This is a boolean `OR` operation. That is, if there are three condition groups G1, G2, and G3, the ReactorSensor will be tripped when `G1 OR G2 OR G3` yields _true_.

There are currently eight different condition types. Let's look at all of them.

## Reacting to Reactors Externally
ReactorSensors can be used in conditions by other ReactorSensors. Caution should be used, however, to avoid creating "loops" where two ReactorSensors alternately trip and untrip each other at machine speed. Reactor has built-in rate limiting of both the update frequency and trip-change rate, and will throttle the sensor if either rate exceeds set thresholds (default 30 updates or 5 tripped state changes per minute; configurable via direct variable access).