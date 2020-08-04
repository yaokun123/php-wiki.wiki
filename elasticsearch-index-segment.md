* 1、手动段合并
```
POST company_es/_forcemerge?max_num_segments=1&flush=true
```

* 2、查看某个索引的段状态
```
GET company_new_index/_segments

GET _cat/segments/company_es?v
```