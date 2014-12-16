For more information about the [API](https://zeropush.com/documentation/api_reference#devices_update_patch).

## Required Parameters

| name | type | description |
|------|------|-------------|
| device_token | String | The token of the device. |
| channel_list | Array | List of channels |

## Example

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
var deviceToken = "token";
var channelList = [ "channel9", "korben" ];

zeroPush.appendDeviceChannelSubscriptions(
    deviceToken,
    channelList,
    function(err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```