
cls._set_one( id, feilds)  
入口:    
* 参数 id
* 参数 fields
* cls._fields
* cls._env  

出口: 
* 返回一个 字典 

fields 示例:  参考 cls._get_fields2  
cls._fields 示例: 参考 cls._get_fields2   
cls._env 示例: 参考 cls._get_fields2  
cls._records 示例:  参考 cls._set_one
**测试基础：**
```javascript
const models = {
    'res.users': ['login', 'name', 'partner_id', 'company_id', 'category_id','email'],
    'res.partner': [
        'name',
        'email',
        'title',
        'user_id',
        'company_id',
        'category_id',
    ],
    'res.partner.title': ['name', 'shortcut'],
    'res.company': ['name', 'email'],
    'res.country': ['name'],
    'res.partner.category':['name','cate']
};
```
```javascript
const odoo = get_odoo();
await odoo.login({ login: 'admin', password: '123' });
const Partner = odoo.env('res.partner');
const user = odoo.env('res.users');
const category = odoo.env('res.partner.category');
Partner._records = {
    1: { id: 1, name:'ssss',user_id: 2 ,category_id:[1,2]}
};
user._records = {
    2: { id: 2, name: 'lucy', email: '@@@@' }
};
category._records = {
    1: { id: 1, name: 'aaa' },
    2: { id: 2, name: 'bbbb' },
};
```
测试涵盖的情况:
* **字段在 fields, cls._fields, cls._records 中不一致 ：**  

cls._records中没有fields想要的字段，该属性值为`undefined`；
```javascript
Partner._records = {
    1: { id: 1, user_id: 2 ,category_id:[1,2]}
};
//输入
const fields = { 
    name: null, 
    user_id: {
        id: null,
    }, 
    category_id: {
        name: null
    }
}
//输出
{
    "category_id": [{"id": 1, "name": "aaa"}, {"id": 2, "name": "bbbb"}], 
    "id": 1, 
    "name": undefined, 
    "user_id": {"id": 2}
}
```
cls._fields中没有该字段，最终返回的对象不会存在该键；
```javascript
//删除res.partner中的name字段
//输入
const fields = { 
    name: null, 
    user_id: {
        id: null,
    }, 
    category_id: {
        name: null
    }
}
//输出
{
    "category_id": [{"id": 1, "name": "aaa"}, {"id": 2, "name": "bbbb"}], 
    "id": 1, 
    "user_id": {
        "id": 2, 
        "name": "lucy"
    }
}
```
* **m2o字段 为null 或不 为null：**  

fields中m2o字段为null，返回该字段的`{id,name}`；
```javascript
//输入
const fields = {
    name: null,
    user_id: null,
    category_id: {
      name: null,
    },
};
//输出
{
    "category_id": [{"id": 1, "name": "aaa"}, {"id": 2, "name": "bbbb"}], 
    "id": 1, 
    "name": "ssss", 
    "user_id": {"id": 2, "name": "lucy"}
}
```
不为null，返回对应字段。
```javascript
//输入
const fields = {
    name: null,
    user_id: {id:null},
    category_id: {
      name: null,
    },
};
//输出
{
    "category_id": [{"id": 1, "name": "aaa"}, {"id": 2, "name": "bbbb"}], 
    "id": 1, 
    "name": "ssss", 
    "user_id": {"id": 2}
}
```
* **o2m字段  为null 或不 为null：**  

o2m字段为null，返回id组成的数组`[···]`；
```javascript
//输入
const fields = {
    name: null,
    user_id: null,
    category_id: null,
};
//输出
{
    "category_id": [1, 2], 
    "id": 1, 
    "name": "ssss", 
    "user_id": {"id": 2, "name": "lucy"}
}
```
不为null，返回对应字段。
```javascript
//输入
const fields = {
    name: null,
    user_id: null,
    category_id: {id:null,name:null},
};
//输出
{
    "category_id": [{"id": 1, "name": "aaa"}, {"id": 2, "name": "bbbb"}], 
    "id": 1, 
    "name": "ssss", 
    "user_id": {"id": 2, "name": "lucy"}
}
```
* **id 为空：**  

自动添加id字段。
```javascript
//输入
const fields = {
    name: null,
    user_id: null,
    category_id: {name:null},
};
//输出
{
    "category_id": [{"id": 1, "name": "aaa"}, {"id": 2, "name": "bbbb"}], 
    "id": 1, 
    "name": "ssss", 
    "user_id": {"id": 2, "name": "lucy"}
}
```
* **cls._records 中 , 数据为空：**  

[函数报错]()
```javascript
Partner._records={}
//输入
const fields = {
    name: null,
};
//输出
TypeError: Cannot read property 'name' of undefined；
if (['many2one', 'one2many', 'many2many'].indexOf(type) < 0) {
    > 284 |           item[fld] = cls._records[id][fld];
          |                       ^
      285 |         } else if (type === 'many2one') {
      286 |           const ref_cls = cls.env(relation);
      287 |           const ref_id = cls._records[id][fld];
```



