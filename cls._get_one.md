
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

测试涵盖的情况:
* 字段在 fields, cls._fields, cls._records 中不一致 
* m2o字段 为null 或不 为null
* o2m字段  为null 或不 为null
* id 为 空
* cls._records 中 , 数据为空



