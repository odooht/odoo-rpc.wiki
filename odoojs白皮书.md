## 名词列表:
### odoopy
[odoo](https://www.odoo.com/)是一个ERP产品, 但我们把他看作是一个开发平台.   
为了更准确的描述, 在我们的文档中以 odoopy 称呼他.

### jsonrpc
jsonrpc 是 odoopy 对外提供的 api 接口方法.

### odoojs
odoojs 是一个 javascript 类库,  
通过 odoopy 的 jsonrpc, 从 odoopy 中获取数据, 再重新组织, 供前端开发使用.
odoojs 为前端开发程序员提供了非常友好的 odoopy 接口.  

### odoo-model
指 odoopy 中的 model  

### model-class
odoojs 中的 model, 与 odoo-model 一一对应.

### model-instance
model-class 的实例, 包括0条, 1条, 或多条数据记录.

### 异步函数
odoojs 访问 odoopy, 需要网络请求.  
将这些网络请求, 封装为异步函数.  
这样发送网络请求, 就像使用普通函数一样.  

### 同步函数
相对应异步函数, 我们把不需要网络请求的普通函数,称为同步函数.

## odoojs 的使用方法
### 初始化
* 引入 odoojs.
* 配置 odoopy 的服务器地址, 数据库名称.

### 登录并访问odoo-model
* 提供用户名和密码登录odoopy服务.
* 根据 odoo-model 名称, 获取一个 model-class.
* 调用 model-class/model-instance 的异步函数, 访问 odoopy, 刷新数据.
* 调用 model-instance 的同步函数, 根据前端页面的需要, 使用数据.

## odoojs 的技术架构
### odoojs 的组成
* odoojs分三部分 model-creator, RPC, ODOO.
* model-creator 提供了动态创建 model-class 的方法.
* RPC 封装了 访问 odoopy 的接口.
* ODOO 是 odoojs 的对外接口.

### odoojs 的工作原理
* 在 RPC 中, 将对 odoopy 的网络请求, 封装为异步函数.
* 在 ODOO 中, 通过 model-creator 创建所有的 model-class.
* model-class/model-instance 中, 封装了所有的 odoo-model 方法. 
* model-class/model-instance 中的异步函数, 底层调用 RPC, 以发送网络请求, 从 odoopy 中刷新数据.
* model-class/model-instance 中, 存有所有刷新过的 odoo-model 数据.
* 以普通的访问对象,属性等的方法, 非常友好的使用 model-class/model-instance 中的 odoo-model 数据. 
* 这些使用 odoo-model 数据的方法, 与 odoopy 中使用 model 数据的方法, 非常相似.
* 在使用数据的过程中, 不必关心数据的刷新. 只要所调用的函数是异步的, 就会自动发送网络请求, 更新数据.

## odoojs 的应用价值
### odoojs 是 odoopy 在前端的完美解决方案.
* odoopy 提供了功能完善的ERP产品, 同时也是一个理想的应用开发平台. 
* odoopy 在本地化实施过程中, 使用 odoojs 实现前端开发, 可以极大提高客户满意度.

### odoojs 提高了前端应用开发效率
* odoojs 依托 odoopy, 封装了业务流程.
* 使用 odoojs, 在前端开发中, 可以专注于UI/UE, 最大程度上提高开发效率.

### 响应式应用开发成为可能
* odoopy 本身具有快速业务流程建模的能力.
* odoojs 打通了前端开发的接口.
* odoojs 是纯js库, 与 React, VUE, AngularJS 等当前流行的前端开发框架, 无缝衔接.
* 多变的客户需求, 对互联网应用开发的开发效率有极高的要求.
* 快速响应客户要求, 迭代式开发, 方可在开发效率和满足客户需求之间找到平衡点.
* odoopy, odoojs, React/VUE/AngularJS, 共同组成了高效的互联网应用开发技术路线.
* 随需而动, 极致体验, 响应式应用开发, 是当前互联网应用开发的现实需要.