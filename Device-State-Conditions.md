A *Device State* condition reacts to a change in device state. Whenever device state changes, the ReactorSensor re-evaluates the condition, and apply any changes in the result state to the condition's parent group and the ReactoSensor's overall (tripped/untripped) state. 

Every Luup device stores its condition in _state variables_. To create a Device State condition, you select the device you want to watch and the state variable that should be watched, and set the condition and value appropriate to the test. For example, if device #17 was a motion sensor, when you select that device from the device list, the state variable list will update to show the list of state variables defined on the device. One of these variables will be "Tripped," which is the tripped condition of the motion sensor, so you would choose that. You would then choose the condition "equals" and set the value to "1" to see if the sensor is tripped.

This is very similar to scene device triggers in Luup, with one key difference: with Vera's native scene device triggers, you can only react to predefined events that are defined for the device, and this is usually a small subset of everything that is available. Reactor allows you to set a condition based on the value of *any* state variable on the device.

If you don't have a firm grasp on what Vera's state variables are, what a service is, and how services, state variables, and actions all work together, please read the [Luup State Variable Tutorial](Luup-State-Variables-Tutorial) in this wiki.

## Operators
The operators should be fairly straight-forward to interpret, but there are a few special ones worth mentioning, and some special cases for the operands:
* Relational operators >, >=, <, and <= require that the values be numeric; if either value is non-numeric, the result is always _false_;
* Comparisons == and <> applied to character strings, and the comparisons `starts with`, `ends with` and `contains`, are case-insensitive;
* The `is TRUE` operator is satisfied when the value is a non-zero number, or any of the strings "y", "yes", "t" or "true" (case-insensitive), and `is FALSE` is satisfied when the value is zero (number) or not one of the foregoing strings;
* The `changes` operator can operate with *terminal values*, or without. If the terminal values are not supplied (left blank), the condition is satisfied (*true*) when the variable takes on any value other than its previous value; the condition will remain _true_ for two seconds and resets itself. If terminal values are given, then the condition is satisfied when the value changes from the *from* value to the *to* value only; in this case, the condition remains _true_ as long as the value is equal to the *to* terminal value.

## Condition Options
Device State conditions support most of the condition options available. Condition options modify the behavior of the condition when the test state changes. For example, the "Sustained For" condition option, when set, requires that the test remain _true_ for a configurable period of time before the condition state goes _true_.

Please see the [Condition Options](Condition-Options) page for detail on the available condition options and usage examples.