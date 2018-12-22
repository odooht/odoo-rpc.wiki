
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
* 字段在 fields, cls._fields, data 中不一致 
* m2o字段在 fields, data 中 为null 或不 为null
* o2m字段在 fields, data 中 为null 或不 为null
* 对 cls._records 的 完全新增 或 部分更新 或 更新部分字段
  



