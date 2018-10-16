# 图

## 一、图的定义
在前边讲解的线性表中，每个元素之间只有一个直接前驱和一个直接后继，在树形结构中，数据元素之间是层次关系，并且每一层上的数据元素可能和下一层中多个元素相关，但只能和上一层中的一个元素相关。

但这仅仅都只是一对一，一对多的简单模型，如果要研究如人与人之间关系就非常复杂了。

### 图的定义
图(Graph)是由顶点的有穷非空集合和顶点之间边的集合组成，通常表示为：G(V,E)，其中，G表示一个图，V是图G中顶点的集合，E是图G中边的集合。

![](https://github.com/yaokun123/images/blob/master/github/data-structure-algorithms/map-1.png)

对于图的定义，我们需要明确几个注意的地方：

> 线性表中我们把数据元素叫做元素，树中叫节点，在图中数据元素我们称之为顶点(Vertex)。

> 线性表可以没有数据元素，称为空表，树中可以没有节点，叫做空树，而图要求顶点有穷且非空。

> 线性表中，相邻的数据元素之间具有线性关系，树结构中，相邻两层的节点具有层次关系，而图结构中，任意两个顶点之间都可能有关系，顶点之间的逻辑关系用边来表示，边集可以是空的。

### 图的各种奇葩定义

* 无向边
> 若顶点Vi到Vj之间的边没有方向，则称这条边为无向边(Edge)，用无序偶(Vi,Vj)来表示。

![](https://github.com/yaokun123/images/blob/master/github/data-structure-algorithms/map-3.png)

>上图G1是一个无向图，G1={V1,E1}，其中V1={A,B,C,D} E1={(A,B),(B,C),(C,D),(D,A),(A,C)}

* 有向边
> 若从顶点Vi到Vj的边有方向，则称这条边为有向边，也称为弧(Arc)，用有序偶<Vi,Vj>来表示，Vi称为弧头，Vj称为弧尾。

![](https://github.com/yaokun123/images/blob/master/github/data-structure-algorithms/map-2.png)

> 上图G2是以一个有向图，G2={V2,E2},其中V2={A,B,C,D}，E2={<B,A>,<B,C>,<C,A>,<A,D>}

* 简单图
在图结构中，若不存在顶点到其自身的边，且同一条边不重复出现，则称这样的图为简单图。

![](https://github.com/yaokun123/images/blob/master/github/data-structure-algorithms/map-4.png)

* 无向完全图
> 在无向完全图，如果任意两个顶点之间都存在边，则称改图为无向完全图。含有n个顶点的无向完全图有n*(n-1)/2条边。

![](https://github.com/yaokun123/images/blob/master/github/data-structure-algorithms/map-5.png)

* 有向完全图
> 在有向图中，如果任意两个顶点之间都存在方向为相反的两条弧，则称该图为有向完全图。含有n个顶点的有向完全图有n*(n-1)条弧。

![](https://github.com/yaokun123/images/blob/master/github/data-structure-algorithms/map-6.png)

* 稀疏图和稠密图
> 这里的稀疏图和稠密图是模糊概念，都是相对而言的，通常认为边或弧度小于n*logn（n是顶点的个数）的图称为稀疏图，反之称为稠密图。

