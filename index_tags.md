## Tags
标签接口/tags/


## 获取标签列表 /tags/
```
GET /task/?key='关键字可缺省'
```
响应
```json
{
"status": 1,
"info":[
{
"id": "1",
"name": "名称"
}
]
}
```

## 新建标签 POST /tags/
```
POST /tags/
{'name':'标签名'}
```
响应
```json
{
"status": 1,
"info":
{
"id": "1",
"msg": "添加成功"
}
}
```
## 获取标签详情 GET /tags/:id
```
GET /tags/123
```
响应结果
```json
{
"status": 1,
"info":{
"id": 1,
"use_id": "1",
"name": "名称",
"count": "1",
"time": "2015-10-10 10:10:10",
"user": "用户"
}
}
```

## 关联标签 POST /tags/123
```
POST /tags/123
{'sid':'关联的shareid'}
```
响应
```json
{
"status": 1,
"info":"msg": "添加成功"
}
```