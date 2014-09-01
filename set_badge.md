For more information about the [API](https://zeropush.com/documentation/api_reference#set_badge).

## Required parameters

| name | type | description |
|------|------|-------------|
| device_token | String / Array | Device token(s) to set badge on. |
| badge | Number | The badge number to set. |

## Examples

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
```

###### One device token

```javascript
var deviceToken = "token";

zeroPush.setBadge(
    deviceToken,
    function(err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```

###### Multiple device tokens

```javascript
var devicesToken = [ "token1", "token2", "token3" ];

zeroPush.setBadge(
    devicesToken,
    function (err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```