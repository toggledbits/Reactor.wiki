The _Run Scene_ action pretty much does what it says: runs a selected Vera scene.

If the scene contains Lua, the return value of the Lua script determines whether or not the scene actions are run.

When RunScene is executed, any immediate actions are carried out before Reactor continues to the next step in the activity (so the scene's immediate actions are serialized with those of the activity). If the scene contains delayed actions, those will be run as scheduled, but Reactor does not wait for them--execution of the activity continues, and the delayed actions will be run when their time comes. If an activity has several RunScene actions, and each has delayed action groups, all of the delayed groups will be run at their respective scheduled points. If two different RunScene actions end up with groups scheduled to run at the same time, they will both run, but the order in which they run is not defined.

If there are delayed action groups waiting to execute for an activity, and the ReactorSensor's state changes and a new activity is run (e.g. the sensor untrips so the untripped activities are launched), all waiting delayed action groups for the prior activity are killed and will not run.

### Importing Scenes
Version 1.x of Reactor could only run Vera scenes, it didn't have Activities. If you are upgrading to 2.0 from 1.x, you probably have a bunch of scenes you've created just for Reactor. If you wish, you can import these scenes into Reactor, which brings their actions in as part of the current activity. If the Vera scene is then not otherwise needed, you can safely delete it.

### Limitations
The RunScene action uses Reactor's internal scene runner to run the Vera scene. This has some advantages (delayed scene groups survive reloads/reboots, for example), but also some minor limitations:
1. The scene's "last run" timestamp is not updated;
2. If the scene also has assigned notifications, these will not be run (there is no facility in the Luup API for Reactor to launch these notifications).
3. In any scene Lua, global variables (including functions) defined in Startup Lua (the Lua code that you may specify to be executed at system startup) are not visible in the execution environment of scene Lua when a scene is run in Reactor. This is an important but rare circumstance that will only apply to some users, and arises because of Luup's (prudent) security in keeping the plugin environment walled off from the core system environment.

You can get around these limitations by not using the RunScene action, and instead using Vera's native scene runner by doing a "RunScene" action (in service HomeAutomationGateway1) on the root Vera device.

### Scene Changes
Because of the way scene data must be retrieved from Vera, scene data is cached by Reactor. If a scene changes, Reactor will run one cycle of the "old" scene definition before the updated version is cached, so if you're debugging running a scene with Reactor, make sure you run it twice after each change to the scene--the second time should run with your changes as expected.

On openLuup, you need to reload Luup after any scene changes for Reactor to update its cache as described above.