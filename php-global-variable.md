# 一些全局变量

## 一、全局变量php_core_globals(core_globals)(PG宏)
```
typedef struct _php_core_globals php_core_globals;

# define PG(v) (core_globals.v)
extern ZEND_API struct _php_core_globals core_globals;


struct _php_core_globals {
    ......

    // 6个http相关的全局变量($_POST $_GET $_COOKIE $_SERVER $_ENV $_FILES)
    zval http_globals[6];

    ......
}

/* Track vars */
#define TRACK_VARS_POST		0    // $_POST
#define TRACK_VARS_GET		1    // $_GET
#define TRACK_VARS_COOKIE	2    // $_COOKIE 
#define TRACK_VARS_SERVER	3    // $_SERVER 
#define TRACK_VARS_ENV		4    // $_ENV 
#define TRACK_VARS_FILES	5    // $_FILES
```