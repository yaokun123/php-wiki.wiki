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