共享接口
## 获取当前用户的分享列表 GET /share/
```
GET /share/?page=1
```
参数可选，page翻页默认为1
响应结果
```json
{
"status": 1,
"info":
 [
    {"id": "6", "name": "文件名", "time":"2015-10-10 10:10:10"},
    {"id": "id", "name": "分享的名称", "time": "分享日期"},
 ]
}
```
## 分享文件 POST /share/
```
POST /share/
{fid:"文件id[必须]",name:"分享文件名[可无]",detail:"说明信息[可无]",anonymous:"是否匿名[可无]"}
```
操作成功的响应
```json
{
"status": 1,
"info": {"id": 123, "msg": "分享成功"}
}
```

## 获取分享详情 GET /share/:id
```
GET /share/123
```
响应结果
操作成功的响应
```json
{
"status": 1,
"info": {
 "id":"文件id",
 "name":"分享文件名",
 "detail":"说明信息",
 "anonymous":"是否匿名",
 "time":"2015-10-10 10:10:10",
 "user":"分享人",
 "url":"文件地址",
 "reference":"引用统计",
 "use_id":"用户id只有分享者自己可见",
 "fil_id":"分享的来源文件只有分享者自己可见"
 }
}
```
## 修改分享 PUT /share/:id
```
PUT /share/123
{name:"分享文件名",detail:"说明信息",anonymous="是否匿名"}
```
响应结果
```json
{
"status": 1,
"info": {修改的内容}
}
```
## 删除分享 DELETE /share/:id
```
DElETE /share/123
```
响应结果
```json
{
"status": 1,
"info": "删除成功"
}
```

## 搜索分享 /share/search
```
GET /share/search?page=1&key=关键字&tag=1
```
参数：
* `page`:页码可选
* `key`:关键字可选
* `tag`:标签id可选[暂未开放]

响应结果
```json
{
"status": 1,
"info":
 [
    {"id": "6", "name": "文件名", "time":"2015-10-10 10:10:10"},
    {"id": "id", "name": "分享的名称", "time": "分享日期"},
 ]
}
```

## 打印分享的文件 /share/:id/print
打印
```
POST /share/123/print
{pri_id="打印店id",copies="份数",color="颜色",isdouble="双面",ppt="ppt类型",requirements="要求"}
```

参数：
* `pri_id`:必选
* 其他可为空

# TODO 尚未开放
+ POST /share/:id/up
+ DELETE /share/:id/up
+ POST /share/:id/down
+ DELETE /share/:id/down