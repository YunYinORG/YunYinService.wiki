南开BBS接口
========

私信接口
-------
```
POST http://bbs.nankai.edu.cn/XXX
```
参数
* `account`:发送者账号(学号)
* `password`: 密码
* `apitoken`:应用授权token
* `to`:接收者账号（学号）
* `message`:消息内容

返回响应(json编码)：
```json
{ 
"status":"数字状态码:1成功，0接收者账号不存在，-1账号验证错误，-2token无效，-3其他错误"
}
```