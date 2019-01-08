_Conditions_ are the core of Reactor's programmable logic. It's hard to imagine a useful ReactorSensor that doesn't have at least one condition. A condition is a logic test that Reactor will perform, so in order to make Reactor do something, you have to have at least one condition to test something.

Conditions are organized into one or more _condition groups_. You may create as many condition groups as you need. For a ReactorSensor to trip, all conditions in the group must be met for the group to be true, so this is a boolean `AND` operation. That is, if a condition group has three tests A, B, and C, the group itself will only be _true_ if the boolean test `A AND B AND C` results in _true_.

Among all of the condition groups, if any condition group is _true_, then the ReactorSensor will be tripped. This is a boolean `OR` operation. That is, if there are three condition groups G1, G2, and G3, the ReactorSensor will be tripped when `G1 OR G2 OR G3` yields _true_.

There are currently eight different condition types:
* [Service](Service-Conditions) - Test the various states of devices (e.g. light on/off, volume level, motion detected);
* [Date/Time](Date-Time-Conditions) - Test the current date and time;
* [Day of Week](Weekday-Conditions) - Test the current day;
* [Sunrise/Sunset](Sunrise-Sunset-Conditions) - Test the current time against dawn and disk;
* [Time Interval](Interval-Conditions) - Trigger at a fixed, recurring interval;
* [House Mode](House-Mode-Conditions) - Respond to a change in the house mode;
* [Geofence](Geofence-Conditions) - Respond to users entering/leaving geofences;
* [Luup Reload](Other-Conditions) - Respond to Luup restarting/the controller rebooting;
* [Comment](Other-Conditions) - Just text to help you remember what you did.

## Edge-driven
Reactor's condition results and state changes are edge-driven, which is to say, they respond to _changes in state_, not the states themselves. 

On individual conditions, this means that if a condition is _true_ as a result of its operation, it is not "more true" if the underlying value changes and still results in a _true_ evaluation result. For example, if the test expression is "CurrentTemperature >= 50", and the sensor reports 49 first, and then 50, the Reactor condition will change from _false_ to _true_ and Reactor marks the time of the change at that moment. If the sensor then later reports 51, the condition test is still _true_, but that is not a change in condition state, so the condition time is not modified.

At a group level, Reactor handles the overall group state the same as individual condition states: the _change_ marks time, but a subsequent evaluation yielding the same result (no change) does not modify the time.

Reactor itself, then, behaves similarly. Once tripped, it does not trip again if its underlying condition or condition groups change, but still leave at least one group _true_. That is, in a ReactorSensor with two groups A and B both starting from _false_, when A goes _true_, the ReactorSensor will trip and run its activities. If A later goes _false_, but in the same update B goes _true_, then the overall state is still _true_, and the ReactorSensor remains tripped, but does not perform its tripped activities again (it does not "re-trip", at least, not by default).
