# Queue Object

## Getters
- getName(): will return the name of the queue.

## Put

Parameter: message, delay, priority, callback.
- message: (STRING) the message data (mandatory);
- delay: (INT) delay in seconds, default: 0 (optional);
- priority: (INT) priority of the message, default: 0 (optional);
- callback (FUNCTION) the callback function (mandatory).

```javascript
// not delayed and priority default
queue.put('my message data', function(error, messageId){
  if(!error) {
    console.log('success, message id = ' + messageId);
  }
});
```

```javascript
// 5 seconds delayed and priority default
queue.put('my message data', 5, function(error, messageId){
  if(!error) {
    console.log('success, message id = ' + messageId);
  }
});
```

```javascript
// 5 seconds delayed and priority 1 (higher than default 0)
queue.put('my message data', 5, 1, function(error, messageId){
  if(!error) {
    console.log('success, message id = ' + messageId);
  }
});
```

```javascript
// you need set delay if you want to set priority,
// if you do not want to delay message set delay to 0

// not delayed and priority 1 (higher than default 0)
queue.put('my message data', 0, 1, function(error, messageId){
  if(!error) {
    console.log('success, message id = ' + messageId);
  }
});
```
## Reserve

Parameter: intervalTime, callback.
- intervalTime: (INT) period of check for new messages in milliseconds, default: 1000ms (optional);
- callback (FUNCTION) the callback function (mandatory).

```javascript
// default time interval, if there is no message in queue, message will be undefined
queue.reserve(function(error, message) {
  if(!error && message) {
    console.log('I am a message object', message);
  }
});
```

```javascript
// time interval of 0,5 seconds, if there is no message in queue, message will be undefined
queue.reserve(500, function(error, message) {
  if(!error && message) {
    console.log('I am a message object', message);
  }
});
```

## Watch

## Kick