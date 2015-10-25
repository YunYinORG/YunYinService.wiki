/printer/task
==================
打印店任务(订单)管理

查询订单 GET /printer/status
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