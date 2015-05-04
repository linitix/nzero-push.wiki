For more information:

* [v1.5](https://zeropush.readme.io/v1.5/docs/register)

## Required parameters

| name | type | description |
|------|------|-------------|
| device_tokens | Array | Device(s) token to register. |

## Optional parameters

| name | type | description |
|------|------|-------------|
| channels | Array | Channel(s) to which device(s) should be subscribed. |

## Examples

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
```

###### A device token with a channel

```javascript
var deviceTokens = [ "token" ];
var channels = [ "channel" ];

zeroPush.register(deviceTokens, channels, function(err, response) {
  if (err)
    return console.error(err);

  console.log("Device tokens " + deviceTokens.join(",") + " registered on " + channels.join(",");
  console.log(response);
});
```

###### Devices token with channels

```javascript
var devicesTokens = [ "token1", "token2", "token3" ];
var channels = [ "channel1", "channel2" ];

zeroPush.register(deviceTokens, channels, function(err, response) {
  if (err)
    return console.error(err);

  console.log("Device tokens " + deviceTokens.join(",") + " registered on " + channels.join(",");
  console.log(response);
});
```