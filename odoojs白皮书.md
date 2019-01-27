## 名词列表:
### odoopy
[odoo](https://www.odoo.com/)是一个ERP产品, 但我们把他看作是一个开发平台.   
为了更准确的描述, 在我们的文档中以 odoopy 称呼他.

### jsonrpc
jsonrpc 是 odoopy 对外提供的 api接口方法

### odoojs
odoojs 是一个 javascript 类库,  
通过 odoopy 的 jsonrpc, 从 odoopy 中获取数据, 再重新组织, 供前端开发使用  
odoojs 为前端开发程序员提供了非常友好的 odoopy 接口.  

### odoo-model
指 odoopy 中的 model  

### model-class
odoojs 中的 model, 与 odoo-model 一一对应  

### model-instance
model-class 的实例, 包括0条, 1条, 或多条数据记录  

## odoojs 的技术架构
### odoojs 的组成
odoojs分三部分 model-creator, RPC, ODOO  
model-creator 提供了动态创建 model-class 的方法  
RPC 封装了 访问 odoopy 的接口  
ODOO 是 odoojs 的对外接口

### odoojs 的工作原理
ODOO 构造时, 初始化 RPC 建立与 odoopy 的连接, 创建所有的 model-class.
 



### TBD
odoopy 提供了功能完善的ERP产品, 同时也是一个理想的应用开发平台.  

odoojs 对访问 odoopy 的网络请求进行了封装.  
使用 odoojs, 不再关心网络请求的细节, 
