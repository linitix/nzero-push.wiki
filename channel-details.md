For more information:

* [v1.5](https://zeropush.readme.io/v1.5/docs/channelschannel_name)

## Required Parameters

| name | type | description |
|------|------|-------------|
| channel_name | String | The name of channel to query. |

## Example

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
var channelName = "channel9";

zeroPush.channel(channelName, function(err, response) {
  if (err)
    return console.error(err);

  console.log(response);
});
```