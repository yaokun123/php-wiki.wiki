## 一、Nginx 常用模块

| Nginx编译选项 | 模块作用 |
| ------ | ------ |
| ngx_http_core_module | 包含一些核心的http参数配置，对应Nginx的配置区块部分 | 
| ngx_http_assess_module | 访问控制模块，用来控制网站用户对网站的访问 | 
| ngx_http_gzip_module | 压缩模块，对nginx返回的数据压缩，属于性能优化模块 | 
| ngx_http_fastcgi_module | fastcgi模块，和动态应用相关的模块，例如PHP |
| ngx_http_proxy_module | proxy代理模块 |
| ngx_http_upstream_module | 负载均衡模块，可以实现网站的负载均衡功能及节点的健康检查 |
| ngx_http_rewrite_module | URL地址重写模块 |
| ngx_http_limit_conn_module | 限制用户并发连接数模块 |
| ngx_http_limit_reg_module | 限制Nginx request processing rate根据定义的key |
| ngx_http_log_module | 访问日志模块，以指定的格式记录Nginx客户访问日志等信息 |
| ngx_http_auth_basic_module | web认证模块，设置web用户通过账号密码访问Nginx |
| ngx_http_ssl_module | ssl模块，用于加密的http连接，如https |         


## 二、内置变量

```
$uri：当前请求的uri，不带参数
$request_uri：请求的uri，带完整参数
$host：http请求报文中host首部，如果没有则以处理此请求的虚拟主机和主机名代替
$hostname：nginx服务运行在主机的主机名
$remote_addr：客户端IP
$remote_port：客户端端口
$remote_user：使用用户认证时客户端用户输入的用户名
$request_filename：用户请求中的URI经过本地root或alias转换后映射的本地文件路径
$request_mothed：请求方法get/post/put
$server_addr：服务器地址
$server_name：服务器名称
$server_port：服务器端口
$server_protocol：服务器向客户端发送响应时的协议，如http/1.1 http/1.0
$scheme：在请求中使用scheme，如http://xxx.xom中的http
$http_HEADER：匹配请求报文中指定的HEADER
$http_host：匹配请求报文中的host首部
$document_root：当前请求映射到的root配置
```