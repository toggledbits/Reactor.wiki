Conditions -- The Core of Reactor's Programmable Logic
It's hard to imagine a useful ReactorSensor that doesn't have at least one condition. A condition is a logic test that Reactor will perform, so in order to make Reactor do something, you have to have at least one condition to test something.

Conditions are organized into one or more condition groups. You may create as many condition groups as you need. For a ReactorSensor to trip, all conditions in the group must be met for the group to be true, so this is a boolean and operation. That is, if a condition group has three tests A, B, and C, the group itself will only be true if the boolean test A AND B AND C results in true.

Among all of the condition groups, if any condition group is true, then the ReactorSensor will be tripped. This is a boolean or operation. That is, if there are three condition groups G1, G2, and G3, the ReactorSensor will be tripped when G1 OR G2 OR G3 yields true.

There are currently eight different condition types. Let's look at all of them.

Service (State Variable) Conditions
A service condition reacts to a change in the value of a state variable associated with a device. Whenever device state changes, the ReactorSensor re-evaluates the condition to see if it should trip in response. Every Luup device stores its condition in state variables. To create a service condition, you select the device you want to watch, the service variable that should be watched, and set the condition and value appropriate to the test. For example, if device #17 was a motion sensor, when you select that device from the device list, the variable list will change to the list of variables defined for the device. One of these variables will be "Tripped," which is the tripped condition of the motion sensor, so you would choose that. You would then choose the condition "equals" and set the value to "1" to see if the sensor is tripped.

This is very similar to scene device triggers in Luup, with one key difference. With scene device triggers, you can only react to the predefined events that are defined for the device, and this is usually a small subset of everything that is available. Reactor allows you to set a condition based on the value of any variable that is set on the device.

Sidebar: UPnP Services and State Variables in Vera/Luup
State variables in Luup are (loosely) based on UPnP. A state variable is identified not just by its name, but also by the "service" that owns it. A service is basically a container for behavior. A light switch, for example, implements the behaviors defined by the urn:upnp-org:serviceId:SwitchPower1 service, and includes state variables "Target" and "Status" in that service. A dimmer usually implements the SwitchPower1 service as well, because you can turn the controlled light on and off, but also implements the urn:upnp-org:serviceId:Dimming1 service, which includes behavior and state for maintaining the dimming level, ramp levels, etc. In that way, it's possible to easily say that the dimmer implements the behavior of both a switch and a dimmer, without duplicating the functionality for each device type.

To write service condition tests in Reactor, you don't always need to know what service implements the state variable you are looking to test, but it helps. It is often the case that two different services used by a device will define state variables with the same name (the "Status" and "Mode" names, for example, are often used by several services). These are unique state variables to each service, because (to reiterate) state variables are identified by both the service ID and their name (that is, the name alone is not unique, but the combination of name and service ID must be). In Vera UI7, unfortunately, the variable list on a device's Advanced tab only shows the name, and not the service ID, so that can be confusing, especially to new users. But, if you hover over the name, you'll see the service ID, and if you try two or more state variables that appear to have the same name, you'll note that the service ID is different for each. In Reactor's interface, the service ID isn't shown, unless there's a "collision"--the same named state variable exists on the same device in two or more different services. In this case, Reactor will show an abbreviated version of the service ID together with the variable name for all of them, so you know which one you are picking.

Service Condition Options
To the right of the service condition value is a downward-pointing arrow that opens the options pane for the condition. Service conditions currently have four options: sequence restriction, sustain, repeat, and latch.

