# 文档、类型和索引

## 一、概述
我们从数据的组织开始。为了理解Elasticsearch中的数据是如何组织的，从一下两个角度来观察。

> 逻辑设计--搜索应用所要注意的。用于索引和搜索的基本单位是**文档**，可以将其认为是关系数据库里的一行。文档以**类型**来分组，类型包含若干文档，类似表格包含若干行。最终，一个或多个类型存在于同一索引中，索引是更大的容器，类似SQL世界中的数据库。

> 物理设计--在后台Elasticsearch是如何处理数据的。Elasticsearch将每个索引划分为分片，每份分片可以在集群中的不同服务器间迁移。通常应用程序无需关心这些，因为无论Elasticsearch是单台还是多台服务器，应用和Elasticsearch的交互基本保持不变。但是，开始管理集群的时候，就要留心了。原因是，物理设计的配置方式决定了集群的性能、可扩展性和可用性。

![](https://github.com/yaokun123/images/blob/master/github/elasticsearch/elaticsearch-sheji.png)

## 二、理解逻辑设计：文档、类型和索引
当索引Elasticsearch里的一篇文档时，你将其放入一个索引中的一个类型。可以通过下图理解这个想法，其中聚会索引get-together包含两种类型：活动(event)和分组(group)。这些类型包含若干文档，如标记为1的文档，标签1是该文档的ID。

> 提示：这个ID不必非要是一个整数。实际上它是个字符串，并没有限制。可以放置任何对应用有意义的字符。

这个索引-类型-ID的组合唯一确定了Elasticsearch中的某篇文档。当进行搜索的时候，可以查找特定的索引、特定的索引中的文档，也可以跨多个类型甚至是多个索引进行搜索。

![](https://github.com/yaokun123/images/blob/master/github/elasticsearch/elasticsearch-document-type-index.png)

### 2.1文档
一篇文档通常是数据的JSON表示。在Elasticsearch中文档有几个重要的属性：
```
1、它是自我包含的。一篇文档同时包含字段(如name)和它们的取值(如Elasticsearch Denver)

2、它可以是层次型的。想象一下，文档中还包含新的文档。一个字段的取值可以使简单的，例如,location字段的取值可以是字符串。
字段还可以包含其他字段和取值，例如，“位置”字段可以同时包含城市和街道地址。

3、它拥有灵活的结构。文档不依赖于预先定义的模式。例如，并非所有的活动需要“描述”这个字段，所以可以彻底忽略该字段。
但是，活动可能需要新的字段，如“位置”的维度和经度。
```

你可以假想有一张表格，拥有3列，即姓名（name）、组织者（organizer）和位置（location）。文档可以是包含若干取值的一行。但是这样的比较不够精准，它们还是有所差别。一个区别是，和行有所不同，文档可以是层次型的。例如，位置可以包含姓名和地理位置：
```
{
    "name"："Elasticsearch Denver"，
    "organizer"："Lee"，
    "location"：{
　　     "name"："Denver，Colorado，USA"，
　　     "geolocation"："39.7392，-104.9847"
　   }
}
```

篇单独的文档也可以包含一组数值，例如：
```
{
　"name"："Elasticsearch Denver"，
　"organizer"："Lee"，
　"members"：［"Lee"，"Mike"］
}
```

> Elasticsearch中的文档是无模式的，也就是说并非所有的文档都需要拥有相同的字段，它们不是受限于同一个模式。例如，在所有信息完备之前就要使用组织者数据时，你可以彻底忽略位置数据。
