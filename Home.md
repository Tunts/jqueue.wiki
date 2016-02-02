Welcome to the jqueue wiki!

# Getting Started

## Import module
```javascript
  var jqueue = require('jqueue');
```

<h2> Init jqueue</h2>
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

- parameters: queueName, volatile*, callback;
