## 搜索打印店资源列表 /books/
```
GET /books/?page=1&key=关键字
```

返回结果
```json
{
"status": 1,
"info":
 [
	{"id": "6", "name": "测试关键字", "detail": null, "pri_id": "1"},
	{"id": "8", "name": "测试", "detail": "测试关键字", "pri_id": "1"},
	{"id": "10", "name": "关键字测试", "detail": null, "pri_id": "1"},
	{"id": "12", "name": "测试2", "detail": "关键字测试", "pri_id": "1"}
 ]
}
```

## 获取书籍详情 GET/books/:id
需要登录后查看
```
GET /books/123
```
返回数据
```json
{
"status": 1,
"info":{
	"id": 12,
	"pri_id": "1",
	"name": "测试2",
	"price": "",
	"image": null,
	"detail": null,
	"count": "0",
	"time": "2015-10-18 16:16:48",
	"printer": "11"
}
}
```