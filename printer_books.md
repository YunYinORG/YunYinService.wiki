/Printer/books/
-----------
打印店资源管理接口

## 获取资源列表 GET /printer/books/
```
GET /printer/books/?page=1&key=关键字
```
响应
```json
{
"status": 1,
"info":
 [
    {"id": "6", "name": "测试关键字", "img": "暂时忽略此字段", "price": "1"},
    {"id": "8", "name": "测试", "img": "暂时忽略此此字段", "price": "1"},
 ]
}
```
## 添加新的资源 POST /printer/books/
```
POST /printer/books/
{books,name,price,detail}
```
参数说明(批量插入或者单条插入二选一)
+ `books`字符串所有资源名,换行分开【批量添加】
+ `name`资源名【单条添加】
+ `price`价格【单条添加】
+ `detail`详细描述【单条添加】

返回成功插入的结果【单条】（多条只有书名）
```json
{
"status": 1,
"info":{
"name": "期末试卷",
"pri_id": "2",
"price": 1.5,
"detail": "描述信息",
"id": "15"
}
}
```
## 获取详细信息 GET /printer/books/:id
```
GET /printer/books/123
```
返回
```json
{
"status": 1,
"info":{
"id": "15",
"pri_id": "2",
"name": "期末试卷",
"price": "1.5",
"image": null,
"detail": "描述信息",
"count": "0",
"time": "2015-10-25 03:29:40",
}
}
```

## 修改信息 PUT /printer/books/:id
```
PUT /printer/books/123
{name,price,detail}
```
参数未修改则无需提交

返回
```json
{
"status": 1,
"info":{
"修改的信息"
}
}
```

## 删除 DELETE /printer/books/:id
```
DELETE /printer/books/123
```
返回
```json
{
"status": 1,
"info":"删除成功！"
}
```