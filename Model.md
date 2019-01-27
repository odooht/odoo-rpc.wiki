名词定义
* odoopy: 原来的 odoo
* odoojs: odoo的前端架构
* odoo: 泛指 odoopy 及 odoojs. 根据上下文.
* odoo-model: 指 odoopy的model
* ODOO: 指 odoojs中的一个class, 是 odoojs 的入口
* model-class: 指 odoojs 的 一个class, 与 odoo-model 对应
* model-instance: 指 model-class 的 一个实例
* model: 泛指 odoo-model, model-class, model-instance. 根据上下文.
* odoo.addons: odoopy 的 模块
* ODOO.addons: ODOO 的 模块, 与 odoo.addons 一一对应
* RPC: odoojs 的 一个 class, 是访问 odoopy 的 jsonrpc 封装

ODOO 设计思路
* ODOO 是一个 class
* ODOO.addons 与 odoo.addons 一一对应
* 构造函数需要4个参数 host, db, modules, models
* host, db 是访问 odoopy 的参数
* modules 指定, 用到 ODOO.addons 的哪些模块, 以及第三方扩展模块
* models 指定, 用到的 odoo-model, 缺省使用哪些字段
* 在构造时, 根据 modules, models 创建所有的 model-class
* ODOO的方法 env, 获取 model-class

RPC 设计思路
* RPC是一个class
* 构造函数参数 host, db, callbackerror
* host, db 是访问 odoopy 的参数
* callbackerror 是网络请求错误时的回调函数
* 通过 jsonrpc 向odoopy 发送网络请求
* 

model设计思路:
* odoo-model 在 odoojs中都有一个对应的 model-class
* model-class 是一个 class 
* model-instance 是 model-class 的一个实例
* model-instance 对应 odoo-model 的 1条,0或多条记录
* 用 model-class 的静态方法 实现 odoo-model 的 @api.model 装饰的方法
* 用 model-class 的实例方法, 也即 model-instance 的方法 实现 odoo-model 的 @api.multi 装饰的方法
* model-class 的类属性 _records, 是所有的数据, 与odoo-model同步
* model-class 的类属性 _fields, 是model所有的字段, 通过 fields_get 方法获取字段的属性
* 所有的需要访问odoopy的方法都是异步方法, 通过 RPC 与 odoo 服务器连接, 获取数据
* 提供 sudo 方法
* env方法, 获取任意的 model-class
* model-class 的 _fields 提供默认的字段
* search 方法, 根据条件查询数据, 
* browse 方法, 根据id, 刷新数据
* search, browse 方法的参数 fields 允许嵌套, 这样一次可以获取多个模型的数据
* model-instance 可以是一条,多条或0条记录
* model-instance 仅有一条记录时, 可以用attr方法访问各字段的值
* model-instance 的 look 方法, 可以将 model-instance 转为 object
* model-instance 的 setattr 方法, 可以为model-instance 增加自定义字段--(TBD)
* 


model-class的详细技术文档    

通过模型创建函数 modelCreator() 动态创建 model-class  
模型创建函数 modelCreator()   
参数:  
* model:  odoo 模型名  
* fields: 数组类型, 指定该模型有哪些字段. 明确指定模型的字段, 在和odoo同步数据时, 只同步这些字段的数据  
* rpc:  RPC class 的一个实例, 提供访问odoo的接口    
* env:  字典类型, 所有的已经创建的 odoo Model Class  

* 返回值:  一个 odoo Model Class   

model-class 的定义:  
类属性:  

属性名|数据类型|示例|备注
-----|-------|---|---
_name|string|res.partner|odoo 模型名, 访问odoo时需要模型名称  
_rpc|RPC class的一个实例||提供访问odoo的接口  
_env|Dict|{'res.partner': OdooModelClass }|所有的已经创建的 odoo Model Class  
_records|Dict|{'id':{[field]:value}}|该模型的所有数据记录, 与odoo同步  
_fields_raw|List|['field']|模型创建时, 提供的参数 fields  
_fields|Dict|{'field': {type:value, relation: value}}|fields 元数据
_extends|List|[fn,fn]|模型类被创建时,多次继承的扩展函数, 用于sudo方法复制模型类
_sudo_user|{}|{uid:ModelClass}|sudo方法复制的模型类


类函数:  
async sudo(user)  
* 获取xml id 对应的 res id
* 参数: xml_id 字符串
* 返回值: [model_name, res_id]  

async ref(xmlid)  
* 获取sudo用户对应的 ModelClass 副本
* 参数: user id, integer
* 返回值: ModelClass

async init()  
* 对类属性 cls._fields 赋值, 全局仅执行一次  
* 异步方法, 会调用 cls.fields_get() 获取字段的类型.  
* 对于many2one, one2many, many2many字段, 获得 relation, 对应模型  

env(model)  
* 根据模型名, 从 cls._env中 获取一个odoo Model Class  
* 如果该模型 尚未在 cls._env中注册, 则动态创建一个, 且 cls._fields 中只有 id, name 两个字段  
* 所有的模型类, 全局定义, 仅创建一次, 且必须经过初始化以后才可以使用  
* 参数: 模型名
* 返回值: 模型类 ModelClass

