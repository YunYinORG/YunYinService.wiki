学校信息查询

## 学校列表查询 GET /school/
```
GET /school/?key=关键词
```
应答结果
```json
{
"status": 1,
"info":{
"1":{"id": "1", "name": "南开大学", "abbr": "nku","verify":"信息门户","verifyurl":"http://urp.nku.cn"},
"2":{"id": "2", "name": "天津大学", "abbr": "tju","verify":"办公网","verifyurl":"http://urp.nku.cn"},
"3":{"id": "3", "name": "天津商职", "abbr": "tifert","verify":"验证系统","verifyurl":"验证地址"}
}
}
```

## 学校详情查询 GET /school/:id
```
GET /school/1
```
应答结果
```json
{
"status": 1,
"info":{
"verifyurl": "http://urp.nku.cn",
"verify": "信息门户",
"id": "1",
"name": "南开大学",
"address": "天津市 南开区 卫津路94号",
"abbr": "nku",
"number": "/^(([1][0-5]\\d{5})|([1|2]1201[0-5]\\d{4}))$/"
}
}
```

## 获取认证验证码 GET /school/:id/code
```
GET /school/2/code
```
应答
```json
{
"status": 1,
"info":{
   "img":"data:image/png;base64,base64编码的图像",
   "verify_cookie":"验证cookie字符串"
  }
}
```

## 判断学校 POST /school/number
```
POST /shcool/number
{'number':'学号[必须]'，
'black':'排除的学校如1,2[可选]'
'white':'限定范围如1，2[可选]'
}
```
响应
```json
{
"status": 1,
"info":{"2": 0}
}
```