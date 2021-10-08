## 请求初始化阶段

|  函数   | 说明  |
|  ----  | ----  |
| php_output_activate()  | 重置输出全局变量，初始化输出相关堆栈 |
| zend_activate()  | 初始化Zend引擎 |
| sapi_activate()  | 初始化SG宏，调各sapi钩子函数activate |
| zend_signal_activate()  | 信号处理 |
| zend_set_timeout()  | 设置超时时间 |
| php_hash_environment()  | 初始化PHP请求的全局变量 |
| zend_activate_modules()  | 调用各扩展定义的request_startup钩子函数 |

### 1、php_output_activate

重新为output_globals分配内存，初始化与输出处理程序相关的堆栈，并将OG宏（output_globals）的flags设置为激活状态。
```
//main/output.c
PHPAPI int php_output_activate(void)
{
#ifdef ZTS
	memset((*((void ***) ZEND_TSRMLS_CACHE))[TSRM_UNSHUFFLE_RSRC_ID(output_globals_id)], 0, sizeof(zend_output_globals));
#else
	memset(&output_globals, 0, sizeof(zend_output_globals));
#endif

	zend_stack_init(&OG(handlers), sizeof(php_output_handler *));
	OG(flags) |= PHP_OUTPUT_ACTIVATED;

	return SUCCESS;
}
```

