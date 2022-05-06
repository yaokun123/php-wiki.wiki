> 1、php-grpc-gen下载

```
php-grpc-gen下载不了怎么办？docker来解决。在安装docker的环境中执行如下命令

docker run --rm -it -v ~/proj:/proj llaoj/php-grpc-gen:1.30.0 bash
```

> 2、protoc命令使用php-grpc-gen插件生成php相关文件
```
protoc -I=.  --php_out=. --grpc_out=. --plugin=protoc-gen-grpc=/opt/grpc/bin/grpc_php_plugin *.proto
```

> 3、hystrix熔断
```
hystrix.CommandConfig{
  Timeout: 1000,
  //默认20 。熔断器请求阀值，意思是有20个请求才进行 错误百分比计算
  RequestVolumeThreshold:20,
  //就是错误百分比。默认50（50%）
   ErrorPercentThreshold:50,
   //过多长时间，熔断器再次检测是否开启。单位毫秒 (默认5秒)
  SleepWindow :5000,     
}
```