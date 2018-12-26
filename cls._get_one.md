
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

```
测试涵盖的情况:
* **字段在 fields, cls._fields, cls._records 中不一致 ：**
   * cls._records中没有fields想要的字段，该属性值为`undefined`；
```javascript

```
   * cls._fields中没有该字段，最终返回的对象不会存在该键；
* **m2o字段 为null 或不 为null：**
   * fields中m2o字段为null，返回该字段的`{id,name}`；
   * 不为null，返回对应字段。
* **o2m字段  为null 或不 为null：**
   * o2m字段为null，返回id组成的数组`[···]`；
   * 不为null，返回对应字段。
* **id 为空：**
   * 自动添加id字段。
* **cls._records 中 , 数据为空：**
   * [函数报错]()



