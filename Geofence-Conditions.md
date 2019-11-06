## Geofence Conditions

The Geofence condition type allows you to react to users arriving or departing geofences. A geofence is a virtual perimeter around a point on the globe. Reactor supports the geofences implemented the Vera mobile apps (Android and iOS).

> openLuup Users: Geofence conditions operate using data not available under openLuup, and so are not available on that platform.

### Operating Modes

When the "Any selected user is home" mode is chosen, the condition will be true if _any of the selected users is home_.  If no users are selected (all checkboxes unchecked), then the condition will be true if any user is home.

When the "Any selected user is NOT home" mode is chosen, then the condition will be true if any of the selected users are not home. If no users are selected (all checkboxes unchecked), then the condition will be true if nobody is home.  

The "Selected user in geofence" location is true when the selected user is marked present in a selected location. The locations are taken from the user's geofencing configuration.

The users listed for these operations are those using geofencing only. If you want to add a geofence condition for a user, make sure geofencing is enabled on a mobile device to which they are logged-in, and at least one geofence is configured.

### Limitations and Caveats

This condition works only with Vera's native implementation of geofencing, supported by Vera's own mobile apps. It does not work with third-party applications, and does not work under openLuup.

Geofence state in Vera is currently not stored in watchable variables, so Reactor has to poll periodically (every minute) and check the status of geofences.  This is only done if geofence conditions are used, and it is only done by the Reactor master device--the master's work is shared with all children that use geofence conditions, so it's as efficient as it can be under the circumstances. But, the polling contributes a small delay to reaction time.

Due to the way that Vera stores its geofence data, the fetch and processing of the data can take several seconds of CPU time. Reactor attempts to optimize this by using short-cut processing for the simple "is home" condition. However, if any geofence condition in any ReactorSensor uses the "Selected user is in geofence" condition mode, then the long-form processing must be used. The long-form check may cause logged warnings about the task taking several seconds, but this warning can be safely ignored and the overall load placed on the system is still quite small. For an importnant additional optimization for users of Vera Plus, Edge and Secure systems, see "Optimizing Geofence Performance" below.

There is no notice (at least, none discovered to date) when geofencing is disabled on a user device, so no way for Reactor to differentiate between current, valid data and stale, invalid data. In these cases, the last known geofence state is the state that persists and continues to be reported.

A known issue with Vera's geofencing is that it does not correctly and immediately initialize the in/out and home states of users when geofences are added or modified. For example, if you drive to your vacation home, and set up a geofence for that location, the app and Vera will not show you in that location, even though you are sitting right there at that moment, until you get some distance from it and then come back into it. See Taming, below. Also, because of this issue, it is possible for the "home/not-home" status of a user to conflict with the "in/out" status of the user's location that is designated as their home (i.e. Vera may say the user is home, when the home location status is "out".

Another issue is that Vera will reuse geofence location IDs when geofences are deleted and new ones are created after. This can be a problem for Reactor because the only way it has to even remotely reliably identify a location is through the combination of the user ID and location ID, and Reactor doesn't get notified when locations are edited or deleted. If a location is deleted (for example, with id 2), and a new location added after (and it receives id 2), a ReactorSensor that was configured to test the prior location may end up testing the replacement location, rather than indicating that the prior location was deleted. Care should be taken when editing locations when the "Selected user in geofence" mode is used, as the edits can cause the location tested to change. Careful scrutiny of the status window will usually reveal what is happening.

### Optimizing Geofence Performance (Vera Plus, Edge, Secure only)

There is an available additional optimization for users of Vera Plus, Edge and Secure. The JSON library (dkjson) that is native to current firmware is quite slow and many versions behind its developer's current release. Upgrading the JSON library and installing an additional optimization package (LPeg) can *dramatically* improve processing speed and reduce system load. 

To upgrade the JSON libary and install LPeg, `ssh` into your Vera Plus/Edge/Secure and run the following commands (copy-paste one line at a time recommended):

If you are on a Vera Plus or Secure, issue the following command to begin:

`echo 'src/gz mios http://dl.mios.com/firmware/mt7621_dev/openwrt/ramips/packages' >> /etc/opkg.conf`

Or, if you are on a Vera Edge, issue this command to start:

`echo 'src/gz mios http://dl.mios.com/firmware/mt7620_dev/openwrt/ramips/packages' >> /etc/opkg.conf`

Then, issue these remaining commands to install the latest dkjson and LPeg, and restart Luup:

```
opkg update
opkg upgrade dkjson
opkg install lpeg
Reload.sh
```

### Taming Vera's Geofences

**Note**: This section is for savvy users on Android. There may be similar things one can on iOS, and if anyone knows how and would like to contribute a write-up, please have at it!

Android users can enable "developer mode" on their devices to gain control over GPS location. By enabling developer mode and installing a GPS manipulation app like "GPS Emulator" (recommended) or "FakeGPS", you can set your position to anywhere in the world. This is great for testing geofencing, or quickly correcting the initialization problems Vera has with new and edited geofences. The author has noticed that although the GPS location change is immediately evident to other location-aware apps on the device (Google Maps, Waze, various weather apps etc.), the Vera app seems to need some other stimulus in order to fully respond to the location change. I've found that taking a brief walk around my house will usually stimulate the app sufficiently that it posts the latest change. Keeping the Vera app's "notify" checkbox on for the geofence is also a must, so you know what's going on.
