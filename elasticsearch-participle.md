# es分词

## 一、es官方默认的分词插件
elasticsearch官方默认的分词插件，对中文分词效果不理想。

如果直接使用Elasticsearch的官方默认的分词插件在处理中文内容的搜索时，肯定会遇到很尴尬的问题——中文词语被分成了一个一个的汉字，当用Kibana作图的时候，按照term来分组，结果一个汉字被分成了一组。

这是因为使用了Elasticsearch中默认的标准分词器，这个分词器在处理中文的时候会把中文单词切分成一个一个的汉字，因此引入es之中文的分词器插件es-ik就能解决这个问题。

## 二、如何集成IK分词工具
```
1、进入github的网站搜索elasticsearch-analysis-ik或直接进入：https://github.com/medcl/elasticsearch-analysis-ik

2、查看README.md即可安装使用


```