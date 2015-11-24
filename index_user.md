##user
用户信息接口 /user/

## 获取登录信息 GET /user/
```
GET /user/
```
响应
```json
{
    "status": 1,
    "info": {
        "msg": "亲爱的同学,已经成功登录",
        "user":{
               "name":"姓名",
                "id": "5",
                "sch_id":"学校id"
               }
    }
}
```
## 注册用户 POST /user/
```
POST /user/
{password:'密码md5之后的32位小写字符,如果空使用认证密码'}
```
响应
```json
{
    "status": 1,
    "info": {
        "msg": "亲爱的同学,已经成功登录",
        "token": "token字符串,开免登录使用",
        "user": {"id":12,"number":"学号","name":"姓名","sch_id":"学校id"}
    }
}
```
## 用户相信信息 GET /user/:id
````
GET /user/123
````

响应(手机号和邮箱打码)
```json
{
    "status": 1,
    "info": {
        "name": "姓名",
        "number": "学号",
        "phone": "182********",
        "email": "n***@yunyin.org",
        "school": "天津大学"
    }
}
```

## 获取真实手机号 GET /user/:id/phone
```
GET /user/123/phone
```
响应
```json
{
    "status": 1,
    "info": "13888888888"
}
```

## 绑定手机(发送手机验证码) POST /user/:id/phone
```
POST /user/123/phone
{phone:'手机号'}
```
响应
```json
{
    "status": 1,
    "info": "已发送"
}
```

## 修改绑定手机(提交验证码) PUT /user/:id/phone
```
PUT /user/123/phone
{code:'验证码'}
```
响应
```json
{
    "status": 1,
    "info": "绑定成功"
}
```

## 获取真实邮箱 GET /user/:id/email
```
GET /user/123/email
```
响应
```json
{
    "status": 1,
    "info": "13888888888@yunyin.org"
}
```

## 绑定邮箱(发送验证信息) POST /user/:id/email
```
POST /user/123/email
{email:'test@mails.yunyin.org'}
```
响应
```json
{
    "status": 1,
    "info": "验证邮件成功发送至：test@mails.yunyin.org"
}
```

## 提交邮箱验证码(发送验证信息) PUT /user/:id/email
尚未添加
```
POST /user/123/email
{code:'xj1234'}
```
