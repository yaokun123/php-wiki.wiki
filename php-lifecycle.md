# php内核分析-生命周期

## 一、概览

生命周期是什么呢？你可以把它看作执行过程，PHP的生命周期也就是它从开始执行到结束执行的过程。

PHP生命周期有五个阶段，分别为**模块初始化阶段**、**请求初始化阶段**、**执行阶段**、**请求关闭阶段**、**模块关闭阶段**。只是不同SAPI模式下，请求的情况略有不同，比如FastCGI下只经历了一次模块初始化阶段，接下来所有请求只经历请求初始化、执行脚本、请求关闭阶段。

在初步了解生命周期的五个阶段之后，我们先来讲述在进入模块初始化阶段（php_module_startup）之前PHP所做的工作（本文继续以PHP7.0.12版本的CLI模式）。好了，我们现在开始。

## 二、源码分析

### 2.1、sapi_module_struct

cli模式下的入口文件是sapi/cli/php_cli.c，打开该文件，定位到主函数main，有没有觉得1180行出现的结构体sapi_module_struct很眼熟？这就是上篇文章SAPI的介绍中提到到结构体，它是扩展PHP对外服务的关键。

```
//sapi/cli/php_cli.c
sapi_module_struct *sapi_module = &cli_sapi_module;
```

先来看一下sapi_module_struct在main/SAPI.h中的定义：(typedef struct _sapi_module_struct sapi_module_struct;)
```
//main/SAPI.h

struct _sapi_module_struct {
	char *name;                                                   //名字，如cli、fpm等
	char *pretty_name;                                            //更容易理解的名字

	int (*startup)(struct _sapi_module_struct *sapi_module);     //模块启动时调用的函数（函数指针）
	int (*shutdown)(struct _sapi_module_struct *sapi_module);    //模块结束时调用的函数

	int (*activate)(void);                                       //处理request时需要调用的函数
	int (*deactivate)(void);                                     //处理完request要调用的函数

	size_t (*ub_write)(const char *str, size_t str_length);      //用于输出数据
	void (*flush)(void *server_context);                         //刷新缓存
	zend_stat_t *(*get_stat)(void);                              //判断对执行的文件是否有执行权限
	char *(*getenv)(char *name, size_t name_len);                //获取函数变量的函数指针

	void (*sapi_error)(int type, const char *error_msg, ...);    //错误处理函数指针

	int (*header_handler)(sapi_header_struct *sapi_header, sapi_header_op_enum op, sapi_headers_struct *sapi_headers);    //调用header()时被调用的函数
	int (*send_headers)(sapi_headers_struct *sapi_headers);      //发送全部header的函数指针
	void (*send_header)(sapi_header_struct *sapi_header, void *server_context);    //发送某一个header的函数指针

	size_t (*read_post)(char *buffer, size_t count_bytes);       //获取HTTP POST中数据的函数指针
	char *(*read_cookies)(void);                                 //获取COOKIE

	void (*register_server_variables)(zval *track_vars_array);   //从$_SERVER中获取变量的函数指针
	void (*log_message)(char *message);                          //输出错误信息函数指针
	double (*get_request_time)(void);                            //获取请求时间的函数指针
	void (*terminate_process)(void);                             //调用exit退出时的函数指针

	char *php_ini_path_override;                                 //PHP的ini文件被复写的地址

	void (*block_interruptions)(void);
	void (*unblock_interruptions)(void);

	void (*default_post_reader)(void);                           //负责解析POST数据
	void (*treat_data)(int arg, char *str, zval *destArray);     //对数据进行处理
	char *executable_location;                                   //执行的地理位置

	int php_ini_ignore;                                          //是否不使用任何ini配置文件
	int php_ini_ignore_cwd;                                      //忽略当前路径的php.ini
	int (*get_fd)(int *fd);                                      //获取执行文件的fd的函数指针

	int (*force_http_10)(void);                                  //强制使用http1.0版本的函数指针

	int (*get_target_uid)(uid_t *);                              //获取执行程序的uid函数指针
	int (*get_target_gid)(gid_t *);                              //获取执行程序的gid函数指针

	unsigned int (*input_filter)(int arg, char *var, char **val, size_t val_len, size_t *new_val_len);    //对输入进行过滤的函数指针，比如将输入参数填充到自动全局变量$_GET、$_POST、$_COOKIE中

	void (*ini_defaults)(HashTable *configuration_hash);         
	int phpinfo_as_text;                                         //是否输出phpinfo信息 //默认的ini配置的函数指针，把ini配置信息在HashTable中

	char *ini_entries;                                           //执行时附带的ini配置，可以使php -d设置
	const zend_function_entry *additional_functions;             //每个SAPI模块特有的一些函数注册，比如cli的cli_get_process_title
	unsigned int (*input_filter_init)(void);                     
};
```


