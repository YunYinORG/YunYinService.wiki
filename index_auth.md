验证接口 之后会调整登录策略

## 登录验证 POST /auth/
```
POST /auth/
{number:'学号',password:'密码'}
```
参数说明
+ `number` 学号 ，必须
+ `password` 密码，必须
+ `sch_id` 限制学校，可选
+ `code` 验证码，可选
+ `verify_cookie` 验证码同步cookie，可选(app端使用)

响应

注册(验证成功)
```json
{
"status": 2,
"info":{
  "sid":"字符串session id",
  "user":{
   "number":"学号",
   "name":"姓名",
   "sch_id":"学校id"
   },
  "msg":"验证成功",
  "url":"/User/"
 }
}
``` 
登录成功
```json
{
"status": 1,
"info":{
  "sid":"session id",
  "user":{
   "number":"学号",
   "name":"姓名",
   "sch_id":"学校id"
   },
  "msg":"登录成功",
  "token":"用于保存token"
}
}
``` 
说明其中`token`和`sid`(header中的`Session-ID`的参数)为APP中使用的参数

## 注销 GET /auth/logout
```
GET /auth/logout
```
响应
```json
{
"status": 1,
"info":"注销成功!"
}
```