/printer/task
==================
打印店任务(订单)管理

查询订单 GET /printer/status
--------------- 
```
GET /printer/status?page=1&status=1
```
参数说明
+ `page`翻页默认为1[可缺省]
+ `status`筛选的任务状态默认全部未处理完的订单[可缺省]

返回数据
```json
{
"status": 1,
"info":[
{
"name": "毕业论文.docx",
"id": "28",
"color": "0",
"format": "0",
"double": "0",
"copies": "1",
"status": "1",
"time": "2015-10-25 10:27:30",
"requirements": null,
"user": "用户名"
}
]
}
```

获取详细信息 GET /printer/task/:id
---------------
```
GET /printer/task/123
```
返回结果
```json
{
"status": 1,
"info":{
"id": 28,
"use_id": "3",
"pri_id": "2",
"url": "http://xxxx下载.url",
"name": "毕业论文.docx",
"requirements": null,
"copies": "1",
"double": "0",
"status": "1",
"color": "0",
"format": "0",
"sended": "0",
"time": "2015-10-25 10:27:30"
}
}
```
修改订单状态 PUT /printer/task/:id
------------------
```
PUT /printer/task/123
{status}
```
参数
+ `status`订单任务状态
+ `payed` 支付状态(暂时忽略)

获取原始文件 GET /task/:id/file
-------------------
文件转换乱码时使用之
```
GET /task/30/file
```
响应
```json
{
"status": 1,
"info": "原始文件下载地址"
}
```