> SAPI下的每一个模式都实现了该结构体，比如在CLI中：

```
//sapi/cli/php_cli.c


static sapi_module_struct cli_sapi_module = {
	"cli",				/* name */
	"Command Line Interface",    	/* pretty name */

	php_cli_startup,		/* startup */
	php_module_shutdown_wrapper,	/* shutdown */

	NULL,				/* activate */
	sapi_cli_deactivate,		/* deactivate */

	sapi_cli_ub_write,		/* unbuffered write */
	sapi_cli_flush,			/* flush */
	NULL,				/* get uid */
	NULL,				/* getenv */

	php_error,			/* error handler */

	sapi_cli_header_handler,	/* header handler */
	sapi_cli_send_headers,		/* send headers handler */
	sapi_cli_send_header,		/* send header handler */

	NULL,				/* read POST data */
	sapi_cli_read_cookies,          /* read Cookies */

	sapi_cli_register_variables,	/* register server variables */
	sapi_cli_log_message,		/* Log message */
	NULL,				/* Get request time */
	NULL,				/* Child terminate */

	STANDARD_SAPI_MODULE_PROPERTIES
};
```

> FPM中：

```
//sapi/fpm/fpm/fpm_main.c

static sapi_module_struct cgi_sapi_module = {
	"fpm-fcgi",					/* name */
	"FPM/FastCGI",					/* pretty name */

	php_cgi_startup,				/* startup */
	php_module_shutdown_wrapper,	                /* shutdown */

	sapi_cgi_activate,				/* activate */
	sapi_cgi_deactivate,			        /* deactivate */

	sapi_cgibin_ub_write,			        /* unbuffered write */
	sapi_cgibin_flush,				/* flush */
	NULL,						/* get uid */
	sapi_cgibin_getenv,				/* getenv */

	php_error,					/* error handler */

	NULL,						/* header handler */
	sapi_cgi_send_headers,			        /* send headers handler */
	NULL,						/* send header handler */

	sapi_cgi_read_post,				/* read POST data */
	sapi_cgi_read_cookies,			        /* read Cookies */

	sapi_cgi_register_variables,	                /* register server variables */
	sapi_cgi_log_message,			        /* Log message */
	NULL,						/* Get request time */
	NULL,						/* Child terminate */

	STANDARD_SAPI_MODULE_PROPERTIES
};
```

> 在litespeed中也有相同定义：

```
//sapi/litespeed/lsapi_main.c
static sapi_module_struct lsapi_sapi_module =
{
    "litespeed",
    "LiteSpeed V6.10",
    ......
}
```

### 2.2、sapi_startup

我们继续往下看，在经过一系列变量的初始化后，于1302行又调用了sapi_startup函数。

```
//sapi/cli/php_cli.c

sapi_startup(sapi_module);
```

该函数定义了sapi_globals_struct，也就是我们常说的SG宏，它的主要作用是保存请求的基本信息，比如服务器信息、header、编码等。

```
//main/SAPI.h

typedef struct _sapi_globals_struct {
	void *server_context;
	sapi_request_info request_info;
	sapi_headers_struct sapi_headers;
	int64_t read_post_bytes;
	unsigned char post_read;
	unsigned char headers_sent;
	zend_stat_t global_stat;
	char *default_mimetype;
	char *default_charset;
	HashTable *rfc1867_uploaded_files;
	zend_long post_max_size;
	int options;
	zend_bool sapi_started;
	double global_request_time;
	HashTable known_post_content_types;
	zval callback_func;
	zend_fcall_info_cache fci_cache;
} sapi_globals_struct;
```

### 2.3、sapi_module->startup

们继续往下看，sapi_module调用了startup函数：

```
//sapi/cli/php_cli.c

if (sapi_module->startup(sapi_module) == FAILURE) {
	exit_status = 1;
	goto out;
}
```

然后又调用了CLI在sapi_module_struct中定义的startup对应的钩子函数php_cli_startup：

继续跟进，php_cli_startup函数中又调用了php_module_startup函数：

