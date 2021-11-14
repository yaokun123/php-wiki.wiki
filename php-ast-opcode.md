php使用的re2c在：Zend/zend_language_scanner.l

搜索re2c，查看设置的正则，发现每个关键字都返回一个token

token 在 Zend/zend_language_parser.c中定义

php使用的bison在：Zend/zend_language_parser.y

## 二、AST相关数据结构
1、_zend_ast

2、_zend_ast_list

3、_zend_ast_zval

4、_zend_ast_decl

具体定义在Zend/zend_ast.h文件中

> _zend_ast
```
struct _zend_ast {
	zend_ast_kind kind; /* Type of the node (ZEND_AST_* enum constant) */
	zend_ast_attr attr; /* Additional attribute, use depending on node type */
	uint32_t lineno;    /* Line number */
	zend_ast *child[1]; /* Array of children (using struct hack) */
};
//child的个数由kind确定—_zend_ast_kind
//对于_zend_ast_kind中定义的list nodes需要强转为_zend_ast_list
```

> _zend_ast_list
```
typedef struct _zend_ast_list {
	zend_ast_kind kind;
	zend_ast_attr attr;
	uint32_t lineno;
	uint32_t children;//比_zend_ast多了个children，记录child的数量
	zend_ast *child[1];
} zend_ast_list;
```

> _zend_ast_zval
```
typedef struct _zend_ast_zval {
	zend_ast_kind kind;
	zend_ast_attr attr;
	zval val;//
} zend_ast_zval;
```

> _zend_ast_decl

```
//函数和类的定义
/* Separate structure for function and class declaration, as they need extra information. */
typedef struct _zend_ast_decl {
	zend_ast_kind kind;
	zend_ast_attr attr; /* Unused - for structure compatibility */
	uint32_t start_lineno;
	uint32_t end_lineno;
	uint32_t flags;
	unsigned char *lex_pos;
	zend_string *doc_comment;
	zend_string *name;
	zend_ast *child[4];
} zend_ast_decl;
```