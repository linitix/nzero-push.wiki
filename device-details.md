For more information:

* [v1.5](https://zeropush.readme.io/v1.5/docs/devices-show)

## Required Parameters

| name | type | description |
|------|------|-------------|
| device_token | String | The token of the device. |

## Example

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
var deviceToken = "token";

zeroPush.device(deviceToken, function(err, response) {
  if (err)
    return console.error(err);

  console.log(response);
});
```