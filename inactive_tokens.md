For more information about the [API](https://zeropush.com/documentation/api_reference#inactive_tokens).

## Examples

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");

zeroPush.inactiveTokens(
    function(err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```