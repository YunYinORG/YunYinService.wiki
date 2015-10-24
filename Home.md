YunYin API接口 说明

## 基本格式
+ 支持操作 `GET` `POST` `PUT` `DELETE`
+ 返回结果`json`格式

## 常见返回结果
* 操作成功
```json
{
"status": 1,"info": 操作结果返回信息
}
```
* 操作失败
```json
{
"status": 0,"info": "失败信息和提示"
}
```
* 认证信息失效(需要重新登陆)
```json
{
"status": -1,"info": "用户信息验证失效，请重新登录！"
}
```
* 认证失败(无权访问)
```json
{
"status": -2,"info": "账号验证失败无权访问！"
}
```
* 服务器错误
```json
{
"status": -10,"info": {"code":"错误码"}
}
```

## 端接口认证调用说明
* Web正常登陆等无需特殊处理
* 桌面客户端 sid作为Session-ID的参数加载请求头中
* APP客户端 sid作为Session-ID的参数加载请求头中，token认证失败时使用作为Token参数
