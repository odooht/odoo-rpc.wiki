
cls._get_fields2(feilds)  
入口:    
* 参数 fields
* cls._fields
* cls._env  

出口: 
* 返回一个List
* cls._env 中 会出现新模型


fields 示例:  
```
fields = {
    name: null,
    m2o_field1: null,
    m2o_field2: {name: null },
    m2o_field3: {name: null, m2o_field31: null, o2m_field31: null },
    m2o_field4: {name: null, m2o_field41: {name, null}, o2m_field41: {name: null}  },
    o2m_field1: null,
    o2m_field2: {name: null },
    o2m_field3: {name: null, m2o_field31: null, o2m_field31: null },
    o2m_field4: {name: null, m2o_field41: {name, null}, o2m_field41: {name: null}  },
}
```

cls._fields 示例  
```
{
    name: {type: 'char'},
    m2o_field: {type: 'many2one', relation: 'ref_model'},
    o2m_field: {type: 'one2many', relation: 'child_model'},
}
```

cls._env 示例:  
```
{
    'model1':  Obejct,
    'model2':  Obejct,
    'model3':  Obejct
}
```

返回值示例:
['name', 'm2o_field1', ['m2o_field2',[ 'name' ] ], 'o2m_field1', ['o2m_field2',['name']] ]

测试用例:
* 测试用例1, 字段在 fields 出现, 在cls._fields 中没有  
* 测试用例2, 字段在 fields 无, 在cls._fields 中有
* 测试用例3, m2o字段 为null
* 测试用例4, m2o字段 不为null
* 测试用例5, o2m字段 为null
* 测试用例6, o2m字段 不为null  
* 测试用例7, cls._env中未定义模型
  



