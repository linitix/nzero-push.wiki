For more information:

* [v1.5](https://zeropush.readme.io/v1.5/docs/devices)

## Optional parameters

| name | type | description |
|------|------|-------------|
| page | Number | The page indicates where to begin in the collection of devices. |
| per_page | Number | The number of devices per page. Maximum of 100 and defaults to 25. |

## Example

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
var page = 1;
var devicesPerPage = 5;

zeroPush.devices(page, devicesPerPage, function(err, response) {
  if (err)
    return console.error(err);

  console.log(response);
});
```