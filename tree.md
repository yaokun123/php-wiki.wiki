# 树

## 一、树的定义
树(Tree)是n(n>=0)个节点的有限集。当n=0时成为空树，在任意一棵非空树中：

> 有且仅有一个特定的称为根(Root)的节点

> 当n>1时，其余节点可分为m(m>0)个互不相交的有限集T1 T2 T3 ... Tm，其中每个集合本身又是一棵树，并且称为根的子树(SubTree)。

## 二、节点分类
节点拥有的子树数称为节点的度(Degree)，树的度取树内各节点的度的最大值。

> 度为0的节点称为叶节点或终端节点

> 度不为0的节点称为分支节点或非终端节点，除根节点外，分支节点也称为内部节点。

![](https://github.com/yaokun123/images/blob/master/github/data-structure-algorithms/tree-node.png)

### 节点之间的关系
节点的子树的根称为节点的孩子(Child)，相应的，该节点称为孩子的双亲(Parent)，同一双亲的孩子之间互称为兄弟(Sibling)。

节点的祖先是从根到该节点所经分支上的所有节点。

### 节点的层次
节点的层次(level)从根开始起，根为第一层，根的孩子为第二层。

其双亲在同一层的节点互为堂兄弟。

树中节点的最大层次称为树的深度(depth)或高度。

### 其他概念
如果将树中节点的各子树看成从左至右是有次序的，不能互换的，则称该树为有序树，否则称为无序树。

## 三、树的存储结构
说到存储结构，就会想到我们前面章节讲过的顺序存储和链式存储两种基本结构。

对于线性表来说，很直观就可以理解，但对于树这种一对多的结构，我们应该怎么办呢？

要存储树，简单的顺序存储结构和链式存储结构是不能的。不过如果充分利用他们各自的特点，完全可以间接地来实现。

这里要介绍三种不同的表示法：双亲表示法、孩子表示法、孩子兄弟表示法。

### 双亲表示法
双亲表示法，言外之意就是以双亲作为索引的关键词的一种存储方式。

我们假设以一组连续空间存储树的节点，同时在每个节点中，附设一个指示其双亲节点在数组中位置的元素。

也就是说，每个节点除了知道自己是谁之外，还知道他的双亲在哪。

```
//树的双亲表示节点结构定义

#define MAX_TREE_SIZE 100

typedef int ElemType;

typedef struct PTNode{
    ElemType data;//节点数据
    int parent;//双亲位置
}PTNode;

typedef struct{
    PTNode nodes[MAX_TREE_SIZE];
    int r;//根的位置
    int n;//节点数目·
}PTree
```

![](https://github.com/yaokun123/images/blob/master/github/data-structure-algorithms/tree-parent.png)

这样的存储结构，我们可以根据某节点的parent指针找到他的双亲节点，所用的时间复杂度是O(1)，索引到parent的值为-1时，表示找到了树节点的根。

可是，如果我们要知道某个节点的孩子是什么？那么需要遍历整个树结构。

这真的麻烦，能不能改进以下呢？我们只需稍微改变以下结构即可：

![](https://github.com/yaokun123/images/blob/master/github/data-structure-algorithms/tree-parent-2.png)

那现在我们又比较关心他们兄弟之间的关系呢？

![](https://github.com/yaokun123/images/blob/master/github/data-structure-algorithms/tree-parent-3.png)

### 孩子表示法

