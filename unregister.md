For more information:

* [v1.5](https://zeropush.readme.io/v1.5/docs/unregister)

## Required parameters

| name | type | description |
|------|------|-------------|
| device_tokens | Array | Device token(s) to unregister. |

## Examples

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
```

###### One device token

```javascript
var deviceTokens = [ "token" ];

zeroPush.unregister(deviceTokens,function(err, response) {
  if (err)
    return console.error(err);

  console.log("Device tokens " + deviceTokens.join(",") + " unregistered");
  console.log(response);
});
```

###### Multiple device tokens

```javascript
var devicesTokens = [ "token1", "token2", "token3" ];

zeroPush.unregister(deviceTokens,function(err, response) {
  if (err)
    return console.error(err);

  console.log("Device tokens " + deviceTokens.join(",") + " unregistered");
  console.log(response);
});
```