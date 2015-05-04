For more information:

* [v1.5](https://zeropush.readme.io/v1.5/docs/set_badge)

## Required parameters

| name | type | description |
|------|------|-------------|
| device_tokens | Array | Device token(s) to set badge on. |

## Optional parameters

| name | type | description |
|------|------|-------------|
| badge | Integer | The badge number to set. |

## Examples

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
```

###### One device token

```javascript
var device_tokens = [ "token" ];
var badge = 1;

zeroPush.setBadge(device_tokens, badge, function(err, response) {
  if (err)
    return console.error(err);

  console.log(response);
});
```

###### Multiple device tokens

```javascript
var device_tokens = [ "token1", "token2", "token3" ];
var badge = "+1";

zeroPush.setBadge(device_tokens, badge, function(err, response) {
  if (err)
    return console.error(err);

  console.log(response);
});
```