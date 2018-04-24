# Queue Object

## Getters
- getName(): will return the name of the queue.

## Put

Parameters: message, delay, priority, callback.
- message: (STRING) the message data (mandatory);
- delay: (INT) delay in seconds, default: 0 (optional);
- priority: (INT) priority of the message, default: 0 (optional);
- tag: (STRING) tag of the message, default: null (optional);
- callback (FUNCTION) the callback function (mandatory).

**Important:** Message data needs to be less or equal 4096 bytes.

```javascript
// not delayed and priority default
queue.put('my message data', function(error, messageId) {
  if(!error) {
    console.log('success, message id = ' + messageId);
  }
});
```

```javascript
// 5 seconds delayed and priority default
queue.put('my message data', 5, function(error, messageId) {
  if(!error) {
    console.log('success, message id = ' + messageId);
  }
});
```

```javascript
// 5 seconds delayed and priority 1 (higher than default 0)
queue.put('my message data', 5, 1, function(error, messageId) {
  if(!error) {
    console.log('success, message id = ' + messageId);
  }
});
```

```javascript
// 5 seconds delayed, priority 1 and tag 'testTag'
queue.put('my message data', 5, 1, 'testTag', function(error, messageId) {
  if(!error) {
    console.log('success, message id = ' + messageId);
  }
});
```

```javascript
// you need set delay if you want to set priority,
// if you do not want to delay message set delay to 0

// not delayed and priority 1 (higher than default 0)
queue.put('my message data', 0, 1, function(error, messageId) {
  if(!error) {
    console.log('success, message id = ' + messageId);
  }
});
```

```javascript
// you need set delay and priority if you want to set tag,
// if you do not want to delay message set delay to 0
// if you do not want to priority message set priority to 0

// not delayed, no priority and tag 'testTag'
queue.put('my message data', 0, 0, 'testTag', function(error, messageId) {
  if(!error) {
    console.log('success, message id = ' + messageId);
  }
});
```
## Reserve

Parameters: timeToRun, callback.
- timeToRun: (INT) time to process message in seconds, default: 5 (optional);
- tag: (STRING) tag of the message, default: null (optional);
- callback (FUNCTION) the callback function (mandatory).

**Important:** If there is no message in queue, the message object in callback will be undefined.
timeToRun is the time that the message will be reserved. 

```javascript
// default time to run (5 seconds)
queue.reserve(function(error, message) {
  if(!error && message) {
    console.log('I am a message object', message);
  }
});
```

```javascript
// time to run of 3 seconds
queue.reserve(3, function(error, message) {
  if(!error && message) {
    console.log('I am a message object', message);
  }
});
```

```javascript
// time to run of 3 seconds and tag 'testTag'
queue.reserve(3, 'testTag', function(error, message) {
  if(!error && message) {
    console.log('I am a message object', message);
  }
});
```

```javascript
// you have to set time to run to set tag
// if you do not want time to run set time to run to 5

// not set time to run and tag 'testTag'
queue.reserve(5, 'testTag', function(error, message) {
  if(!error && message) {
    console.log('I am a message object', message);
  }
});
```

## Watch

Parameters: timeToRun, intervalTime, callback.
- timeToRun: (INT) time to process message in seconds, default: 5 (optional);
- intervalTime: (INT) period of check for new messages in milliseconds, default: 1000 (optional);
- tag: (STRING) tag of the message, default: null (optional);
- callback (FUNCTION) the callback function (mandatory).

**Important:** timeToRun is the time that the message will be reserved.
When a message is reserved the watching is stopped, so you need to call watch again if you want a new message

```javascript
// default time to run (5 seconds), default interval time (1000 milliseconds)
queue.watch(function(error, message) {
  if(!error && message) {
    console.log('I am a message object', message);
  }
});
```

```javascript
// time to run of 3 seconds, default interval time (1000 milliseconds)
queue.watch(3, function(error, message) {
  if(!error && message) {
    console.log('I am a message object', message);
  }
});
```

```javascript
// you need set timeToRun if you want to set intervalTime

// time to run of 3 seconds, interval time of 500 millisenconds
queue.watch(3, 500, function(error, message) {
  if(!error && message) {
    console.log('I am a message object', message);
  }
});
```

```javascript
// you need set timeToRun and intervalTime if you want to set tag

// time to run of 3 seconds, interval time of 500 millisenconds and tag 'testTag'
queue.watch(3, 500, 'testTag', function(error, message) {
  if(!error && message) {
    console.log('I am a message object', message);
  }
});
```

```javascript
// watch retuns a function that you can call to interrupt watch
var watcher = queue.watch(function(error, message) {
  if(!error && message) {
    console.log('I am a message object', message);
  }
});

watcher.cancel(); // Stop watching
```

## Kick

Parameters: max, delay, callback.
- max: (INT) maximun number of buried messages to change to ready status (optional);
- delay: (INT) delay in seconds, default: 0 (optional);
- callback (FUNCTION) the callback function (mandatory).

```javascript
// if you do not set a max number, all buried messages will be kicked

// max default (all), not delayed
queue.kick(function(error) {
  if(!error) {
    console.log('success');
  }
});
```

```javascript
// max of 20 messages, not delayed
queue.kick(20, function(error) {
  if(!error) {
    console.log('success');
  }
});
```

```javascript
// you need set max if you want to set delay

// max of 20 messages, 3 seconds delayed
queue.kick(20, 3, function(error) {
  if(!error) {
    console.log('success');
  }
});
```

## KickMessage

Parameters: id, delay, callback.
- id: (INT) id of the buried message (mandatory);
- delay: (INT) delay in seconds, default: 0 (optional);
- callback (FUNCTION) the callback function (mandatory).

```javascript
// id 123, not delayed
queue.kickMessage(123, function(error) {
  if(!error) {
    console.log('success');
  }
});
```

```javascript
// id 123, 5 seconds delayed
queue.kickMessage(123, 5, function(error) {
  if(!error) {
    console.log('success');
  }
});
```