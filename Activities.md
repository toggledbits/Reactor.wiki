As of version 2.0, Reactor can run actions directly, without relying on Vera scenes. These "activities" are run when the ReactorSensor trips or untrips. The following action types are available:
* [Device Action](Device-Action) - Run an action on a device (e.g. turn a light on or off, change dimming level or thermostat mode, etc.);
* [Run Lua](Run-Lua-Action) - Run a Lua script;
* [Run Scene](Run-Scene-Action) - Run a Vera scene;
* [Delay](Delay-Action) - Delay execution of subsequent actions in the activity;
* [Change House Mode](Change-House-Mode-Action) - Change the current house mode;
* [Comment](#comment-action) - A comment to help you document your activity.

## Activities and Action Execution

Activities are "durable" across restarts and reloads of Luup. Delayed actions are run at their scheduled times, or as close as possible (if the time is missed during restart/reload, it runs immediately when reload completes).

When switching between tripped and untripped, any delayed actions in the previous activity will be preempted by the new activity. For example, if you have a ReactorSensor with trip actions that turn on a light, wait 60 seconds, and then turn off the light, and your ReactorSensor untrips during the 60-second delay period, the turn off of the light will never happen. In this case, you'd want to make sure your untrip actions also turn off the light.

## Comment Action
The comment action doesn't actually do anything, it's just a placeholder for text that you can use to document your activity.