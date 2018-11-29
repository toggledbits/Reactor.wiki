_Conditions_ are the core of Reactor's programmable logic. It's hard to imagine a useful ReactorSensor that doesn't have at least one condition. A condition is a logic test that Reactor will perform, so in order to make Reactor do something, you have to have at least one condition to test something.

Conditions are organized into one or more _condition groups_. You may create as many condition groups as you need. For a ReactorSensor to trip, all conditions in the group must be met for the group to be true, so this is a boolean `AND` operation. That is, if a condition group has three tests A, B, and C, the group itself will only be _true_ if the boolean test `A AND B AND C` results in _true_.

Among all of the condition groups, if any condition group is _true_, then the ReactorSensor will be tripped. This is a boolean `OR` operation. That is, if there are three condition groups G1, G2, and G3, the ReactorSensor will be tripped when `G1 OR G2 OR G3` yields _true_.

There are currently eight different condition types:
* [Service](Service-Conditions) - Test the various states of devices (e.g. light on/off, volume level, motion detected);
* [Date/Time](Date-Time-Conditions) - Test the current date and time;
* [Day of Week](Weekday-Conditions) - Test the current day;
* [Sunrise/Sunset](Sunrise-Sunset-Conditions) - Test the current time against dawn and disk;
* [Time Interval](Time-Interval-Conditions) - Trigger at a fixed, recurring interval;
* [House Mode](House-Mode-Conditions) - Respond to a change in the house mode;
* [Luup Reload](Other-Conditions) - Respond to Luup restarting/the controller rebooting;
* [Comment](Other-Conditions) - Just text to help you remember what you did.