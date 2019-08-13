The _Notify_ action sends a notification using an available notification mechanism.

Each notification method has some requirements and limitations; see below.

## Notification Methods

The following notification methods are currently supported.

### Vera-native

The *Vera-native* method sends a notification through Vera's servers using the native Vera notification mechanism, *unless VeraAlerts is installed* (see below). This mechanism is available on all Vera Luup installations, and is the default notification method.

If VeraAlerts is installed *and* its "Process Notifications" setting is turned on, then VeraAlerts overrides Vera's built-in notification mechanism. VeraAlerts will take over the hidden scenes and insert its own Lua code in the scene. This Lua code imports the message and recipient lists, making them uneditable in Reactor--you could edit them, but it would not change in VeraAlerts until you went in there and edited them as well. To avoid the duplication of effort this creates, Reactor detects when VeraAlerts has modified a notification scene and makes the notification uneditable in Reactor from then on. Editing of the notification must take place in VeraAlerts. Reactor will import changes from VeraAlerts any time the Activity tab is opened on the ReactorSensor, just to ensure that both locations shows the same data.

Messages sent using the *Vera-native* method (regardless of whether VeraAlerts is installed or not) do not expand ReactorSensor expression variable references, as they are driven by hidden scenes (the Vera way), and the embedded messages in those scenes cannot be changed "on the fly" (they require a Luup restart to take effect). If you need to include expression variable values in your message, use a method other than *Vera-native*.

### VeraAlerts Direct

The *VeraAlerts Direct* method uses the VeraAlerts `SendAlert` action to directly send a message without passing through Vera built-in scene-based notification mechanism. By using this direct action, messages may contain expression variable references using the usual `{variableName}` syntax.

### Prowl

The Prowl method sends the requested message to the Prowl servers. Setup of the `ProwlAPIKey` on the Reactor master device is a prerequisite to using this method. An API key can be sourced from the Prowl service by registering for an account at https://www.prowlapp.com/ and then creating an API key at https://prowlapp.com/api_settings.php

Prowl method messages may contain expression variable references using the usual `{variableName}` syntax.

### Syslog

The *Syslog* method sends the message in a Syslog UDP datagram to a server (target port 514). The IP address of the server must be specified.

Syslog messages may contain expression variable references using the usual `{variableName}` syntax.

### User URL

The *User URL* method sends an HTTP GET request to a specific URL. The special keyword `{message}` can be included anywhere in the URL to insert the message text. The most common place for this is in the query parameters, for example: `http://myserver/appnotify?text={message}`
