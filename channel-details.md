For more information about the [API](https://zeropush.com/documentation/api_reference#channels_show).

## Required Parameters

| name | type | description |
|------|------|-------------|
| channel_name | String | The name of channel to query. |

## Example

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
var channelName = "channel9";

zeroPush.retrieveChannelDetails(
    channelName,
    function(err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```