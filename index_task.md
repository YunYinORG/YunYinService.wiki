## Task
订单任务接口 /task/

## 打印任务列表 GET /task/

```
GET /task/?page=1
```
响应
```json
{
"status": 1,
"info":[
{
"id": "26",
"use_id": "1",
"pri_id": "1",
"name": "打印任务名称",
"requirements": "说明",
"copies": "2",
"isdouble": null,
"status": null,
"color": null,
"format": "0",
"sended": "0",
"time": "2015-10-10 10:10:10",
"printer": "打印店名称"
}]
}
```

## 修改打印任务 PUT task/:id
```
PUT /task/1234
{pri_id="打印店id",copies="份数",color="彩印",isdouble="双面",'format'="格式要求",requrements="要求"}
```
参数说明
* 一旦文件下载之后，将不可修改

响应结果
```json
{
"status": 1,
"info":"修改成功"
}
```

## 删除打印任务 DELETE /task/:id
```
DELETE /task/123
```
响应结果
```json
{
"status": 1,
"info":"删除成功"
}
```

## 获取打印任务详情 GET /task/:id
```
GET /task/123
```
响应结果
```json
{
"status": 1,
"info":
{
"id": "26",
"use_id": "1",
"pri_id": "1",
"url":"下载链接",
"name": "打印任务名称",
"requirements": "说明",
"copies": "2",
"isdouble": null,
"status": null,
"color": null,
"format": "0",
"sended": "0",
"time": "2015-10-10 10:10:10",
"printer": "打印店名称"
}
}