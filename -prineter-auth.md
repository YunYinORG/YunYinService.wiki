打印店断登陆接口

##登录 POST /printer/auth/
```
POST /printer/auth/
```
参数
+ `account`账号
+ `password`md5后的32位小写字符串

响应 
```json
{
"status": 1,
"info":
 {
 "sid": "认证id作为客户端Session-ID的参数",
 "printer":
   {
    "id": "2",
    "sch_id": "1",
    "status": "1",
    "name": "打印店名"
    }
  }
}
```