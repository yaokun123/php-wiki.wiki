## 一、变量

在 Go 中，有多种语法用于声明变量
```
// 1、声明单个变量
var name type           // 如果变量未被赋值，Go 会自动地将其初始化，赋值该变量类型的零值

// 2、声明变量并初始化
var name type = initialvalue 

// 3、类型推断
var name = initialvalue
如果变量有初始值，那么 Go 能够自动推断具有初始值的变量的类型。因此，如果变量有初始值，就可以在变量声明中省略 type。

// 4、声明多个变量
var name1, name2 type = initialvalue1, initialvalue2

var (  
    name1 = initialvalue1,
    name2 = initialvalue2
)

// 5、简短声明
name := initialvalue
// 注意：简短声明要求 := 操作符左边的所有变量都有初始值
// 注意：简短声明的语法要求 := 操作符的左边至少有一个变量是尚未声明的
```

## 二、类型
在 Printf 方法中，使用 %T 格式说明符（Format Specifier），可以打印出变量的类型。

Go 的 [unsafe]包提供了一个 [Sizeof]函数，该函数接收变量并返回它的字节大小。unsafe 包应该小心使用，因为使用 unsafe 包可能会带来可移植性问题。

Go 有着非常严格的强类型特征。Go 没有自动类型提升或类型转换。
```
// 1、bool
    - true|false

// 2、数字类型
    - int8, int16, int32, int64, int
    - uint8, uint16, uint32, uint64, uint
    - float32, float64
    - complex64, complex128
    - byte // 是 uint8 的别名
    - rune // 是 int32 的别名

// 3、string

// 4、类型转换
T(v)         // int(i)、rune[]()、string()....
```

## 三、常量
```

```