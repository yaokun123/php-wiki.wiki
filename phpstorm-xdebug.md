# Phpstorm配置xdebug

## 一、确保你的php版本已经安装xdebug扩展
![](https://github.com/yaokun123/images/blob/master/github/phpstorm/phpinfo-xdebug.png)
如果没有安装xdebug扩展可以自行安装

如果是mac系统，推荐使用[pecl安装](https://github.com/yaokun123/php-wiki/wiki/php-extension-install)

## 二、在php.ini中添加如下配置
```
xdebug.remote_enable = on
xdebug.idekey= "PHPSTROM"
xdebug.remote_port = 9001    #默认的9000端口号已经被php-fpm占用了，修改任意一个未被使用的端口号即可
```

## 三、在phpstorm的配置中搜索xdebug，将端口号改为在php.ini文件中设置的端口号
![](https://github.com/yaokun123/images/blob/master/github/phpstorm/xdebug-debug.png)

## 四、点击第三步定位的Debug上级目录(php)，将本地的环境添加进去,添加之后如下所示
![](https://github.com/yaokun123/images/blob/master/github/phpstorm/xdebug-php.png)

## 五、点击Debug下的DBGp Proxy，填上如下配置,ide key为php.ini中配置的
![](https://github.com/yaokun123/images/blob/master/github/phpstorm/xdebug-dbgp.png)


## 六、点击run->edit configurations
![](https://github.com/yaokun123/images/blob/master/github/phpstorm/xdebug-run.png)


## 七、新加一个wen page
![](https://github.com/yaokun123/images/blob/master/github/phpstorm/xdebug-webpage.png)
如下：
![](https://github.com/yaokun123/images/blob/master/github/phpstorm/xdebug-webpage-add.png)

到此phpstorm的设置就完成了

## 八、下载chrom的xdebug 插件（这里是我自己下载的，可以根据自己需求去下载）
https://github.com/yaokun123/resource/blob/master/xdebug%20helper-1.4.3.crx

## 九、打开chrom的更多工具-》扩展程序。将下载的文件拖进来。
之后浏览器的右上角会出现一个小虫一样的图标
右击，选择管理扩展程序
点击扩展程序
选择phpstorm
![](https://github.com/yaokun123/images/blob/master/github/phpstorm/xdebug-chrom.png)
