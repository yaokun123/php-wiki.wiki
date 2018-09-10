# Http缓存机制及其原理

## 一、缓存规则解析
为方便大家理解，我们认为浏览器存在一个缓存数据库,用于存储缓存信息。\
在客户端第一次请求数据时，此时缓存数据库中没有对应的缓存数据，需要请求服务器，服务器返回后，将数据存储至缓存数据库中。

HTTP缓存有多种规则，根据是否需要重新向服务器发起请求来分类，我将其分为两大类(强制缓存，对比缓存)

### 强制缓存
![](https://github.com/yaokun123/images/blob/master/github/http/http-cache-force.png)
```

```

### 对比缓存
![](https://github.com/yaokun123/images/blob/master/github/http/http-cache-comparison.png)
```

```