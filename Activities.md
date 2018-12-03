THIS CONTENT NEEDS TO BE COMPLETELY REWRITTEN FOR V2.0

Activities
At the moment, I don't feel it's necessary to build a scene-builder in Reactor. Vera's scene builder isn't that bad. The major problem with Vera's scenes are that the triggering is inadequate, and that running scenes with delayed activity groups fails if Luup reloads or Vera restarts during scene execution.

Reactor addresses both of these problems. Since Reactor is a program logic trigger device, it can trigger any scene on your Vera, simply by using your ReactorSensor as a device trigger in your scenes. In this case, the Vera system runs the scene, and that may be sufficient, as long as you don't have delayed activity groups in your scene. These are "fragile," and Vera will not reschedule and run delayed activity groups in a scene if the Vera reloads or reboots during the delay period.

ReactorScenes is the answer to Vera's fragile scenes. When you use ReactorScenes, Reactor runs the scene rather than Vera running. Reactor tracks the progress of scene execution, and if the scene is interrupted, will restart scene execution from where it left off. ReactorScenes support any Lua that the scene includes, with the usual behavior (the Lua code is run first, and if it returns false, the scene activities are not run; otherwise, they are run).

To make a scene run by Reactor instead of Vera natively, all you need to do is remove any device triggers in the scene itself, and make sure these are conditions in your ReactorSensor (that is, move your triggers out of the scene and into a ReactorSensor). Then, in the "Activities" tab of the ReactorSensor, choose the scene as the "trip" or "untrip" action, as appropriate to your requirements.

You can use ReactorScenes to run all of your scenes. If you follow the above steps for all of your scenes, then all of your scenes will be run by Reactor and you will get the benefit of more robust scene execution that Reactor delivers.

If you also have scenes that you run from your own Lua code, you can still use ReactorScenes. All you need to do is replace the service ID urn:micasaverde-com:serviceId:HomeAutomationGateway1 with the Reactor service ID urn:toggledbits-com:serviceId:Reactor, and change the device number in the action call to the Reactor master device. Reactor implements a RunScene action that functions identically to Vera's native RunScene action (so no further code changes are needed), and will execute any scene on your behalf, even if the scene isn't being driven by a ReactorSensor. For example:

luup.call_action( "urn:micasaverde-com:serviceId:HomeAutomationGateway1", "RunScene", { SceneNum=15 }, 0 )

becomes

luup.call_action( "urn:toggledbits-com:serviceId:Reactor", "RunScene", { SceneNum=15 }, reactorDevice )

## Version 2.0
As of version 2.0, Reactor can run actions directly, without relying on Vera scenes. These "activities" are run when the ReactorSensor trips or untrips. The following action types are available:
* [Device Action](Device-Action) - Run an action on a device (e.g. turn a light on or off, change dimming level or thermostat mode, etc.);
* [Run Lua](RunLua-Action) - Run a Lua script;
* [Run Scene](RunScene-Action) - Run a Vera scene;
* [Delay](Delay-Action) - Delay execution of subsequent actions in the activity;
* [Change House Mode](Change-House-Mode-Action) - Change the current house mode;
* [Comment](#comment-action) - A comment to help you document your activity.

## Limitations

There are two known limitations when Reactor runs the scene actions:
1. Reactor does not update the scene's "last run" timestamp;
2. Reactor cannot launch notifications assigned to the scene (there is no API in Vera to do this).
