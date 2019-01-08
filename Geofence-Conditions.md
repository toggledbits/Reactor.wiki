## Geofence Conditions

The Geofence condition type allows you to react to users arriving or departing geofences.

When the "Any selected user is home" mode is chosen, the condition will be true if any of the selected users is home.  If no users are selected (all checkboxes unchecked), then the condition will be true if any user is home.

When the "Any selected user is NOT home" mode is chosen, then the condition will be true if any of the selected users are not home. If no users are selected (all checkboxes unchecked), then the condition will be true if nobody is home.  

### Limitations

This condition works only with Vera's native implementation of geofencing, supported by Vera's own mobile apps. It does not work with third-party applications.

Geofence state is not stored in watchable variables, so Reactor has to poll periodically (every minute) and check the status of geofences.  This is only done if geofence conditions are used, and it is only done by the Reactor master device--the master's work is shared with all children that use geofence conditions, so it's as efficient as it can be under the circumstances. But, the polling contributes a small delay to reaction time.

There is no notice (at least, none discovered to date) when geofencing is disabled on a user device, so no way for Reactor to differentiate between current, valid data and stale, invalid data. In these cases, the last known geofence state is the state that persists and continues to be reported.
