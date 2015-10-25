/printer/password/
------------
密码管理

#### 密码找回流程
>1. 提交账号(`account`)+手机号('phone')或者邮箱(`email`)=>发送成功下一步
>2. 提交收到的验证码(`code`)=>验证成功下一步
>3. 提交新的密码(`password`)=>完成重置

## * 修改密码 PUT /printer/password/
```
PUT /printer/password/
{'password':'密码md5之后的32小写位字符串','old':'原密码md5之后的32位小写字符串'}
```
响应
```json
{"status": 1,"info":"修改成功"}
```

## * 发送手机验证码(找回密码第一步) POST /printer/password/phone
```
 POST /printer/password/phone
{account,phone}
```
参数
+ `account`账号必需
+ `phone`绑定的手机号必需
返回
```json
{"status": 1,"info": "验证短信已发送"}
```
## * 发送邮箱验证码(找回密码第一步) POST /printer/password/email
```
 POST /printer/password/email
{account,email}
```
参数
+ `account`账号必需
+ `email`绑定的邮箱必需
返回
```json
{"status": 1,"info": "验证邮件已发送"}
```

## * 提交验证码（找回密码第二部） POST /printer/password/code
一次验证码最多可尝试三次
```
POST /printer/password/code
{'code':'验证码'}
```
返回
```json
{"status": 1,"info": "验证成功"}
```
## * 找回重置密码（找回密码第三部步） POST /printer/password/
```
POST /printer/password 
{'password':'md5之后的字符串（32位小写）'}
```
返回
```json
{"status": 1,"info":"密码重置成功"}
```