```
//sapi/cli/php_cli.c

static int php_cli_startup(sapi_module_struct *sapi_module) /* {{{ */
{
	if (php_module_startup(sapi_module, NULL, 0)==FAILURE) {
		return FAILURE;
	}
	return SUCCESS;
}
```

### 2.4、php_module_startup

是不是很眼熟，这不就是模块初始化阶段的函数嘛！原来执行了这么久才到我们的关键点，模块初始化阶段内容比较多，我们通过下一章进行详细剖析。

```
//main/main.c

int php_module_startup(sapi_module_struct *sf, zend_module_entry *additional_modules, uint num_additional_modules)
{
	zend_utility_functions zuf;
	zend_utility_values zuv;
	int retval = SUCCESS, module_number=0;	/* for REGISTER_INI_ENTRIES() */
	char *php_os;
	zend_module_entry *module;
......
}
```

> 注意：我们可以看出来，在PHP五大生命周期开始之前一直都是在sapi目录中执行的，而从php_module_startup也就是模块初始化阶段开始，才执行到了main目录，这意味着PHP的生命周期的第一个阶段是从main目录下开始的。


### 三、模块初始化阶段

我们先来看一下该阶段的每个函数的作用。

### 3.1、sapi_initialize_request_empty函数

```
// main/SAPI.c

SAPI_API void sapi_initialize_empty_request(void)
{
	SG(server_context) = NULL;
	SG(request_info).request_method = NULL;
	SG(request_info).auth_digest = SG(request_info).auth_user = SG(request_info).auth_password = NULL;
	SG(request_info).content_type_dup = NULL;
}
```
这个函数主要为前面定义的SG宏中的成员变量进行初始化。

### 3.2、sapi_activate函数

```
// main/SAPI.c

SAPI_API void sapi_activate(void)
{
	zend_llist_init(&SG(sapi_headers).headers, sizeof(sapi_header_struct), (void (*)(void *)) sapi_free_header, 0);
	SG(sapi_headers).send_default_content_type = 1;

	/*
	SG(sapi_headers).http_response_code = 200;
	*/
	SG(sapi_headers).http_status_line = NULL;
	SG(sapi_headers).mimetype = NULL;
	SG(headers_sent) = 0;
	ZVAL_UNDEF(&SG(callback_func));
	SG(read_post_bytes) = 0;
	SG(request_info).request_body = NULL;
	SG(request_info).current_user = NULL;
	SG(request_info).current_user_length = 0;
	SG(request_info).no_headers = 0;
	SG(request_info).post_entry = NULL;
	SG(request_info).proto_num = 1000; /* Default to HTTP 1.0 */
	SG(global_request_time) = 0;
	SG(post_read) = 0;
	/* It's possible to override this general case in the activate() callback, if necessary. */
	if (SG(request_info).request_method && !strcmp(SG(request_info).request_method, "HEAD")) {
		SG(request_info).headers_only = 1;
	} else {
		SG(request_info).headers_only = 0;
	}
	SG(rfc1867_uploaded_files) = NULL;

	/* Handle request method */
	if (SG(server_context)) {
		if (PG(enable_post_data_reading)
		&& 	SG(request_info).content_type
		&&  SG(request_info).request_method
		&& !strcmp(SG(request_info).request_method, "POST")) {
			/* HTTP POST may contain form data to be processed into variables
			 * depending on given content type */
			sapi_read_post_data();
		} else {
			SG(request_info).content_type_dup = NULL;
		}

		/* Cookies */
		SG(request_info).cookie_data = sapi_module.read_cookies();

		if (sapi_module.activate) {
			sapi_module.activate();
		}
	}
	if (sapi_module.input_filter_init) {
		sapi_module.input_filter_init();
	}
}
```

函数的前半部分主要还是对SG宏的成员变量进行初始化。后半部分先是调用了sapi_module_struct内部实现的activate函数，又调用了input_filter_init函数，但是在CLI模式并没有实现这两个函数，只是返回了NULL。

### 3.3、php_output_startup函数

```
//main/output.c

PHPAPI void php_output_startup(void)
{
	ZEND_INIT_MODULE_GLOBALS(output, php_output_init_globals, NULL);
	zend_hash_init(&php_output_handler_aliases, 8, NULL, NULL, 1);
	zend_hash_init(&php_output_handler_conflicts, 8, NULL, NULL, 1);
	zend_hash_init(&php_output_handler_reverse_conflicts, 8, NULL, reverse_conflict_dtor, 1);
	php_output_direct = php_output_stdout;
}
```

