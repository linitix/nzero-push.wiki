For more information:

* [v1.5](https://zeropush.readme.io/v1.5/docs/inactive_tokens)

## Optional parameters

| name | type | description |
|------|------|-------------|
| since | Integer | Unix timestamp. Returns all of the devices that have been marked inactive since this time. If parameter is ommitted, all inactive tokens are returned. |

## Examples

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
var since = 1234568790;

zeroPush.inactiveTokens(since, function(err, response) {
  if (err)
    return console.error(err);

  console.log(response);
});
```