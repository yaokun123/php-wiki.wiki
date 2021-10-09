## 变量之zval

记得网上流传甚广的段子“PHP是世界上最好的语言”，暂且不去讨论是否言过其实，但至少PHP确实有独特优势的，比如它的弱类型，即只需要$符号即可声明变量，使得PHP入手门槛极低，成为大家所青睐的Web服务端语言。那么它的变量是如何实现的呢？我们今天就来学习一下PHP的基本变量。

## 一、引言

PHP的变量存储在zval结构体中，在执行阶段中编译为op_array时就能看到zval的身影。结构体定义在Zend/zend_types.h中，定义内容如下所示：

```
struct _zval_struct {
	zend_value        value;			/* value */
	union {
		struct {
			ZEND_ENDIAN_LOHI_4(
				zend_uchar    type,			/* active type */
				zend_uchar    type_flags,
				zend_uchar    const_flags,
				zend_uchar    reserved)	    /* 保留字段 */
		} v;
		uint32_t type_info;
	} u1;
	union {
		uint32_t     var_flags;
		uint32_t     next;                 /* hash collision chain */
		uint32_t     cache_slot;           /* literal cache slot */
		uint32_t     lineno;               /* line number (for ast nodes) */
		uint32_t     num_args;             /* arguments number for EX(This) */
		uint32_t     fe_pos;               /* foreach position */
		uint32_t     fe_iter_idx;          /* foreach iterator index */
	} u2;
};
```

## 二、结构体剖析

### 2.1、zend_value

结构体的第一个变量是zend_value，顾名思义，它其实也是一个结构体，用于存放变量的值，比如整型、浮点型、引用计数、字符串、数组、对象、资源等。zend_value定义了众多类型的指针，但这些类型并不都是变量的类型，有些是给内核自己使用的，比如指针ast、zv、ptr。

```
typedef union _zend_value {
	zend_long         lval;		    /* 整型 */
	double            dval;	            /* 浮点型 */
	zend_refcounted  *counted;          /* 引用计数 */
	zend_string      *str;              /* 字符串 */
	zend_array       *arr;              /* 数组 */
	zend_object      *obj;              /* 对象 */
	zend_resource    *res;              /* 资源 */
	zend_reference   *ref;              /* 引用 */
	zend_ast_ref     *ast;              /* 抽象语法树 */
	zval             *zv;               /* zval类型 */
	void             *ptr;              /* 指针类型 */
	zend_class_entry *ce;               /* class类型 */
	zend_function    *func;             /* function类型 */
	struct {
		uint32_t w1;
		uint32_t w2;
	} ww;
} zend_value;
```

我们抽取几个常用的类型讲述一下

#### 2.1.1、字符串
字符串str对应的结构体是zend_string，它有四个成员，定义如下。
```
struct _zend_string {
	zend_refcounted_h gc;
	zend_ulong        h;                /* hash value */
	size_t            len;
	char              val[1];
};
````

* gc：变量的引用计数信息，用于内存管理。
* h：字符串通过Time33算法计算的到的Hash值，避免了在数组操作中hash值的重复计算，据说提高了PHP7百分之5的性能。
* len：字符串的长度。通过这个值保证二进制安全。
* val：字符串的内容，val[1]并不表示只能存储1个字节，在字符串分配时实际上是操作了malloc(sizeof(zend_string)+字符串的长度)，也就是会多分配一些内存，而多出来的内存起始位置就是val，这样就可以将字符串直接存储到val，并通过val进行读取，这种采用了柔性数组的方式，读写效率更高。

> 字符串的二进制安全 

学习过C语言的应该知道，字符串中除了最后一个字符外不允许含有\0，否则会被认为是字符串的结束字符，这就导致了C语言的字符串有很多的限制，比如不存储图片、文件等二进制数据。但是PHP就没有这样的限制，它的字符串可以存储二进制数据，并不会出现任何报错，而PHP的这种能力就叫做字符串的二进制安全。

C语言代码如下：
```
main() {
    char a[] = "aaa\0b";    /* 含有\0的字符串 */
    printf("%d\n", strlen(a));  /* 长度为3，\0后的b被忽略 */
}
```

PHP代码：
```
<?php
    $a = "aaa\0b";
    echo strlen($a);    //输出5
