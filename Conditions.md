_Conditions_ are the core of Reactor's programmable logic. It's hard to imagine a useful ReactorSensor that doesn't have at least one condition. A condition is a logic test that Reactor will perform, so in order to make Reactor do something, you have to have at least one condition to test something.

Conditions are organized into one or more _condition groups_. You may create as many condition groups as you need. For a ReactorSensor to trip, all conditions in the group must be met for the group to be true, so this is a boolean `AND` operation. That is, if a condition group has three tests A, B, and C, the group itself will only be _true_ if the boolean test `A AND B AND C` results in _true_.

Among all of the condition groups, if any condition group is _true_, then the ReactorSensor will be tripped. This is a boolean `OR` operation. That is, if there are three condition groups G1, G2, and G3, the ReactorSensor will be tripped when `G1 OR G2 OR G3` yields _true_.

There are currently eight different condition types. Let's look at all of them.


## House Mode Conditions
House mode conditions are pretty straight-forward: just select the house modes you want to match. When your house is in any of the selected modes, the condition will be true.

## Day of Week Conditions
Day of week conditions allow you to create triggers for certain days of the week, and in particular, on certain days of the month. This allows you to trigger, for example, every Monday, Wednesday, and Friday; or every 2nd Sunday. Simply select the days of the week on which the condition should be true, and select the ordinal for the day, which is "Every" by default, but can also be one of "First", "Second", "Third", "Fourth", "Fifth" or "Last".

## Sunrise/Sunset Conditions
The Sunrise/Sunset conditions allow you to create a condition that is active (true) before or after sunrise or sunset, or between sunrise and sunset (or the reverse, for an overnight period). The before and after conditions are equivalent to between conditions, with the start or end condition being midnight, respectively. That is, "before sunset" is equivalent to "between midnight and sunset". The before and after conditions, therefore, operate within the context of a day.

The between and not between conditions can span a day. If one makes a condition, for example, that is "between sunset and sunrise," then, as should be clear, the condition is active (true) throughout the period from sunset through midnight and until sunrise the following day. It is possible and allowed to set a condition to "between sunrise and sunrise" or "between sunset and sunset," and these conditions are always true (as long as their offsets are equal, see below).

The Sunrise/Sunset condition also allows offsets to the specified milestone, so, for example, one could specify that the condition is active from 30 minutes before sunset ("sunset-30") to 30 minutes after sunrise ("sunrise+30"). The offsets are in minutes, and may be negative or zero.

Sunrise/Sunset conditions also have options for the use of civil, nautical, and astronomical dawn and dusk. All sunrise/sunset condition tests require that your time zone and geographical location be properly configured in the Vera or openLuup settings.

## Date/Time Conditions
Reactor's Date/Time conditions are a powerful tool for matching date and time ranges. Date/time conditions can be "after", "before", "between", and "not between" specified times and dates.

Date/times may be specified as Y-M-D H:M, M-D H:M, or H:M.

* If a date/time specification is Y-M-D H:M, then it refers to an absolute time, a certain year, month, day, hour and minute;
* If a date/time specification is M-D H:M, then it refers to a certain time on a recurring day of the month each year;
* If a date/time specification is H:M (no date spec), it refers to certain time, recurring daily.

Here are some examples:

* "between Jan 1 2018 00:00 and Jul 1 2018 00:00" refers to the entire period from midnight January 1, 2018 through June 30, 2018 23:59:59 (the end time is not included in the span);
* "between Jan 1 00:00 and Feb 1 00:00" refers the 744 hour period beginning at midnight every January 1st (of any year) and ending at 23:59:59 on January 31 of that same year (31 days of 24 hours = 744 hours);
* "before Jun 10" refers to the period from midnight January 1 of any year to 23:59:59 on June 9 of the same year--from midnight June 10 onward, the condition is not true;
* "after Jun 10" is the inverse: active starting at midnight on June 10 in any year through 23:59:59 of December 31 of that same year;
* "between Nov 10 and Feb 10" is interesting, because the start date appears to be after the end date--in this case, the period from November 10 of any year to February 10 of the following year is the active period (note this is equivalent to "not between Feb 10 and Nov 10");
* "between 10:00 and 22:00" is active between 10am and 10pm on any date;
* "between 22:00 and 10:00", like the "Nov 10" example above, the start time being after the end time creates a span over midnight--this condition is active from 10pm any day to 10am the following day.

Note that user interface currently does not go to exceptional lengths to keep you from doing the impossible--caveat user. One could currently, for example, set the condition up as "between Jan 1 2018 00:00 and Feb 2 2014 00:00", and this condition would simply never be met, with no warning from the user interface.

Sometimes it's desirable to split or combine conditions. For example, you may want a ReactorSensor to be active between 10am and noon (12pm) on the first Tuesday of each month. In this case, you simply use a Weekday condition and a Date/Time condition (H:M only) in the same group. The "and" effect of conditions within a group takes care of combining the logic. Similarly, if you want to be active between 10am and 2pm every day of the month of January, you would set up two conditions in one group: the first, a Date/Time condition with "between Jan 1 00:00 and Feb 1 00:00", and the second another Date/Time condition with hours only "between 10:00 and 14:00". Note that this is different from a single Date/Time condition set to "between Jan 1 10:00 and Feb 1 14:00", as the latter would be active at (for example) 2pm, midnight, and 4am on every day of January, where the former is not. Think about it. If it's not clear to you why this would be, please contact me.

## Luup Reload Condition
The "Luup Reload" condition is true once after a Luup reload. It resets automatically, and takes no parameters. If you need to trigger a scene on restart or perform other startup activities, this condition offers another way to get that done.

## Comments
Condition groups allow you to have any number of comments. These don't affect the condition logic, but are available for you to use as documentation for your conditions so that at some future date, you can remember why things are the way you configured them.

## Reacting to Reactors Externally
ReactorSensors can be used in conditions by other ReactorSensors. Caution should be used, however, to avoid creating "loops" where two ReactorSensors alternately trip and untrip each other at machine speed. Reactor has built-in rate limiting of both the update frequency and trip-change rate, and will throttle the sensor if either rate exceeds set thresholds (default 30 updates or 5 tripped state changes per minute; configurable via direct variable access).