通过模型创建函数动态创建 odoo Model Class  

模型创建函数  
参数:  
model:  odoo 模型名  
fields: 数组类型, 该模型有哪些字段.  
    明确指定模型的字段, 在和odoo同步数据时, 只同步这些字段的数据  
rpc:  RPC class 的一个实例, 提供访问odoo的接口    
env:  字典类型, 所有的已经创建的 odoo Model Class  

返回值:   
一个 class   

odoo Model Class 的定义:  
类属性:  
_name: string, odoo 模型名, 访问odoo时需要模型名称  
_rpc: RPC class 的一个实例, 提供访问odoo的接口  
_env:  {'model': OdooModelClass }, 所有的已经创建的 odoo Model Class  
_records: {'id':{[field]:value}}, 该模型的所有数据记录, 与odoo同步  
_fields_raw: ['field'],  模型创建时, 提供的参数 fields  
_fields: {'field': {type:value, relation: value}}  

类函数:  
async init()  
    对类属性 _fields 赋值  

env(model)  
    根据模型名, 获取一个odoo Model Class  
    所有的模型类, 全局定义, 仅创建一次, 且必须经过初始化以后才可以使用  

view(id)  
    根据id创建一个实例. 应首先确保_records中有该id对应的数据  
    id是否允许是list, 待议.  

以下都是 odoo 接口, 全是 异步方法  
async call(method, args, kwargs)  
    调用 _rpc.call 接口, 访问odoo  

fields_get  

search  
browse  
search_read  
search_count  
read  
create  
write  
unlink  

  

以下几个是内部函数  
async _get_fields2(fields)  
    内部函数, 需要严格测试  
    服务于函数 search(fields) 和 browse(fields)  
    对参数fields进行格式转换  

_set_multi(data, fields)  
_set_one(data, fields)  
    内部函数, 需要严格测试  
    服务于 类函数 search(fields) 和 browse(fields)  
    对访问odoo读取到的数据, 进行格式转换, 写入 _records   

_get_one(id, fields)  
_get_multi(ids, fields)  
    内部函数, 需要严格测试  
    服务于 实例函数 look(fields)  
    根据fields, 递归读取_records中的数据  

  
 