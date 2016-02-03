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

## Release

Parameters: delay, callback.

- delay: (INT) delay in seconds, default: 0 (optional);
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