标签接口

## Tags

## 获取标签列表 /tags/
```
GET /task/?key='关键字可缺省'
```

新建标签
```
POST /tags/
{'name':'标签名'}
```

#### /tags/:id
获取标签详情
```
GET /tags/123
```

关联标签
```
POST /tags/123
{'sid':'关联的shareid'}
```