The sequence restriction is used when the order of triggering is important to the condition's meaning. For example, let's say we want a ReactorSensor that trips when a door sensor is tripped (door opened) while the house is in Away mode, but not if the door is open when the house enters Away mode (perhaps the door is still open because you haven't left yet). That is, the Away mode transition has to come before the door opening for the condition to be met (true). To implement this, the group would have two conditions. The first would be a House Mode condition for Away mode. The second would be a service condition that matches the Tripped=1 state of the door sensor, plus the selection in the options of the first condition from the "Only after" dropdown. This means that the second condition can only become true if the change of the door sensor's Tripped state from 0 to 1 occurs after the time at which Away mode became active. If the door is already open when the house enters Away mode, the timestamp of the door opening is before that of the house entering Away mode, so the ReactorSensor will not trip. If the door is then closed, and later opens, then the timestamp of that later opening is after that of the house entering Away mode (meeting the "Only after" sequence restriction), so the ReactorSensor does trip. The additional "within" time specification restricts the success of the condition to the sequence of action occurring within the specified number of seconds (e.g. if B comes after A within X seconds); if 0, which is the default, there is no time restriction.

The "Sustained for" option allows the service condition to become true only if the matching service state is sustained for the set number of seconds. This is useful, for example, if you want to program a condition for a door being left open for more than 5 minutes--you would set a service condition for your door sensor to test if the "Tripped" variable is equal to "1", then add the duration option "For 300 seconds". Any time the door is opened, the state variable value condition is met, but the ReactorSensor will not consider the overall condition met until that state has been sustained for an unbroken period of at least 300 seconds. This timing survives Luup reloads/restarts. You can invert the timing test, and require that a condition not be sustained for more than a set period (e.g. if the light is turned on and off within 10 seconds, turn of all the lights in the room).

The "Repeats" option allows the condition to become true only if the service state match repeats the specified number of times over the specified interval (e.g. a motion sensor trips 3 times in a minute, or a switch is turned on twice--on-off-on--within 10 seconds). This is one of my favorite options, as I use it to make "master" switches where turning a particular switch on and off twice in rapid succession turns off all the lights in the room or on that level.

The "Latch" option fixes the state of a condition, when met, to true until the group of which that condition is a member becomes false, even if the condition test becomes false. It must be used with at least one non-latched condition in the same group, because the non-latched condition is what resets the latched conditions--if you don't have an unlatched condition to reset the latched conditions, the latched conditions will stay latched forever (even if you manually untrip the ReactorSensor).

The service condition options can be closed (hidden) by clicking the upward-facing arrow that appears below them when the options pane is displayed.

Condition Options Pane

 

The above image shows the options pane open, with a sequence being set up between the two conditions (Inhibit Switch #3 Status must change to 1 before the VirtualSwitch #14 Status goes to 1 for the group to be successful/true).

House Mode Conditions
House mode conditions are pretty straight-forward: just select the house modes you want to match. When your house is in any of the selected modes, the condition will be true.

Day of Week Conditions
Day of week conditions allow you to create triggers for certain days of the week, and in particular, on certain days of the month. This allows you to trigger, for example, every Monday, Wednesday, and Friday; or every 2nd Sunday. Simply select the days of the week on which the condition should be true, and select the ordinal for the day, which is "Every" by default, but can also be one of "First", "Second", "Third", "Fourth", "Fifth" or "Last".

Sunrise/Sunset Conditions
The Sunrise/Sunset conditions allow you to create a condition that is active (true) before or after sunrise or sunset, or between sunrise and sunset (or the reverse, for an overnight period). The before and after conditions are equivalent to between conditions, with the start or end condition being midnight, respectively. That is, "before sunset" is equivalent to "between midnight and sunset". The before and after conditions, therefore, operate within the context of a day.

The between and not between conditions can span a day. If one makes a condition, for example, that is "between sunset and sunrise," then, as should be clear, the condition is active (true) throughout the period from sunset through midnight and until sunrise the following day. It is possible and allowed to set a condition to "between sunrise and sunrise" or "between sunset and sunset," and these conditions are always true (as long as their offsets are equal, see below).

The Sunrise/Sunset condition also allows offsets to the specified milestone, so, for example, one could specify that the condition is active from 30 minutes before sunset ("sunset-30") to 30 minutes after sunrise ("sunrise+30"). The offsets are in minutes, and may be negative or zero.

Sunrise/Sunset conditions also have options for the use of civil, nautical, and astronomical dawn and dusk. All sunrise/sunset condition tests require that your time zone and geographical location be properly configured in the Vera or openLuup settings.

Date/Time Conditions
Reactor's Date/Time conditions are a powerful tool for matching date and time ranges. Date/time conditions can be "after", "before", "between", and "not between" specified times and dates.

Date/times may be specified as Y-M-D H:M, M-D H:M, or H:M.

If a date/time specification is Y-M-D H:M, then it refers to an absolute time, a certain year, month, day, hour and minute;
If a date/time specification is M-D H:M, then it refers to a certain time on a recurring day of the month each year;
If a date/time specification is H:M (no date spec), it refers to certain time, recurring daily.
Here are some examples:

"between Jan 1 2018 00:00 and Jul 1 2018 00:00" refers to the entire period from midnight January 1, 2018 through June 30, 2018 23:59:59 (the end time is not included in the span);
"between Jan 1 00:00 and Feb 1 00:00" refers the 744 hour period beginning at midnight every January 1st (of any year) and ending at 23:59:59 on January 31 of that same year (31 days of 24 hours = 744 hours);
"before Jun 10" refers to the period from midnight January 1 of any year to 23:59:59 on June 9 of the same year--from midnight June 10 onward, the condition is not true;
"after Jun 10" is the inverse: active starting at midnight on June 10 in any year through 23:59:59 of December 31 of that same year;
"between Nov 10 and Feb 10" is interesting, because the start date appears to be after the end date--in this case, the period from November 10 of any year to February 10 of the following year is the active period (note this is equivalent to "not between Feb 10 and Nov 10");
"between 10:00 and 22:00" is active between 10am and 10pm on any date;
"between 22:00 and 10:00", like the "Nov 10" example above, the start time being after the end time creates a span over midnight--this condition is active from 10pm any day to 10am the following day.
Note that user interface currently does not go to exceptional lengths to keep you from doing the impossible--caveat user. One could currently, for example, set the condition up as "between Jan 1 2018 00:00 and Feb 2 2014 00:00", and this condition would simply never be met, with no warning from the user interface.

Sometimes it's desirable to split or combine conditions. For example, you may want a ReactorSensor to be active between 10am and noon (12pm) on the first Tuesday of each month. In this case, you simply use a Weekday condition and a Date/Time condition (H:M only) in the same group. The "and" effect of conditions within a group takes care of combining the logic. Similarly, if you want to be active between 10am and 2pm every day of the month of January, you would set up two conditions in one group: the first, a Date/Time condition with "between Jan 1 00:00 and Feb 1 00:00", and the second another Date/Time condition with hours only "between 10:00 and 14:00". Note that this is different from a single Date/Time condition set to "between Jan 1 10:00 and Feb 1 14:00", as the latter would be active at (for example) 2pm, midnight, and 4am on every day of January, where the former is not. Think about it. If it's not clear to you why this would be, please contact me.

Luup Reload Condition
The "Luup Reload" condition is true once after a Luup reload. It resets automatically, and takes no parameters. If you need to trigger a scene on restart or perform other startup activities, this condition offers another way to get that done.

Comments
Condition groups allow you to have any number of comments. These don't affect the condition logic, but are available for you to use as documentation for your conditions so that at some future date, you can remember why things are the way you configured them.