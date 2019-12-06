# Linux设置缩进

## 一、针对某个用户还是所有用户
```
1、如果是针对某一个用户的话，那就去该用户的宿主目录下，编辑.vimrc文件
2、如果是针对所有用户的话，那就编辑/etc/vimrc文件
```

## 二、设置tab键的空格数量
```
:set tabstop=4
或
:set ts=4
:set expandtab
```

## 三、设置代码自动缩进
```
:set autoindent
```

## 四、设置map
```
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