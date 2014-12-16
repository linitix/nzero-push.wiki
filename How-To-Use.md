**IMPORTANT** : Before using this module, you need to create an application on your ZeroPush account.

| Endpoint | Description |
|----------|-------------|
| [[notify]] | Sends a notification to a list of device tokens. |
| [[register]] | Registers one or multiple devices and/or updates the devices active status for one or multiple channels (if specified). |
| [[unregister]] | Unregisters one or multiple devices. |
| [[inactive_tokens]] | Returns an array of device tokens along with the time each token was marked inactive. |
| [[set_badge]] | Sets one or multiple devices badge number to a given value. |
| [[subscribe]] | Subscribes one or multiple devices to one or multiple notification channels. |
| [[unsubscribe]] | Unsubscribes one or multiple devices to one or multiple notification channels. |
| [[broadcast]] | Sends a notification to all registered and active devices. If one or multiple channels are specified, only devices subscribed to those channels will receive notifications. |
| [[devices]] | Get a paginated result set of all devices registered to the app. |
| [[device details]] | Get details about a particular device. |
| [[replace device channel subscriptions]] | Replace the channel subscriptions with a new set of channels. This will remove all previous subscriptions of the device. |
| [[append device channel subscriptions]] | Append the channel subscriptions with a set of new channels. |
| [[channels]] | Get a paginated result set of all devices registered to the app. |
| [[channel details]] | Get details about this channel. |
| [[delete channel]] | Unsubscribe all devices and delete this channel. |