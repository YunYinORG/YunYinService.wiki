YunYin API接口 说明

## 基本格式
+ 支持操作 `GET` `POST` `PUT` `DELETE`
+ 返回结果`json`格式

操作成功
```json
{
"status": 1,"info": 操作结果返回信息
}
```
认证信息失效(需要重新登陆)
```json
{
"status": -1,"info": "用户信息验证失效，请重新登录！"
}
```
认证失败(无权访问)
```json
{
"status": -2,"info": "账号验证失败无权访问！"
}
```
其他情况，操作失败

## 用户端API接口列表
* [验证auth](https://github.com/YunYinORG/YunYinService/wiki/index_auth)
* [资源books](https://github.com/YunYinORG/YunYinService/wiki/index_books)【部分需登录】
* [文件file](https://github.com/YunYinORG/YunYinService/wiki/index_file)【必须已登录】
* [密码password](https://github.com/YunYinORG/YunYinService/wiki/index_password)【部分登录】
* [打印店printers](https://github.com/YunYinORG/YunYinService/wiki/index_printers)【部分登录】
* [学校school](https://github.com/YunYinORG/YunYinService/wiki/index_school)【无需登录】
* [分享share](https://github.com/YunYinORG/YunYinService/wiki/index_share)【部分登录】
* [标签tags](https://github.com/YunYinORG/YunYinService/wiki/index_tags)【部分登录】
* [订单task](https://github.com/YunYinORG/YunYinService/wiki/index_task)【必须已登录】
* [用户user](https://github.com/YunYinORG/YunYinService/wiki/index_user)【必须已登录】

## 打印店端API接口列表
* [验证auth](https://github.com/YunYinORG/YunYinService/wiki/printer_auth)
