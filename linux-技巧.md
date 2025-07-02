# 

## 一、Linux新加用户不能登录

```
编辑/etc/ssh/sshd_config文件
找到AllowUsers，并将用户名追加到后面(用空格隔开)
重启ssh服务：service sshd restart
```

## 二、Linux设置缩进
```
1、针对某个用户还是所有用户
  - 如果是针对某一个用户的话，那就去该用户的宿主目录下，编辑.vimrc文件
  - 如果是针对所有用户的话，那就编辑/etc/vimrc文件

2、设置tab键的空格数量
:set tabstop=4
或
:set ts=4
:set expandtab

3、设置代码自动缩进
:set autoindent

4、设置map
function AddTitle()
call setline(1,"#!/bin/bash")
call append(1,"#====================================================")
call append(2,"# Author: yaok")
call append(3,"# Create Date: ". strftime("%Y-%m-%d %H:%M:%S"))
call append(4,"# Description: ")
call append(5,"#====================================================")
endf
map <F4> :call AddTitle()<cr>
```

## 三、