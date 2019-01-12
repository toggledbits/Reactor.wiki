House mode conditions allow you to react in two ways: when the house mode becomes any of a selected set of modes (e.g. when the house mode becomes "Away" or "Vacation"), or to a transition between two specific modes (e.g. when the house mode transitions from "Away" to "Home").

### Limitations

The current house mode is not stored by Luup in "watchable" storage (storage that can notify if changed). Therefore, house mode is polled--every minute, the Reactor master device gets the current house mode. If the house mode changes, it notifies any ReactorSensors that have house mode conditions. This causes a slight delay in Reactor's response to a house mode change.

House mode changes are posted to the above-mentioned storage when any change delay completes. It is not possible to "anticipate" a house mode change (i.e. you don't know when the delay period starts).