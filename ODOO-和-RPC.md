ODOO 设计思路
* odoopy 指代 原来的 odoo
* ODOO 是一个 class
* ODOO.addons 与 odoopy 的 addons 一一对应
* 构造函数需要4个参数 host, db, modules, models
* host, db 是访问 odoopy 的参数
* modules 指定, 用到 ODOO.addons 的哪些模块, 以及第三方扩展模块
* models 指定, 用到的 odoo-model
* 在构造时, 根据 modules, models 创建所有的 model-class
* ODOO的方法 env, 获取 model-class

RPC 设计思路
* RPC是一个class
* 构造函数参数 host, db, callbackerror
* host, db 是访问 odoopy 的参数
* callbackerror 是网络请求错误时的回调函数
* 通过 jsonrpc 向odoopy 发送网络请求
* 
