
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
```javascript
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
```javascript
{
  1: {id:1,m2o_field1: 1, m2o_field2: 1, o2m_field1: [1,2], o2m_field2: [1,2] },
  2: {id:2,m2o_field1: 1, m2o_field2: 1, o2m_field1: [1,2], o2m_field2: [1,2] },
}
```
测试基础代码：
```javascript
//需要的数据，用户定义的fields和服务器返回的数据data
const odoo = get_odoo();
await odoo.login({ login: 'admin', password: '123' });
const Partner = odoo.env('res.partner');
const user = odoo.env('res.users');
const category = odoo.env('res.partner.category');
const id = Partner._set_one(data, fields);
//输出
console.log(Partner._records);
console.log(user._records);
console.log(category._records);
```
测试涵盖的情况:
* **字段在 fields, cls._fields, data 中不一致，结果：**  

如果fields中的字段，data中没有，_records中的数据以data为准;
```javascript
//输入
const data = {
    id: 1,
    user_id: [1, 'lucy'],
    category_id: [{ id: 1, name: 'aaa' }, { id: 2, name: 'bbbb' }],
};
const fields = {
    id: 1,
    name: null,
    user_id: null,
    category_id: {
      name: null,
    },
};
//输出
console.log(Partner._records);
{
    1: {"category_id": [1, 2], "id": 1, "user_id": 1}
}
console.log(user._records)
{
    1: { id: 1, name: 'lucy', display_name: 'lucy' },
}
console.log(category._records);
{
    1: { id: 1, name: 'aaa' },
    2: { id: 2, name: 'bbbb' },
}
```
如果data中的字段，fields中没有，_records中的数据以data为准;
```javascript
//输入
const data = {
    id: 1,
    name: 'ssss'
    user_id: [1, 'lucy'],
    category_id: [{ id: 1, name: 'aaa' }, { id: 2, name: 'bbbb' }],
};
const fields = {
    id: 1,
    user_id: null,
    category_id: {
      name: null,
    },
};
//输出
console.log(Partner._records);
{
    1: {"category_id": [1, 2], "id": 1, name:'ssss', "user_id": 1}
}
console.log(user._records)
{
    1: { id: 1, name: 'lucy', display_name: 'lucy' },
}
console.log(category._records);
{
    1: { id: 1, name: 'aaa' },
    2: { id: 2, name: 'bbbb' },
}
```
如果cls._fields中字段缺失，_records中的数据将与data中数据完全一致，不会再递归。
```javascript
//删除res.partner中`category_id`字段
//输入
const data = {
    id: 1,
    name: 'ssss'
    user_id: [1, 'lucy'],
    category_id: [{ id: 1, name: 'aaa' }, { id: 2, name: 'bbbb' }],
};
const fields = {
    id: 1,
    name: null,
    user_id: null,
    category_id: {
      name: null,
    },
};
//输出
console.log(Partner._records);
{
    1: {"category_id": [{ id: 1, name: 'aaa' }, { id: 2, name: 'bbbb' }], "id": 1, name:'ssss', "user_id": 1}//应该只存放id
}
console.log(user._records)
{
    1: { id: 1, name: 'lucy', display_name: 'lucy' },
}
console.log(category._records);
{}
```
* **m2o字段在 fields, data 中 为null 或不 为null，结果：**  

如果fields中的m2o字段为null，data中返回`[id,name]`;如果不为null，data中该字段将返回所有的数据`[{···}]`；_records中只存放id；
```javascript
//输入
const data = {
    id: 1,
    name: 'ssss'
    user_id: [1, 'lucy'],//为null返回[1, 'lucy']，不为null返回[{···}]
    category_id: [{ id: 1, name: 'aaa' }, { id: 2, name: 'bbbb' }],
};
const fields = {
    id: 1,
    name: 'ssss',
    user_id: null,
    category_id: {
      name: null,
    },
};
//输出
console.log(Partner._records);
{
    1: {"category_id": [1, 2], "id": 1, name:'ssss', "user_id": 1}
}
console.log(user._records)
{
    1: { id: 1, name: 'lucy', display_name: 'lucy' },
}
console.log(category._records);
{
    1: { id: 1, name: 'aaa' },
    2: { id: 2, name: 'bbbb' },
}
```
data中的数据为null，_records中必然也为null。
* **o2m字段在 fields, data 中 为null 或不 为null，结果：**  

如果fields中某一对多或者多对多字段为null，_records将与data一致，不再递归；
```javascript
//见上述代码
```
data中对应字段为null且fields中不为null:
```javascript
//输入
const data = {
    id: 1,
    name:'ssss',
    user_id: [1, 'lucy'],
    category_id: [],
};
const fields = {
    id: 1,
    name: null,
    user_id: null,
    category_id: {
      name: null,
    },
};
//输出
console.log(Partner._records);
{
    1: {"category_id": [], "id": 1, "user_id": 1}
}
console.log(user._records)
{
    1: { id: 1, name: 'lucy', display_name: 'lucy' },
}
console.log(category._records);
{}
```
* **对 cls._records 的 完全新增 或 部分更新 或 更新部分字段，结果：**  

更新cls._records时，fields为空，o2m,m2m返回id。
```javascript
//输入
const newdata = {
    id: 1,
    name: 'newssss',
    user_id: [1, 'newlucy'],
    category_id: [{ id: 1, name: 'newaaa' }, { id: 2, name: 'newbbbb' }],
};
const fields={}
//输出
console.log(Partner._records);
{
    id: 1,
    name: 'newssss',
    user_id: 1,
    category_id: [{ id: 1, name: 'newaaa' }, { id: 2, name: 'newbbbb' }],
};
console.log(user._records)
{
    1: { id: 1, name: 'newlucy', display_name: 'newlucy' },
};
console.log(category._records);
{
    1: { id: 1, name: 'newaaa' },
    2: { id: 2, name: 'newbbbb' },
}
```