> 我们先来看ZEND_INIT_MODULE_GLOBALS宏做了什么事情：

```
Zend/zend_API.h

#define ZEND_INIT_MODULE_GLOBALS(module_name, globals_ctor, globals_dtor)	\
	globals_ctor(&module_name##_globals);


由代码得知，该宏只是做了一层替换，替换后的内容为：
php_output_init_globals(&output_globals);
```

> 那php_output_init_globals函数又做了什么呢？

```
//main/output.c

static inline void php_output_init_globals(zend_output_globals *G)
{
	ZEND_TSRMLS_CACHE_UPDATE();
	memset(G, 0, sizeof(*G));
}
```

该函数通过memset函数对output_globals进行了内存相关的初始化，我们可以在main/php_output.h中的155行找到它的宏定义OG。

```
//main/php_output.h

# define OG(v) (output_globals.v)
```

OG对应的结构体是php_output_init_globals的入参zend_output_globals，在这里花了些时间，因为没找到定义在哪里，最后发现它也是通过宏定义替换得来的，代码如下：

```
//main/php_output.h

ZEND_BEGIN_MODULE_GLOBALS(output)
	zend_stack handlers;
	php_output_handler *active;
	php_output_handler *running;
	const char *output_start_filename;
	int output_start_lineno;
	int flags;
ZEND_END_MODULE_GLOBALS(output)
```

看似是定义了一个结构体，但是代码中又出现了两个宏，我们再来瞅瞅这两个宏是干嘛的：

```
//Zend/zend_API.h

#define ZEND_BEGIN_MODULE_GLOBALS(module_name)		\
	typedef struct _zend_##module_name##_globals {
#define ZEND_END_MODULE_GLOBALS(module_name)		\
	} zend_##module_name##_globals;
```

原来只是做了个替换而已，替换后的代码如下：

```
//这个是意淫出来的代码
typedef struct _zend_output_globals {
    zend_stack handlers;
    php_output_handler *active;
    php_output_handler *running;
    const char *output_start_filename;
    int output_start_lineno;
    int flags;
} zend_output_globals
```

这才是zend_output_globals最纯粹的定义，写的很是骚气，差点看断片。这样看来我们的OG宏对应的就是这个结构体了，姑且认为它是PHP输出相关的结构体。我们继续往下看(php_output_startup)：

```
zend_hash_init(&php_output_handler_aliases, 8, NULL, NULL, 1);
zend_hash_init(&php_output_handler_conflicts, 8, NULL, NULL, 1);
zend_hash_init(&php_output_handler_reverse_conflicts, 8, NULL, reverse_conflict_dtor, 1);
php_output_direct = php_output_stdout;
```

接下来又对三个HashTable进行了初始化，初始化完成后，将php_output_direct指针指向了php_output_stdout函数。php_output_stdout函数的作用是调用fwrite函数，输出字符串到stdout中。代码如下：

```
//main/output.c
static size_t php_output_stdout(const char *str, size_t str_len)
{
	fwrite(str, 1, str_len, stdout);
	return str_len;
}
```

### 3.4、php_startup_ticks函数


```
int php_startup_ticks(void)
{
	zend_llist_init(&PG(tick_functions), sizeof(struct st_tick_function), NULL, 1);
	return SUCCESS;
}

这里又出现了一个PG宏，来看下它的定义
# define PG(v) (core_globals.v)

PG对应的结构体是core_globals，core_globals又对应_php_core_globals，代码如下

extern ZEND_API struct _php_core_globals core_globals;
```

php_core_globals顾名思义，就是php核心的全局变量，定义很多PHP相关的参数，比如内存上限、是否显示错误信息、上传文件大小限制、输入输出编码、禁用的函数等等，这里不再赘述，感兴趣的同学可以去看一下源码。

```
//main/php_globals.h
struct _php_core_globals {
	zend_bool implicit_flush;

	zend_long output_buffering;

	zend_bool sql_safe_mode;
	zend_bool enable_dl;
    ......
};
```

而php_startup_ticks函数就是对PG宏的成员变量tick_functions进行初始化。

### 3.5、gc_globals_ctor函数

```
ZEND_API void gc_globals_ctor(void)
{
	gc_globals_ctor_ex(&gc_globals);
}
```

