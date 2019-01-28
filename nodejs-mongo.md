# Nodejs的操作mongodb

## 一、安装mongodb
```
npm install mongodb
```

## 二、创建数据库
要在 MongoDB 中创建一个数据库，首先我们需要创建一个 MongoClient 对象，然后配置好指定的 URL 和 端口号。

如果数据库不存在，MongoDB 将创建数据库并建立连接。
```
var MongoClient = require('mongodb').MongoClient;

//连接test数据库
var url = "mongodb://localhost:27017/test";
 
MongoClient.connect(url, function(err, db) {
  if (err) throw err;
  console.log("数据库已创建!");
  db.close();
});
```

## 三、创建集合
我们可以使用 createCollection() 方法来创建集合：
```
var MongoClient = require('mongodb').MongoClient;
var url = 'mongodb://localhost:27017/test';
MongoClient.connect(url, function (err, db) {
    if (err) throw err;
    console.log('数据库已创建');
    var dbase = db.db("test");
    dbase.createCollection('col', function (err, res) {
        if (err) throw err;
        console.log("创建集合!");
        db.close();
    });
});
```

## 四、数据库操作( CURD )
与 MySQL 不同的是 MongoDB 会自动创建数据库和集合，所以使用前我们不需要手动去创建。

* 1、插入数据
以下实例我们连接数据库 test 的 col 表，并插入一条数据条数据，使用 insertOne()：
```
var MongoClient = require('mongodb').MongoClient;
var url = "mongodb://localhost:27017/";
 
MongoClient.connect(url, function(err, db) {
    if (err) throw err;
    var dbo = db.db("test");
    var myobj = { name: "张三", age: 18 };
    dbo.collection("site").insertOne(myobj, function(err, res) {
        if (err) throw err;
        console.log("文档插入成功");
        db.close();
    });
});
```

如果要插入多条数据可以使用 insertMany()：
```
var MongoClient = require('mongodb').MongoClient;
var url = "mongodb://localhost:27017/";
 
MongoClient.connect(url, function(err, db) {
    if (err) throw err;
    var dbo = db.db("test");
    var myobj =  [
        { name: '张三', age: 18},
        { name: '李四', age: 19},
        { name: '王五', age: 20}
       ];
    dbo.collection("col").insertMany(myobj, function(err, res) {
        if (err) throw err;
        console.log("插入的文档数量为: " + res.insertedCount);//res.insertedCount 为插入的条数。
        db.close();
    });
});
```

* 2、查询数据
可以使用 find() 来查找数据, find() 可以返回匹配条件的所有数据。 如果未指定条件，find() 返回集合中的所有数据。

```
var MongoClient = require('mongodb').MongoClient;
var url = "mongodb://localhost:27017/";
 
MongoClient.connect(url, function(err, db) {
    if (err) throw err;
    var dbo = db.db("test");
    var whereStr = {"name":'菜鸟教程'};  // 查询条件
    var whereAll = {};   // 返回集合中所有数据
    dbo.collection("col"). find(whereStr||whereAll).toArray(function(err, result) { 
        if (err) throw err;
        console.log(result);
        db.close();
    });
});
```

* 3、更新数据
我们也可以对数据库的数据进行修改，以下实例将 name 为 "张三" 的 age 改为 180：

更新一条数据
```
var MongoClient = require('mongodb').MongoClient;
var url = "mongodb://localhost:27017/";
 
MongoClient.connect(url, function(err, db) {
    if (err) throw err;
    var dbo = db.db("test");
    var whereStr = {"name":'张三'};  // 查询条件
    var updateStr = {$set: { "age" : 180}};
    dbo.collection("col").updateOne(whereStr, updateStr, function(err, res) {
        if (err) throw err;
        console.log("文档更新成功");
        db.close();
    });
});
```

如果要更新所有符合条的文档数据可以使用 updateMany()：

```
var MongoClient = require('mongodb').MongoClient;
var url = "mongodb://localhost:27017/";
 
MongoClient.connect(url, function(err, db) {
    if (err) throw err;
    var dbo = db.db("test");
    var whereStr = {"name":'张三'};  // 查询条件
    var updateStr = {$set: { "url" : "https://www.runoob.com" }};
    dbo.collection("col").updateMany(whereStr, updateStr, function(err, res) {
        if (err) throw err;
         console.log(res.result.nModified + " 条文档被更新");
        db.close();
    });
});
```

