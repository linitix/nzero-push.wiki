For more information:

* [v1.5](https://zeropush.readme.io/v1.5/docs/channels)

## Optional parameters

| name | type | description |
|------|------|-------------|
| page | Number | The page indicates where to begin in the collection of channels. |
| per_page | Number | The number of channels per page. Maximum of 100 and defaults to 25. |

## Example

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
var page = 1;
var channelsPerPage = 5;

zeroPush.channels(page, channelsPerPage, function(err, response) {
  if (err)
    return console.error(err);

  console.log(response);
});
```