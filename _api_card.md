校园卡信息查询接口 Card
============

获取信息 POST /card/
--------
需要包含用户token
```
POST /card/
```
参数说明
* `apikey` 应用使用的APIkey 
* `name`  用户姓名
* `number` 学号
* `school` 学校id(可选)

返回数据
成功操作
```json
{
"status": 1,
"info":{
"name": "姓名",
"number": "学号",
"phone": "真实手机",
"email": "真实邮箱",
"sch_id": "学校",
"id": 1
}
}
```
失败操作
```json
{
"status": 0,
"info":"失败原因"
}
}
```
未登录
```json
{
"status": -1,
"info":"认证失败"
}
```


获取信息 POST /card/phone
--------
需要包含用户token
```
POST /card/phone
```
参数说明
* `apikey` 应用使用的APIkey 
* `phone` 手机号

返回数据
成功操作
```json
{
"status": 1,
"info":"操作成功"
}
```