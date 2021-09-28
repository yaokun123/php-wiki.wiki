# php内核分析-生命周期

## 一、概览

生命周期是什么呢？你可以把它看作执行过程，PHP的生命周期也就是它从开始执行到结束执行的过程。

PHP生命周期有五个阶段，分别为模块初始化阶段、请求初始化阶段、执行阶段、请求关闭阶段、模块关闭阶段。只是不同SAPI模式下，请求的情况略有不同，比如FastCGI下只经历了一次模块初始化阶段，接下来所有请求只经历请求初始化、执行脚本、请求关闭阶段。

在初步了解生命周期的五个阶段之后，我们先来讲述在进入模块初始化阶段（php_module_startup）之前PHP所做的工作（本文继续以PHP7.0.12版本的CLI模式）。好了，我们现在开始。

## 二、源码分析

2.1、sapi_module_struct

cli模式下的入口文件是sapi/cli/php_cli.c，打开该文件，定位到主函数main，有没有觉得1180行出现的结构体sapi_module_struct很眼熟？这就是上篇文章SAPI的介绍中提到到结构体，它是扩展PHP对外服务的关键。

```
//sapi/cli/php_cli.c
sapi_module_struct *sapi_module = &cli_sapi_module;
```

先来看一下sapi_module_struct在main/SAPI.h中的定义：(typedef struct _sapi_module_struct sapi_module_struct;)
```
//main/SAPI.h

struct _sapi_module_struct {
	char *name;    //名字，如cli、fpm等
	char *pretty_name;

	int (*startup)(struct _sapi_module_struct *sapi_module);
	int (*shutdown)(struct _sapi_module_struct *sapi_module);

	int (*activate)(void);
	int (*deactivate)(void);

	size_t (*ub_write)(const char *str, size_t str_length);
	void (*flush)(void *server_context);
	zend_stat_t *(*get_stat)(void);
	char *(*getenv)(char *name, size_t name_len);

	void (*sapi_error)(int type, const char *error_msg, ...);

	int (*header_handler)(sapi_header_struct *sapi_header, sapi_header_op_enum op, sapi_headers_struct *sapi_headers);
	int (*send_headers)(sapi_headers_struct *sapi_headers);
	void (*send_header)(sapi_header_struct *sapi_header, void *server_context);

	size_t (*read_post)(char *buffer, size_t count_bytes);
	char *(*read_cookies)(void);

	void (*register_server_variables)(zval *track_vars_array);
	void (*log_message)(char *message);
	double (*get_request_time)(void);
	void (*terminate_process)(void);

	char *php_ini_path_override;

	void (*block_interruptions)(void);
	void (*unblock_interruptions)(void);

	void (*default_post_reader)(void);
	void (*treat_data)(int arg, char *str, zval *destArray);
	char *executable_location;

	int php_ini_ignore;
	int php_ini_ignore_cwd; /* don't look for php.ini in the current directory */

	int (*get_fd)(int *fd);

	int (*force_http_10)(void);

	int (*get_target_uid)(uid_t *);
	int (*get_target_gid)(gid_t *);

	unsigned int (*input_filter)(int arg, char *var, char **val, size_t val_len, size_t *new_val_len);

	void (*ini_defaults)(HashTable *configuration_hash);
	int phpinfo_as_text;

	char *ini_entries;
	const zend_function_entry *additional_functions;
	unsigned int (*input_filter_init)(void);
};
```