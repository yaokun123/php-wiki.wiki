> 1、php-grpc-gen下载

```
php-grpc-gen下载不了怎么办？docker来解决。在安装docker的环境中执行如下命令

docker run --rm -it -v ~/proj:/proj llaoj/php-grpc-gen:1.30.0 bash
```

> 2、protoc命令使用php-grpc-gen插件生成php相关文件
```
protoc -I=.  --php_out=. --grpc_out=. --plugin=protoc-gen-grpc=/opt/grpc/bin/grpc_php_plugin *.proto
```

