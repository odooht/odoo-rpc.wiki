
cls._get_fields2(feilds)  
入口:    
* 参数 fields
* cls._fields
* cls._env 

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
