For more information about the [API](https://zeropush.com/documentation/api_reference#unsubscribe).

## Required Parameters

| name | type | description |
|------|------|-------------|
| device_token | String / Array | Token of device(s) to subscribe. |
| channel | String / Array | Channel(s) to which the device(s) should be subscribed. |

## Examples

```javascript
var ZeroPush = require("nzero-push");

var zeroPush = new ZeroPush("your-auth-token");
```

###### One device token in a channel

```javascript
var requiredParams = {
    device_token: "token",
    channel: "channel"
};

zeroPush.unsubscribe(
    requiredParams,
    function(err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```

###### One device token in multiple channels

```javascript
var requiredParams = {
    device_token: "token",
    channel: [ "channel-1", "channel-2", "channel-3" ]
};

zeroPush.unsubscribe(
    requiredParams,
    function(err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```

###### Multiple device tokens in a channel

```javascript
var requiredParams = {
    device_token: [ "token1", "token2", "token3" ],
    channel: "channel"
};

zeroPush.unsubscribe(
    requiredParams,
    function (err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```

###### Multiple device tokens in multiple channels

```javascript
var requiredParams = {
    device_token: [ "token1", "token2", "token3" ],
    channel: [ "channel-1", "channel-2", "channel-3" ]
};

zeroPush.unsubscribe(
    requiredParams,
    function (err, response) {
        if (err) return console.error(err);
        console.log(response);
    }
);
```