view(id)  
* 根据id创建一个实例. 应首先确保_records中有该id对应的数据.  
* 参数: id, integer or list
* 返回值: ModelClass 的实例

以下都是 odoo 接口, 全是 异步方法  
async call(method, args, kwargs)  
* 调用 _rpc.call 接口, 访问odoo  
* 如果出现 error 将返回 null
* 如果ModelClass是sudo副本, 则将以该sudo用户身份执行

async fields_get  
* 获取模型的各字段的属性

async search(domain, fields={}, kwargs={offset, limit, order})  
* 参数 domain, fields, offset, limit, order
* domain 过滤条件
* fields 对m2o, o2m, m2m字段的嵌套定义
* offset 丢弃的记录数, 默认为0
* limit 返回的记录数, 默认是不限制
* order 排序条件, 字符串 例如: 'age desc, name'
* 所有在 cls._feilds中定义的字段都将在返回值中
* 如果在参数 fields 对m2o, o2m, m2m字段作出嵌套定义, 则将嵌套返回对应模型的数据
* 数据存储在 cls._records中
* 返回值是一个 Odoo Model Class 的实例, 包含多条记录

async browse(id, fields={}, lazy=0)  
* 参数 id, fields, lazy
* id 可以是 integer 或 list
* fields 对m2o, o2m, m2m字段的嵌套定义
* lazy=0 则获得最新数据
* lazy=1 则懒加载, 优先从内存中获得数据
* 所有在 cls._feilds中定义的字段都将在返回值中
* 如果在参数 fields 对m2o, o2m, m2m字段作出嵌套定义, 则将嵌套返回对应模型的数据
* 数据存储在 cls._records中
* 返回值是一个 Odoo Model Class 的实例, 包含一条或多条记录, 依赖于参数id

async search_read(domain, fields={}, kwargs={offset, limit, order})  
* 先执行 cls.search(domain, fields, kwargs), 
* 再执行实例方法 look(fields)

async search_count(domain)  
* odoo 的 search_count方法

async read(ids, fields)  
* 先执行 cls.browse(ids, fields), 
* 再执行实例方法 look(fields)

async create(vals)  
* 先执行 odoo 的 create 方法
* 再执行 cls.browse(id)

async write(id, vals)  
* 先执行 odoo 的 write 方法
* 再执行 cls.browse(ids)

async unlink(id)  
* 先执行 odoo 的 unlink 方法
* 再更新 cls._records

以下是实例方法  
constructor(ids)
* 构造方法
* 禁止从外部直接调用构造方法
* 参数id是 integer 或 List
* id为 null, 表示一个 null 实例

len()
* 记录长度
* 可以用此函数，判断是否是空记录.  返回 0 表示空记录

list()
* 返回List, 其元素是 仅有一条记录的ModelClass实例

ids()
* 返回List, 所有的记录 id

view(id)
* 根据id, 返回一个实例

look1(fields)
* 认为只有一条记录, 返回该记录的 数据
* 参数 fields , Dict 格式, 可以嵌套
* 返回 Dict

look2(fields)
* 认为有多条记录, 返回所有记录的 数据
* 参数 fields , Dict 格式, 可以嵌套
* 返回 List, 其元素是 Dict

look(fields)
* 等同于 look1
 
attr(attr)
* 认为只有一条记录
* 参数 attr 字段名
* 从 cls.records中 取数据, 返回对应字段的值
* 如果是 m2o, o2m, m2m 字段, 则返回实例

setattr(attr,value)
* 认为只有一条记录
* 参数 attr 字段名
* 设置 字段的值, 写入 cls.records中
* TBD, 这类字段是自定义的字段, 在调用look()时 无法获得
* 是否应用于 多记录实例, 待议

以下是 odoo api
async call()
* 等同于类方法 cls.call
* 默认加上参数 this._ids

async write(vals)
* 等同于类方法 cls.write

async unlink()
* 等同于类方法 cls.unlink
 
async browse()
* 等同于类方法 cls.browse
 

以下几个是内部函数  
async _get_fields2(fields)  
* 内部函数, 需要严格测试  
* 服务于 cls.search() 和 cls.browse()  
* 对参数fields进行格式转换  
* 参数 fields 字典类型, 嵌套定义 m2o, o2m, m2m 字段
* 从cls._fields中获取字段, 会调用cls.init(), 可能发送网络请求
* 返回结果是 嵌套的 List 类型 

_set_multi(data, fields)  
_set_one(data, fields)  
* 内部函数, 需要严格测试  
* 服务于 cls.search() 和 cls.browse()  
* 对访问odoo读取到的数据, 进行格式转换, 写入 cls._records   
* 参数 data 和 fields
* 会用到 cls._fields
* 参数 data 是 访问服务器获得的数据
* 参数 fields 同 cls.search的参数 fields
* 返回值是 id 或 ids

_get_one(id, fields)  
_get_multi(ids, fields)  
* 内部函数, 需要严格测试  
* 服务于 实例函数 look(fields)  
* 根据fields, 递归读取_records中的数据  
* 参数 id或ids, fields
* 会用到 cls._fields
* 参数fields 同 实例函数look() 的参数

  
 