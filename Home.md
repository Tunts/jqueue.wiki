Welcome to the jqueue wiki!

<h1>Getting Started</h1>

<h2> Import module</h2>
```javascript
  var jqueue = require('jqueue');
```

<h2> Init jqueue</h2>
- dependency: node-mysql
```javascript
  var jqueue = require('jqueue');
  var db = require('node-mysql');
    
  var conncetionInfo = {
    host     : 'localhost',
    user     : 'root',
    password : 'root',
    database : 'jqueue'
  };

  var dataSource = new db.DB(conncetionInfo);

  jqueue.init(dataSource, function() {
    console.log('I\'m alive!');
  });
```