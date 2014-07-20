For more information about the [API](https://zeropush.com/documentation/api_reference#register).

## Required parameters

| name | type | description |
|------|------|-------------|
| device_token | String / Array | Device(s) token to register. |

**Possible values** : `device-token` or `[ "device-token-1", "device-token-2" ]`

## Optional parameters

| name | type | description |
|------|------|-------------|
| channel | String / Array | Channel(s) to which device(s) should be subscribed. |

**Possible values** : `channel` or `[ "channel-1", "channel-2" ]`

## Examples

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
```

###### Only a device token

```javascript
var deviceToken = "token";

zeroPush.register(
    deviceToken,
    function(err) {
        if (err) return console.error(err);
        console.log("Device token " + deviceToken + " registered");
    }
);
```

###### A device token with a channel

```javascript
var deviceToken = "token";
var channel = "channel";

zeroPush.register(
    deviceToken,
    channel,
    function(err) {
        if (err) return console.error(err);
        console.log("Device token " + deviceToken + " registered on " + channel);
    }
);
```

###### A device token with channels

```javascript
var deviceToken = "token";
var channels = [ "channel1", "channel2" ];

zeroPush.register(
    deviceToken,
    channels,
    function (err) {
        if (err) return console.error(err);
        console.log("Device token " + deviceToken + " registered on " + channels.join(" / "));
    }
);
```
###### Only devices token

```javascript
var devicesToken = [ "token1", "token2", "token3" ];

zeroPush.register(
    devicesToken,
    function (err) {
        if (err) return console.error(err);
        console.log("Devices token " + devicesToken.join(" / ") + " registered");
    }
);
```

###### Devices token with a channel

```javascript
var devicesToken = [ "token1", "token2", "token3" ];
var channel = "channel";

zeroPush.register(
    devicesToken,
    channel,
    function (err) {
        if (err) return console.error(err);
        console.log("Devices token " + devicesToken.join(" / ") + " registered on " + channel);
    }
);
```

###### Devices token with channels

```javascript
var devicesToken = [ "token1", "token2", "token3" ];
var channels = [ "channel1", "channel2" ];

zeroPush.register(
    devicesToken,
    channels,
    function (err) {
        if (err) return console.error(err);
        console.log("Devices token " + devicesToken.join(" / ") + " registered on " + channels.join(" / "));
    }
);
```