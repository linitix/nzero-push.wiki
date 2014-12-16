For more information about the [API](https://zeropush.com/documentation/api_reference#broadcast).

## Required parameters

### Safari

| name | type | description |
|------|------|-------------|
| title | String | The text of the notification to be displayed |
| body | String | The body of the notification |

### Android GCM

| name | type | description |
|------|------|-------------|
| data | JSON | The payload delivered to the app. |

## Optional parameters

### iOS and Mac

| name | type | description |
|------|------|-------------|
| alert | String / JSON | The text of the notification to be displayed. If you want to customize the notification, you may pass extended arguments as <a href="#alert_json">Alert JSON</a> |
| sound | String | A sound to play along with the notification |
| badge | Integer / String | The number to display on the app's icon badge. badge can also auto-increment or auto-decrement by passing "+1" or "-1" respectively. |
| expiry | Integer | A UNIX epoch date expressed in seconds (UTC) that identifies when the notification is no longer valid and can be discarded. |
| info | String | A JSON dictionary of extra data to send with the notification |
| content_available | Boolean | The presence of this parameter will cause the notification to include the `content_available` key in it's aps payload. The only valid truthy value is 'true'. This is used to implement background fetch. |
| channel | String / Array | Name of the broadcast channel(s) to notify. |
| category | String | A string matching the identifier of a registered interactive notification type. |

#### <a id="alert_json">Alert JSON</a>

| name | type | description |
|------|------|-------------|
| body | String | The text of the alert message. |
| action-loc-key | String | If a string is specified, the system displays an alert with two buttons, whose behavior is described in Table 3-1. The string is used as a key to get a localized string in the current localization to use for the right button’s title instead of “View”. See “[Localized Formatted Strings](https://developer.apple.com/library/ios/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/Chapters/ApplePushService.html#//apple_ref/doc/uid/TP40008194-CH100-SW21)” for more information. |
| loc-key | String | A key to an alert-message string in a `Localizable.strings` file for the current localization (which is set by the user’s language preference). The key string can be formatted with %@ and % n $@ specifiers to take the variables specified in loc-args. See “[Localized Formatted Strings](https://developer.apple.com/library/ios/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/Chapters/ApplePushService.html#//apple_ref/doc/uid/TP40008194-CH100-SW21)” for more information. |
| loc-args | Array | Variable string values to appear in place of the format specifiers in loc-key. See “[Localized Formatted Strings](https://developer.apple.com/library/ios/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/Chapters/ApplePushService.html#//apple_ref/doc/uid/TP40008194-CH100-SW21)” for more information.
| launch-image | String | The filename of an image file in the application bundle; it may include the extension or omit it. The image is used as the launch image when users tap the action button or move the action slider. If this property is not specified, the system either uses the previous snapshot,uses the image identified by the `UILaunchImageFile` key in the application's `Info.plist` file, or falls back to `Default.png`. |

### Safari

| name | type | description |
|------|------|-------------|
| url_args | Array | Array of values to substitute placeholders of `urlFormatString` defined in `website.json`. |
| label | String | The label of the action button, if the user sets the notifications to appear as alerts. This label should be succinct, such as “Details” or “Read more”. If omitted, the default value is “Show”. |
| expiry | Integer | A UNIX epoch date expressed in seconds (UTC) that identifies when the notification is no longer valid and can be discarded. |
| channel | String / Array | Name of the broadcast channel(s) to notify. |

### Android GCM

| name | type | description |
|------|------|-------------|
| collapse_key | String | This parameter specifies an arbitrary string (such as "Updates Available") that is used to collapse a group of like messages when the device is offline, so that only the last message gets sent to the client. This is intended to avoid sending too many messages to the phone when it comes back online. Note that since there is no guarantee of the order in which messages get sent, the "last" message may not actually be the last message sent by the application server. Messages with collapse keys are also called send-to-sync messages. **Note**: GCM allows a maximum of 4 different collapse keys to be used by the GCM server at any given time. In other words, the GCM server can simultaneously store 4 different send-to-sync messages per device, each with a different collapse key. If you exceed this number GCM will only keep 4 collapse keys, with no guarantees about which ones they will be. |
| delay_while_idle | Boolean | This parameter indicates that the message should not be sent immediately if the device is idle. The server will wait for the device to become active, and then only the last message for each collapse_key value will be sent. The default value is false. |
| time_to_live | Integer | This parameter specifies how long (in seconds) the message should be kept on GCM storage if the device is offline. Optional (default time-to-live is 4 weeks, and must be set as a JSON number). |
| channel | String / Array | Name of the broadcast channel(s) to notify. |

## Examples

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
```

###### Broadcast all active iOS and Mac devices

```javascript
var platform = "ios-mac";
var optionalParameters = {
    sound: "Yahoooo!", // a sound called Yahoooo! must be in your application or the default sound will be played
    alert: "A message here!"
};

zeroPush.broadcast(
    platform,
    requiredParameters,
    optionalParameters,
    function (err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```

###### Broadcast all active iOS and Mac devices in a channel

```javascript
var platform = "ios-mac";
var optionalParameters = {
    sound: "Yahoooo!", // a sound called Yahoooo! must be in your application or the default sound will be played
    alert: "A message here!",
    channel: "channel"
};

zeroPush.broadcast(
    platform,
    requiredParameters,
    optionalParameters,
    function (err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```

###### Broadcast all active iOS and Mac devices in multiple channels

```javascript
var platform = "ios-mac";
var optionalParameters = {
    sound: "Yahoooo!", // a sound called Yahoooo! must be in your application or the default sound will be played
    alert: "A message here!",
    channel: [ "channel-1", "channel-2", "channel-3" ]
};

zeroPush.broadcast(
    platform,
    requiredParameters,
    optionalParameters,
    function (err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```

###### Broadcast all active Safari devices

```javascript
var platform = "safari";
var requiredParameters = {
    title: "Nice notification!",
    body: "This is my very nice message about this notification!"
};
var optionalParameters = {
    label: "Read more ..."
};

zeroPush.broadcast(
    platform,
    requiredParameters,
    optionalParameters,
    function (err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```

###### Broadcast all active Safari devices in a channel

```javascript
var platform = "safari";
var requiredParameters = {
    title: "Nice notification!",
    body: "This is my very nice message about this notification!"
};
var optionalParameters = {
    label: "Read more ...",
    channel: "channel"
};

zeroPush.broadcast(
    platform,
    requiredParameters,
    optionalParameters,
    function (err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```

###### Broadcast all active Safari devices in multiple channels

```javascript
var platform = "safari";
var requiredParameters = {
    title: "Nice notification!",
    body: "This is my very nice message about this notification!"
};
var optionalParameters = {
    label: "Read more ...",
    channel: [ "channel-1", "channel-2", "channel-3" ]
};

zeroPush.broadcast(
    platform,
    requiredParameters,
    optionalParameters,
    function (err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```

###### Broadcast all active Android devices

```javascript
var platform = "android";
var requiredParameters = {
    data: {
        message: "Visit GitHub!",
        url: "https://github.com",
        sound: "Yahoooo!", // a sound called Yahoooo! must be in your application
    }
};
var optionalParameters = {
    collapse_key: "Welcome",
    time_to_live: 125
};

zeroPush.broadcast(
    platform,
    requiredParameters,
    optionalParameters,
    function (err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```

###### Broadcast all active Android devices in a channel

```javascript
var platform = "android";
var requiredParameters = {
    data: {
        message: "Visit GitHub!",
        url: "https://github.com",
        sound: "Yahoooo!", // a sound called Yahoooo! must be in your application
    }
};
var optionalParameters = {
    collapse_key: "Welcome",
    time_to_live: 125,
    channel: "channel9"
};

zeroPush.broadcast(
    platform,
    requiredParameters,
    optionalParameters,
    function (err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```

###### Broadcast all active Android devices in multiple channels

```javascript
var platform = "android";
var requiredParameters = {
    data: {
        message: "Visit GitHub!",
        url: "https://github.com",
        sound: "Yahoooo!", // a sound called Yahoooo! must be in your application
    }
};
var optionalParameters = {
    collapse_key: "Welcome",
    time_to_live: 125,
    channel: [ "channel-1", "channel-2", "channel-3" ]
};

zeroPush.broadcast(
    platform,
    requiredParameters,
    optionalParameters,
    function (err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```