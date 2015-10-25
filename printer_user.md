/printer/user
============
用户信息查询【只有同学在此店打印过，才允许查询此同学的信息】

获取用户信息 GET /printer/user/:id
----------
```
GET /printer/user/1
```
返回
```json
{
"status": 1,
"info":{
"name": "姓名",
"number": "学号",
"phone": "打码手机",
"email": "打码邮箱",
"sch_id": "学校",
"id": 1
}
}
```

获取真实手机号 GET /printer/user/:id/phone
---------
```
GET /printer/user/1/phone
```
返回
```json
{"status": 1, "info": "手机号"}
```

获取真实邮箱 GET /printer/user/:id/email
---------
```
GET /printer/user/1/email
```
返回
```json
{"status": 1, "info": "邮箱"}
```