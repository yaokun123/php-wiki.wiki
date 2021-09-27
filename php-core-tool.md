# php内核分析-源码分析的环境和工具

## 一、工具清单

* PHP7.0.12
* GDB
* CLion

## 二、源码下载及安装

```
$ wget http://php.net/distributions/php-7.0.12.tar.gz
$ tar zxvf php-7.0.12.tar.gz
$ cd php-7.0.12/
$ ./configure --prefix=/usr/local/php7 --enable-debug --enable-fpm
$ make && sudo make install
```


参考：
https://www.cnblogs.com/pingyeaa/p/9547595.html
https://zhuanlan.zhihu.com/p/78454124