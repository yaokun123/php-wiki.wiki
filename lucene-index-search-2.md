# Lucene学习总结之四：Lucene索引过程分析(2)

**3、将文档加入IndexWriter**

代码

```
writer.addDocument(doc); 
-->IndexWriter.addDocument(Document doc, Analyzer analyzer) 
     -->doFlush = docWriter.addDocument(doc, analyzer); 
          --> DocumentsWriter.updateDocument(Document, Analyzer, Term) 
注：--> 代表一级函数调用
```

IndexWriter继而调用DocumentsWriter.addDocument，其又调用DocumentsWriter.updateDocument。

**4、将文档加入DocumentsWriter**

代码：

```
DocumentsWriter.updateDocument(Document doc, Analyzer analyzer, Term delTerm) 
-->(1) DocumentsWriterThreadState state = getThreadState(doc, delTerm); 
-->(2) DocWriter perDoc = state.consumer.processDocument(); 
-->(3) finishDocument(state, perDoc);
```

DocumentsWriter对象主要包含以下几部分：

* 用于写索引文件

```

```