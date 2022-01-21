# 用户管理

## 一、用户
> 1.1、添加用户
```
useradd -m userName
// -m, --create-home 如果不存在，则创建用户主目录。默认上，如果没有指定此选项并且 CREATE_HOME 没有启用，不会创建主目录。
```

> 1.2、用户添加之后，设置密码：
```
passwd userName
```

> 1.3、删除用户
```
userdel -r userName
// 不带选项使用 userdel，只会删除用户。用户的家目录将仍会在/home目录下。要完全的删除用户信息，使用-r选项
```

> 1.4、切换用户
```
su userNameB
```

## 二、用户组

## 三、用户权限

## 四、环境变量

## 五、总结