这里又出现了一个gc_globals，它是与垃圾回收相关的结构体，这段代码是对gc_globals进行初始化。

```
//Zend/zend_gc.c

typedef struct _zend_gc_globals {
	zend_bool         gc_enabled;
	zend_bool         gc_active;
	zend_bool         gc_full;

	gc_root_buffer   *buf;				/* preallocated arrays of buffers   */
    ......

} zend_gc_globals;
```

### 3.6、zend_startup函数

* ++start_memory_manager++：初始化内存管理器，对结构体alloc_globals进行初始化。

* ++virtual_cwd_startup++：virtual_cwd_startup初始化了cwd_globals，根据源码可以看出成员变量都与realpath_cache有关，realpath_cache是什么呢？我们平时在写代码的时候，经常会使用include、include_once、require、require_once等语句导入文件，如果每次使用这些语句都要去对应的目录中寻找目标文件，势必会降低性能，所以官方加入了缓存，以便PHP再次使用时不必到include_path中查找，加快PHP的执行速度。

```
//Zend/zend_virtual_cwd.c

typedef struct _virtual_cwd_globals {
	cwd_state cwd;
	zend_long                   realpath_cache_size;
	zend_long                   realpath_cache_size_limit;
	zend_long                   realpath_cache_ttl;
	realpath_cache_bucket *realpath_cache[1024];
} virtual_cwd_globals;
```

* ++zend_startup_extensions_mechanism++。启动扩展机制，初始化zend_extensions结构体。

```
int zend_startup_extensions_mechanism()
{
	/* Startup extensions mechanism */
	zend_llist_init(&zend_extensions, sizeof(zend_extension), (void (*)(void *)) zend_extension_dtor, 1);
	last_resource_number = 0;
	return SUCCESS;
}
```

* ++提供编译与执行入口++。

```
zend_compile_file = compile_file;
zend_execute_ex = execute_ex;
```

* ++zend_init_opcodes_handlers++。初始化Zend虚拟机的handler

* ++初始化CG、EG++。初始化CG(function_table)、CG(class_table)、CG(auto_globals)、EG(zend_constants)。

```
GLOBAL_FUNCTION_TABLE = (HashTable *) malloc(sizeof(HashTable));
GLOBAL_CLASS_TABLE = (HashTable *) malloc(sizeof(HashTable));
GLOBAL_AUTO_GLOBALS_TABLE = (HashTable *) malloc(sizeof(HashTable));
GLOBAL_CONSTANTS_TABLE = (HashTable *) malloc(sizeof(HashTable));
```

* ++ini_scanner_globals_ctor++。初始化ini_scanner_globals。

* ++php_scanner_globals_ctor++。初始化language_scanner_globals。

* ++zend_set_default_compile_time_values++。设置了编译相关的配置。

* ++EG(error_reporting)++。EG宏就是executor_globals，Zend执行器相关的全局变量，在这里对我们熟知的error_reporting进行配置。

* ++zend_interned_strings_init++。初始化内部字符串。

* ++zend_startup_builtin_functions++。初始化内部函数。

* ++zend_register_standard_constants++。注册常量，比如E_ERROR、E_WARNING、E_NOTICE、E_CORE_ERROR等。

* ++zend_register_auto_global++。将GLOBALS加入CG(auto_globals)。

* ++zend_init_rsrc_plist++。初始化持久化符号表。

* ++zend_init_exception_op++。初始化EG(exception_op)。

* ++zend_init_call_trampoline_op++。初始化EG(call_trampoline_op)。

* ++zend_ini_startup++。初始化与php.ini解析相关的变量。


### 3.7、zend_register_list_destructors_ex函数

初始化析构函数

### 3.8、php_binary_init函数

获取PHP执行的二进制路径

### 3.9、php_output_register_constants函数
初始化输出相关的预定义常量

### 3.10、php_rfc1867_register_constants函数
注册文件上传相关的预定义常量

### 3.11、php_init_config函数
初始化配置文件php.ini，并通过zend_parse_ini_file解析

### 3.12、zend_register_standard_ini_entries函数
初始化ini相关的变量

### 3.13、php_startup_auto_globals函数
注册我们熟知的全局变量$_GET、$_POST、$_COOKIE等等

### 3.14、php_startup_sapi_content_types函数
初始化针对不同内容类型的处理函数

## 四、请求初始化阶段





出处：https://www.cnblogs.com/pingyeaa/p/9567318.html