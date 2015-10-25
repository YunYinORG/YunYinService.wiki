Printer/auth
-------------
打印店登录认证接口 /pinter/auth/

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

## 注销 GET /printer/auth/logout
```
 GET /printer/auth/logout
```
响应
```json
{
"status": 1,
"info":"登录信息已注销！"
}
```