通过模型创建函数动态创建 odoo Model Class  

模型创建函数  
参数:  
* model:  odoo 模型名  
* fields: 数组类型, 指定该模型有哪些字段. 明确指定模型的字段, 在和odoo同步数据时, 只同步这些字段的数据  
* rpc:  RPC class 的一个实例, 提供访问odoo的接口    
* env:  字典类型, 所有的已经创建的 odoo Model Class  

* 返回值:  一个 odoo Model Class   

odoo Model Class 的定义:  
类属性:  
* cls._name: string, odoo 模型名, 访问odoo时需要模型名称  
* cls._rpc: RPC class 的一个实例, 提供访问odoo的接口  
* cls._env:  Dict, {'model': OdooModelClass }, 所有的已经创建的 odoo Model Class  
* cls._records: Dict, {'id':{[field]:value}}, 该模型的所有数据记录, 与odoo同步  
* cls._fields_raw: List, ['field'],  模型创建时, 提供的参数 fields  
* cls._fields: Dict, {'field': {type:value, relation: value}}  

类函数:  
async init()  
* 对类属性 cls._fields 赋值, 全局仅执行一次  
* 异步方法, 会调用 cls.fields_get() 获取字段的类型.  
* 对于many2one, one2many, many2many字段, 获得 relation, 对应模型  

env(model)  
* 根据模型名, 从 cls._env中 获取一个odoo Model Class  
* 如果该模型 尚未在 cls._env中注册, 则动态创建一个, 且 cls._fields 中只有 id, name 两个字段  
* 所有的模型类, 全局定义, 仅创建一次, 且必须经过初始化以后才可以使用  

view(id)  
* 根据id创建一个实例. 应首先确保_records中有该id对应的数据.  
* id是否允许是list, 待议.  

以下都是 odoo 接口, 全是 异步方法  
async call(method, args, kwargs)  
* 调用 _rpc.call 接口, 访问odoo  
* 如果出现 error 将返回 null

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
* 参数ids是 integer 或 List
* ids为 null, 表示一个 null 实例
* ids 为integer, 我们称为单记录实例
* ids 为List, 我们称为多记录实例

list()
* 仅服务于多记录实例
* 返回List, 其元素是 单记录实例

view(id)
* 仅服务于多记录实例
* 根据id, 返回对应的单记录实例

look(fields)
* 对于多记录实例, 返回 List, 其元素是Dict
* 对于单记录实例, 返回 Dict
* 参数 fields 是 Dict格式, 需要访问的字段. 
* 参数 fields, 可以是嵌套格式, 以定义 m2o, o2m, m2m字段
 
async write(vals)
* 等同于类方法 cls.write

async unlink()
* 等同于类方法 cls.unlink
 
attr(attr)
* 仅用于单记录实例
* 参数 attr 字段名
* 从 cls.records中 取数据, 返回对应字段的值
* 如果是 m2o, o2m, m2m 字段, 则返回实例
* 是否可以应用于 多记录实例, 待议 

setattr(attr,value)
* 仅用于单记录实例
* 参数 attr 字段名
* 设置 字段的值, 写入 cls.records中
* TBD, 这类字段是自定义的字段, 在调用look()时 无法获得
* 是否应用于 多记录实例, 待议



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

  
 