?>
```

但是PHP不是C语言写的吗？为什么PHP不会报错？我们再来回顾一下zend_string结构体，还记得成员变量len吗？它是实现二进制安全的关键，我们不需要像C一样通过\0来判定字符串是否被读取完成，而是通过长度len来判断，这样就保证了字符串的二进制安全。

#### 2.1.2、数组
成员变量arr对应的结构体是zend_array，它就是你可能有所耳闻的HashTable，zend_array结构体定义如下。
```
struct _zend_array {
	zend_refcounted_h gc;
	union {
		struct {
			ZEND_ENDIAN_LOHI_4(
				zend_uchar    flags,
				zend_uchar    nApplyCount,
				zend_uchar    nIteratorsCount,
				zend_uchar    reserve)
		} v;
		uint32_t flags;
	} u;
	uint32_t          nTableMask;
	Bucket           *arData;
	uint32_t          nNumUsed;
	uint32_t          nNumOfElements;
	uint32_t          nTableSize;
	uint32_t          nInternalPointer;
	zend_long         nNextFreeElement;
	dtor_func_t       pDestructor;
};
```

* gc：变量的引用计数信息，用于内存管理。
* nTableMask：计算bucket索引时的掩码。//它的值是nTableSize的负数，nTableMask=-nTableSize。
* arData：bucket数组。//数组的每一个元素都保存在这里，默认指向第一个元素。
* nNumUsed：已用bucket数。//当前使用的Bucket数，但不都是有效的，因为有的Bucket虽然被unset了但是没有马上被删除，而是做了IS_UNDEF标记。
* nNumOfElements：已有元素数，nNumOfElements <= nNumUsed，因为删除的并不是直接从arData中移除。//有效的Bucket数，这个就与上面不同了，这里记录的是真实有效的Bucket数量。
* nTableSize：数组的大小，为2^n。//数组的总容量。
* nIternalPointer：数值索引。//当前遍历的指针。
* nNextFreeElement：下一个索引的值，比如每次给数组新增数据时，该值就会加一，$a[] = 1。
* pDestructor：析构函数，在删除或覆盖某个元素时，调用该函数，可以对旧元素进行清理。
* u：这里的u主要还是起到辅助作用，比如flags用来设置散列表的一些属性是否持久化、是否已经初始化等。

#### 2.1.3、对象/资源
对象比较常见，资源指的是tcp连接、文件句柄等等类型，这种类型比较灵活，可以随意定义struct，通过ptr指向

```
struct _zend_object {
	zend_refcounted_h gc;
	uint32_t          handle;
	zend_class_entry *ce;
	const zend_object_handlers *handlers;
	HashTable        *properties;
	zval              properties_table[1];
};
```

* gc：引用计数。
* handle：一次请求期间对象的编号，每一个对象都有一个唯一的编号，与创建的先后顺序有关，主要是在垃圾回收的时候使用。
* ce：该对象所属的类。
* handlers：对象操作的处理函数，比如成员属性的读写、成员方法的获取、对象的销毁克隆等。
* properties：普通成员属性的哈希表，初始化对象时该值为NULL。
* properties_table：用来存储普通成员的属性值，对象对非静态成员属性的操作就是通过这个数组。

#### 2.1.4、引用
引用是PHP中比较特殊的一种类型，它实际是指向另外一个PHP变量，对它的修改会直接改动实际指向的zval，可以简单的理解为C中的指针，在PHP中通过&操作符产生一个引用变量，也就是说不管以前的类型是什么，&首先会创建一个zend_reference结构，其内嵌了一个zval，这个zval的value指向原来zval的value(如果是布尔、整形、浮点则直接复制原来的值)，然后将原zval的类型修改为IS_REFERENCE，原zval的value指向新创建的zend_reference结构。
```
struct _zend_reference {
	zend_refcounted_h gc;
	zval              val;
};
```

结构非常简单，除了公共部分zend_refcounted_h外只有一个val，举个示例看下具体的结构关系：
```
$a = "time:" . time();      //$a    -> zend_string_1(refcount=1)
$b = &$a;                   //$a,$b -> zend_reference_1(refcount=2) -> zend_string_1(refcount=1)
```

最终的结果如图：

![](https://github.com/yaokun123/images/blob/master/github/php/php-zval-ref.png)

注意：引用只能通过&产生，无法通过赋值传递，比如：
```
$a = "time:" . time();      //$a    -> zend_string_1(refcount=1)
$b = &$a;                   //$a,$b -> zend_reference_1(refcount=2) -> zend_string_1(refcount=1)
$c = $b;                    //$a,$b -> zend_reference_1(refcount=2) -> zend_string_1(refcount=2)
                            //$c    ->                                 --- 
