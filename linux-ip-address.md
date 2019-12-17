# Linux查看公网ip地址

## 一、curl cip.cc
```
[root@shuidi-pxy-002 conf.d]# curl cip.cc
IP	: 47.103.199.97
地址	: 中国  上海
运营商	: 阿里云/电信/联通/移动/铁通/教育网

数据二	: 上海市 | 阿里云

数据三	: 中国上海上海 | 阿里云

URL	: http://www.cip.cc/47.103.199.97
```

## 二、curl  -s  icanhazip.com

```
[root@shuidi-pxy-002 conf.d]# curl  -s  icanhazip.com
47.103.199.97
```