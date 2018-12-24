
cls._set_one(data, feilds)  
入口:    
* 参数 data
* 参数 fields
* cls._fields
* cls._env  

出口: 
* 返回一个 id 
* cls._records 中 有新数据

fields 示例:  参考 cls._get_fields2  
cls._fields 示例: 参考 cls._get_fields2   
cls._env 示例: 参考 cls._get_fields2  
data 示例:  
```
{
    id:  1,
    name: 'Smith',
    m2o_field1: [1, 'm2o_name'],
    m2o_field2: {id: 1, name: 'm2o_name', other_field: 'value'},
    o2m_field1: [1, 2],
    o2m_field2: [
        {id: 1, name: 'o2m_name', other_field: 'value'}, 
        {id: 2, name: 'o2m_name', other_field: 'value'} 
    ]
}
```

cls._records 示例:  
```
{
  1: {id:1,m2o_field1: 1, m2o_field2: 1, o2m_field1: [1,2], o2m_field2: [1,2] },
  2: {id:2,m2o_field1: 1, m2o_field2: 1, o2m_field1: [1,2], o2m_field2: [1,2] },
}
```

测试涵盖的情况:
* **字段在 fields, cls._fields, data 中不一致，结果：**
   * 如果fields中的字段，data中没有，_records中的数据以data为准;
   * 如果data中的字段，fields中没有，_records中的数据以data为准;
   * 如果cls._fields中字段缺失，_records中的数据将与data中数据完全一致，不会再递归。
* **m2o字段在 fields, data 中 为null 或不 为null，结果：**
   * 如果fields中的m2o字段为null，data中返回`[id,name]`;如果不为null，data中该字段将返回所有的数据`[{···}]`；_records中只存放id；
   * data中的数据为null，_records中必然也为null。
* **o2m字段在 fields, data 中 为null 或不 为null，结果：**
   * 如果fields中某一对多或者多对多字段为null，_records将与data一致，不再递归；
   * **[data中对应字段为null且fields中不为null，由于会调用_set_multi，而data是无法遍历的，函数执行会报错。]()**
* **对 cls._records 的 完全新增 或 部分更新 或 更新部分字段，结果：**  
   * **[更新cls._records时，fields必然为空，o2m,m2m原有的存id，变为存所有数据,而且不会再递归，relation模型数据也不会更新。]()**
  