```

$b = &$a这时候$a、$b的类型是引用，但是$c = $b并不会直接将$b赋值给$c，而是把$b实际指向的zval赋值给$c，如果想要$c也是一个引用则需要这么操作：
```
$a = "time:" . time();      //$a       -> zend_string_1(refcount=1)
$b = &$a;                   //$a,$b    -> zend_reference_1(refcount=2) -> zend_string_1(refcount=1)
$c = &$b;/*或$c = &$a*/     //$a,$b,$c -> zend_reference_1(refcount=3) -> zend_string_1(refcount=1) 
```

这个也表示PHP中的 **引用只可能有一层 ，不会出现一个引用指向另外一个引用的情况** ，也就是没有C语言中指针的指针的概念。

### 2.2、u1

u1是一个联合体，它联合了结构体v和整型type_info。下面我们先来看一下结构体v的构成。

```
union {
	struct {
		ZEND_ENDIAN_LOHI_4(
			zend_uchar    type,			/* active type */
			zend_uchar    type_flags,
			zend_uchar    const_flags,
			zend_uchar    reserved)	    /* call info for EX(This) */
	} v;
	uint32_t type_info;
} u1;
```

#### 2.2.1、type

type是指变量的类型，刚在2.1中讲到了zend_value是用来存储变量的值，所以也应该有地方存储变量的类型，而这就是type的职责。以下是PHP定义的所有变量类型，有我们熟知的布尔、NULL、浮点、数组、字符串等类型。也有陌生的undef、indirect、ptr类型。

```
/* regular data types */
#define IS_UNDEF					0    /* 标记未使用类型 */
#define IS_NULL						1    /* NULL */
#define IS_FALSE					2    /* 布尔类型false */
#define IS_TRUE						3    /* 布尔类型true */
#define IS_LONG						4    /* 长整型 */
#define IS_DOUBLE					5    /* 浮点型 */
#define IS_STRING					6    /* 字符串 */
#define IS_ARRAY					7    /* 数组 */
#define IS_OBJECT					8    /* 对象 */
#define IS_RESOURCE					9    /* 资源 */
#define IS_REFERENCE				        10   /* 引用 */

/* 常量相关类型 */
#define IS_CONSTANT					11   /* 常量 */
#define IS_CONSTANT_AST				        12   /* 常量抽象语法树 */

/* 伪类型 */
#define _IS_BOOL					13   
#define IS_CALLABLE					14

/* 内部类型  */
#define IS_INDIRECT             	                15   /* 间接类型 */
#define IS_PTR						17   /* 指针类型 */
```

* IS_UNDEF：标记未定义，表示数据可以被覆盖或删除。
* IS_TRUE/IS_FALSE：本来在PHP5中统一用IS_BOOL来代替，这里分成两个可以避免一次类型的检查。
* IS_REFERRENCE：引用类型，用于处理PHP脚本中的符号&。
* IS_PTR：用来解析value.ptr，通常用在函数类型上，比如声明一个函数或方法。
* IS_INDIRECT：用于解决在全局符号表访问CV变量的问题。

#### 2.2.2、type_flags

可以把它理解为子类型，上面提到了变量的类型，这个是针对不同类型的子类型或标记，type_flags一共有以下6种。

```
/* zval.u1.v.type_flags */
#define IS_TYPE_CONSTANT			(1<<0)  /* 常量 */
#define IS_TYPE_IMMUTABLE			(1<<1)  /* 不可变的类型 */
#define IS_TYPE_REFCOUNTED			(1<<2)  /* 需要引用计数的类型 */
#define IS_TYPE_COLLECTABLE			(1<<3)  /* 可能包含循环引用的类型 */
#define IS_TYPE_COPYABLE			(1<<4)  /* 可被复制的类型 */
#define IS_TYPE_SYMBOLTABLE			(1<<5)  /* 符号表类型 */
```

#### 2.2.3、const_flags

常量类型的标记，对应的属性为：

```
/* zval.u1.v.const_flags */
#define IS_CONSTANT_UNQUALIFIED		0x010
#define IS_LEXICAL_VAR				0x020
#define IS_LEXICAL_REF				0x040
#define IS_CONSTANT_CLASS           0x080  /* __CLASS__ in trait */
#define IS_CONSTANT_IN_NAMESPACE	0x100  /* used only in opline->extended_value */
```

#### 2.2.4、type_info
type_info与结构体v共用内存，修改type_info等同于修改结构体v的值，所以type_info是v中四个char的组合。

### 2.3、u2

本来使用u1和zend_value就可以表示变量的，没有必要定义u2，但是我们来看一下，如果没有u2，在内存对齐的情况下zval内存大小为16个字节，当联合了u2后依然是占用16个字节。既然有或没有占用内存大小相同，不如用它来记录一些附属信息。下面我们来看下u2都存储了哪些内容。

#### 2.3.1、next
用来解决哈希冲突问题，记录冲突的下一个元素位置。

#### 2.3.2、cache_slot
运行时缓存，在执行函数时回去缓存中查找，若缓存中没有则到全局function表中查找。

#### 2.3.3、lineno
文件执行的行号，应用在AST节点上。Zend引擎在词法和语法解析时会把当前执行的文件行号记录下来，记录在zend_ast中的lineno中。

#### 2.3.4、num_args
函数调用时传入函数的参数个数。

#### 2.3.5、fe_pos
用于遍历数组时记录当前遍历的位置，比如每次执行foreach时fe_pos都会加一，当再次调用foreach进行遍历时，fe_post会进行重置。

#### 2.3.6、fe_iter_idx
这个与fe_pos类似，只不过它是针对对象的。对象的属性也是HashTable，传入的参数是对象时，会获取对象的属性，所以遍历对象就是在变量对象的属性。