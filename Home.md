Welcome to the jqueue wiki!

# Getting Started

## Import module
```javascript
  var jqueue = require('jqueue');
```

## Init jqueue
- dependency: [node-mysql] (https://www.npmjs.com/package/node-mysql)

**Important:** It's necessary call init before call any other method!
```javascript
  var jqueue = require('jqueue');
  var db = require('node-mysql');
    
  var conncetionInfo = {
    host     : 'set host here',
    user     : 'set user here',
    password : 'set password here',
    database : 'jqueue'
  };

  var dataSource = new db.DB(conncetionInfo);

  jqueue.init(dataSource, function() {
    console.log('I am alive!');
  });
```

## Use

**parameters:** queueName, volatile, callback;
- queueName: (STRING) name of the queue to be used, if the queue did not exist it will be created (mandatory)
- volatile: (BOOLEAN) if true the queue will storage in memory, default: false (optional)
- callback (FUNCTION) is the callback function (mandatory)

```javascript
  // disk storage
  jqueue.use('myqueue', function(error, queue) {
    console.log('I am a queue object', queue);
  });
```

```javascript
  // disk storage
  jqueue.use('myqueue', false, function(error, queue) {
    console.log('I am a queue object', queue);
  });
```

```javascript
  // memory storage
  jqueue.use('myqueue', true, function(error, queue) {
    console.log('I am a queue object', queue);
  });
```