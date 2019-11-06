_Conditions_ are the core of Reactor's programmable logic. It's hard to imagine a useful ReactorSensor that doesn't have at least one condition. A condition is a logic test that Reactor will perform, so in order to make Reactor do something, you have to have at least one condition to test something.

Conditions are organized into one or more _condition groups_. All ReactorSensors contain a group called the _root group_, and it is the group that contains all other groups and conditions. You may create as many condition groups as you need. Each condition group has an associate *logic operation* (AND, OR, or XOR), and the state of the group is the result of that operation performed on the conditions within in:
* `AND` - All conditions in the group must be *true* for the group state to be *true*;
* `OR` - Any condition (one or more) in the group must be *true* for the group state to be *true*;
* `XOR` - Exactly one of the conditions in the group must be *true* for the group state to be *true*; if none or more than one are *true*, the group state is *false*;
* `NUL` - The group state is *null*, which means it does not make a contribution to the logic state of its parent group.

The last group operator, `NUL`, is intended to be used with [modular logic](Modular-Logic). It is intended to allow you to make condition groups that may referred to by other conditions, but do not pass their own state upward. It has a similar effect to disabling the group, in that disabled groups are treated as if they did not exist, except that disabled groups do not run their condition contents, where `NUL` groups still evaluate all of their conditions.

As of Reactor 3.0, groups can be nested. This allows very complex logical conditions to be created. The state of the ReactorSensor overall (its _tripped state_) is determined by the state of the root group.

## Creating and Organizing Groups and Conditions
To create a group, one simply clicks on the "New Group" icon at the bottom of the root group or another existing group. The new group will be created as a child of that group. When you create a new group, it will be a default name that is the same as its group ID. You can change the name by clicking on the name in the group's header and entering the new name. Click outside the input field to save the new group name.

To add conditions to a group, click the "New Condition" icon at the bottom of the group. Then select its type and options.

The nesting and ordering of conditions can be changed by drag-and-drop. The "hamburger" icon in the tools area of the condition group (its upper-right corner) can be grabbed and the entire group moved to another position in the hierarchy. Individual conditions can be moved and reorganized in a similar manner.

## Condition Types
A group may thus contain other groups, or conditions. Conditions are the fundamental building blocks of the logic--the tests that can be performed on device or system states.

There are currently eight different condition types:
* [Device State](Device-State-Conditions) - Test the various states of devices (e.g. light on/off, volume level, motion detected);
* [Group State](Group-State-Conditions) - Test the status of another group in this or another ReactorSensor;
* [Expression Variable](Expression-Variable-Conditions) - Tests the value of an expression variable;
* [Date/Time](Date-Time-Conditions) - Test the current date and time;
* [Day of Week](Weekday-Conditions) - Test the current day;
* [Sunrise/Sunset](Sunrise-Sunset-Conditions) - Test the current time against dawn and disk;
* [Time Interval](Interval-Conditions) - Trigger at a fixed, recurring interval;
* [House Mode](House-Mode-Conditions) - Respond to a change in the house mode;
* [Geofence](Geofence-Conditions) - Respond to users entering/leaving geofences;
* [Luup Reload](Other-Conditions) - Respond to Luup restarting/the controller rebooting;
* [Comment](Other-Conditions) - Just text to help you remember what you did.

## Edge-driven Actions
Reactor's condition results and state changes are edge-driven, which is to say, _changes in state_ cause action, not the states themselves. So, when a condition or group transitions from *false* to *true*, that may cause an action, but the object remaining in *true* state thereafter does not cause those actions to re-run continuously.

On individual conditions, this means that if a condition is _true_ as a result of its operation, it is not "more true" if the underlying value changes and still results in a _true_ evaluation result. For example, if the test expression is "CurrentTemperature >= 50", and the sensor reports 49 first, and then 50, the Reactor condition will change from _false_ to _true_ and Reactor marks the time of the change at that moment. If the sensor then later reports 51, the condition test is still _true_, but that is not a change in condition state, so the condition time is not modified.

At a group level, Reactor handles the group states the same as individual condition states: the _change_ marks time, but a subsequent evaluation yielding the same result (no change) does not modify the time. Groups are, in fact, just handled as a special type of condition within Reactor.

Reactor itself, then, behaves similarly to conditions and groups. Once tripped by the root group becoming _true_, a change in the conditions or groups underlying the root group that still results in a _true_ result leaves the ReactorSensor tripped, and it does not retrigger any activities or scene triggers/watches that may be associated with it (at least, not by default).

As of Reactor 3.0, each group can have its own _activities_, a list of actions to be performed when the group state changes. This sets the stage for [creating modular logic](Modular-Logic).

> TIP: Keep this simple rule in mind when creating your logic: group activities and triggers are only fired when there is a _change_ in logical state (_true_ to _false_ or _false_ to _true_).