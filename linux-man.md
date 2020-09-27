# linux-man

## 一、没有 xx 的手册页条目问题
```
yum install -y man man-pages man-pages-overrides
```

## 二、查看所有手册页
```
man man

       1   Executable programs or shell commands
       2   System calls (functions provided by the kernel)
       3   Library calls (functions within program libraries)
       4   Special files (usually found in /dev)
       5   File formats and conventions eg /etc/passwd
       6   Games
       7   Miscellaneous (including macro packages and conventions), e.g. man(7), groff(7)
       8   System administration commands (usually only for root)
       9   Kernel routines [Non standard]
```

## 三、查看具体手册页
```
man 2 epoll_create

epoll_create：是2类手册
```