* 4、删除数据

以下实例将 name 为 "张三" 的数据删除 :
```
var MongoClient = require('mongodb').MongoClient;
var url = "mongodb://localhost:27017/";
 
MongoClient.connect(url, function(err, db) {
    if (err) throw err;
    var dbo = db.db("test");
    var whereStr = {"name":'张三'};  // 查询条件
    dbo.collection("site").deleteOne(whereStr, function(err, obj) {
        if (err) throw err;
        console.log("文档删除成功");
        db.close();
    });
});
```

如果要删除多条语句可以使用 deleteMany() 方法
```
var MongoClient = require('mongodb').MongoClient;
var url = "mongodb://localhost:27017/";
 
MongoClient.connect(url, function(err, db) {
    if (err) throw err;
    var dbo = db.db("test");
    var whereStr = { name: "张三" };  // 查询条件
    dbo.collection("site").deleteMany(whereStr, function(err, obj) {
        if (err) throw err;
        console.log(obj.result.n + " 条文档被删除");
        db.close();
    });
});
```

## 五、排序
排序 使用 sort() 方法，该方法接受一个参数，规定是升序(1)还是降序(-1)。

```
var MongoClient = require('mongodb').MongoClient;
var url = "mongodb://localhost:27017/";
 
MongoClient.connect(url, function(err, db) {
    if (err) throw err;
    var dbo = db.db("test");
    var mysort1 = { age: 1 };//按照age升序
    var mysort2 = { age: -1 };//按照age降序
    dbo.collection("col").find().sort(mysort1 || mysort2).toArray(function(err, result) {
        if (err) throw err;
        console.log(result);
        db.close();
    });
});
```

## 六、查询分页
如果要设置指定的返回条数可以使用 limit() 方法，该方法只接受一个参数，指定了返回的条数。

limit()：读取两条数据
```
var MongoClient = require('mongodb').MongoClient;
var url = "mongodb://localhost:27017/";
 
MongoClient.connect(url, function(err, db) {
    if (err) throw err;
    var dbo = db.db("test");
    dbo.collection("col").find().limit(2).toArray(function(err, result) {
        if (err) throw err;
        console.log(result);
        db.close();
  });
});
```

如果要指定跳过的条数，可以使用 skip() 方法。

```
var MongoClient = require('mongodb').MongoClient;
var url = "mongodb://localhost:27017/";
 
MongoClient.connect(url, function(err, db) {
    if (err) throw err;
    var dbo = db.db("test");
    dbo.collection("col").find().skip(2).limit(2).toArray(function(err, result) {
        if (err) throw err;
        console.log(result);
        db.close();
  });
});
```

## 七、连接操作
mongoDB 不是一个关系型数据库，但我们可以使用 $lookup 来实现左连接。

```
例如我们有两个集合数据分别为：
集合1：orders
[
  { _id: 1, product_id: 154, status: 1 }
]

集合2：products
[
  { _id: 154, name: '笔记本电脑' },
  { _id: 155, name: '耳机' },
  { _id: 156, name: '台式电脑' }
]

$lookup 实现左连接:

var MongoClient = require('mongodb').MongoClient;
var url = "mongodb://127.0.0.1:27017/";
 
MongoClient.connect(url, function(err, db) {
  if (err) throw err;
  var dbo = db.db("test");
  dbo.collection('orders').aggregate([
    { $lookup:
       {
         from: 'products',            // 右集合
         localField: 'product_id',    // 左集合 join 字段
         foreignField: '_id',         // 右集合 join 字段
         as: 'orderdetails'           // 新生成字段（类型array）
       }
     }
    ]).toArray(function(err, res) {
    if (err) throw err;
    console.log(JSON.stringify(res));
    db.close();
  });
});
```

## 八、删除集合
我们可以使用 drop() 方法来删除集合：
```
var MongoClient = require('mongodb').MongoClient;
var url = "mongodb://localhost:27017/";
 
MongoClient.connect(url, function(err, db) {
    if (err) throw err;
    var dbo = db.db("test");
    // 删除 test 集合
    dbo.collection("col").drop(function(err, delOK) {  // 执行成功 delOK 返回 true，否则返回 false
        if (err) throw err;
        if (delOK) console.log("集合已删除");
        db.close();
    });
});
```
