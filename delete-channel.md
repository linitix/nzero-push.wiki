For more information:

* [v1.5](https://zeropush.readme.io/v1.5/docs/channelschannel_name-1)

## Required Parameters

| name | type | description |
|------|------|-------------|
| channels | Array | Channel names |

## Example

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
var channels = [ "channel9", "korben" ];

zeroPush.deleteChannels(channels, function(err, response) {
  if (err)
    return console.error(err);

  console.log(response);
});
```