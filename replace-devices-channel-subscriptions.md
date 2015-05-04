For more information:

* [v1.5](https://zeropush.readme.io/v1.5/docs/devices-update-put)

## Required Parameters

| name | type | description |
|------|------|-------------|
| device_tokens | Array | Device token(s). |
| channel_list | Array | List of channels |

## Example

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
var deviceTokens = [ "token"] ;
var channelList = [ "channel9" ];

zeroPush.replaceChannelSubscriptionsForDevices(deviceTokens, channelList, function(err, response) {
  if (err)
    return console.error(err);

  console.log(response);
});
```