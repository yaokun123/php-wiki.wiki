# 一些全局变量

## 一、全局变量php_core_globals(core_globals)(PG宏)
```
typedef struct _php_core_globals php_core_globals;

# define PG(v) (core_globals.v)
extern ZEND_API struct _php_core_globals core_globals;


struct _php_core_globals {
    ......

    // 6个http相关的全局变量($_POST $_GET $_COOKIE $_SERVER $_ENV $_FILES)
    // 定义索引的时候还有一个$_REQUEST，其实就是$_POST和$_GET的merge
    zval http_globals[6];

    ......
}
```