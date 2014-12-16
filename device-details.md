For more information about the [API](https://zeropush.com/documentation/api_reference#devices_show).

## Required Parameters

| name | type | description |
|------|------|-------------|
| device_token | String | The token of the device. |

## Example

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
var deviceToken = "token";

zeroPush.retrieveDeviceDetails(
    deviceToken,
    function(err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```