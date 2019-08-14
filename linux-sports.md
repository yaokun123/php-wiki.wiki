# Linux技巧

## 一、查看哪些文件中包含指定字符串
```
find . |xargs grep -n --color "宽"

-n:显示行号
--color:将指定字符串用特殊颜色标识
```

## 二、Vim自动添加注释及智能换行
```
# vi ~/.vimrc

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