# 一些全局变量

## 一、全局变量php_core_globals(core_globals)(PG宏)
```
typedef struct _php_core_globals php_core_globals;

# define PG(v) (core_globals.v)
extern ZEND_API struct _php_core_globals core_globals;
```