密码管理

## 修改密码 PUT /password/
```
PUT /password/
{'password':'密码md5之后的32小写位字符串','old':'原密码md5之后的32位小写字符串'}
```
响应
```json
{
"status": 1,
"info":"修改成功"
}
```

## 发送找回短信(找回密码第一步) POST /password/phone
```
POST /passsword/phone
{'phone':"手机号",
'number':"学号"
}
```
响应
```json
{
"status": 1,
"info":"短信发送成功"
}
```

## 发送找回邮件(找回密码第一步) POST /password/email
```
POST /passsword/email
{'email':"邮箱",
'number':"学号"
}
``` 
操作成功返回结果
```json
{
"status": 1,
"info":"找回验证码已经发送到xxx@xxx.xxx"
}
```

## 提交验证码（找回密码第二部） POST /password/code
一次验证码最多可尝试三次
```
POST /password/code
{'code':'验证码'}
```
操作成功相应
```json
{
"status": 1,
"info":"验证成功请重置！"
}
```

## 找回重置密码（找回密码最后一步） POST /password/
```
POST /password 
{'password':'md5之后的字符串（32位小写）'}
```
```json
{
"status": 1,
"info":"密码重置成功"
}
```

## 通过学校账号找回(找回第一步) POST /password/verify
```
POST /password/verify
{
"number":"学号",
"password":"密码",
"sch_id":"学校id”
"code":"验证码"(可选)
}
```
操作成功响应
```json
{
"status": 1,
"info":"验证成功，请重置密码"
}
```
