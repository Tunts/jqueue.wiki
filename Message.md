# Message Object

## Getters
- getId(): will return the message id;
- getData(): will return the content of the message;
- getStatus(): will return the status of the message;
- getDelay(): will return the delay of the message, if it not have been inserted into a queue;
- getPriority(): will return the priority of the message;
- getDateTime(): will return the time when the message was ready;
- getTimeToRun(): will return the time to run;
- getQueueName(): will return the name of the queue.
- getTag(): will return the tag of the message.

## Release

Parameters: delay, callback.

- delay: (INT) delay in seconds, default: 0 (optional);
- tag: (STRING) new tag to the message, default: null;
- callback (FUNCTION) the callback function (mandatory).

```javascript
// not delayed
message.release(function(error) {
  if(!error) {
    console.log('success');
  }
});
```

```javascript
// 3 seconds delayed
message.release(3, function(error) {
  if(!error) {
    console.log('success');
  }
});
```

```javascript
// 3 seconds delayed and tag 'testTag'
message.release(3, 'testTag', function(error) {
  if(!error) {
    console.log('success');
  }
});
```

```javascript
// you have to set delay to set tag
// if you do not want delay set delay to 0

// not delayed and tag 'testTag'
message.release(0, 'testTag', function(error, message) {
  if(!error && message) {
    console.log('I am a message object', message);
  }
});
```

## Touch

Parameters: callback.

- callback (FUNCTION) the callback function (mandatory).

```javascript
message.touch(function(error) {
  if(!error) {
    console.log('success');
  }
});
```

## Delete

Parameters: callback.

- callback (FUNCTION) the callback function (mandatory).

```javascript
message.delete(function(error) {
  if(!error) {
    console.log('success');
  }
});
```

## Bury

Parameters: callback.

- callback (FUNCTION) the callback function (mandatory).

```javascript
message.bury(function(error) {
  if(!error) {
    console.log('success');
  }
});
```