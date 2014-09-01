For more information about the [API](https://zeropush.com/documentation/api_reference#unregister).

## Required parameters

| name | type | description |
|------|------|-------------|
| device_tokens | String / Array | Device token(s) to unregister. |

**Possible values** : `device-token` or `[ "device-token-1", "device-token-2" ]`

## Examples

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
```

###### One device token

```javascript
var deviceToken = "token";

zeroPush.register(
    deviceToken,
    function(err, response) {
        if (err) return console.error(err);
        console.log("Device token " + deviceToken + " unregistered");
        console.log(response);
    }
);
```

###### Multiple device tokens

```javascript
var devicesToken = [ "token1", "token2", "token3" ];

zeroPush.unregister(
    devicesToken,
    function (err, response) {
        if (err) return console.error(err);
        console.log("Devices token " + devicesToken.join(" / ") + " unregistered");
        console.log(response);
    }
);
```