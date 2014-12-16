For more information about the [API](https://zeropush.com/documentation/api_reference#devices_index).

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

zeroPush.retrieveSetOfRegisteredDevices(
    page,
    devicesPerPage,
    function(err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```