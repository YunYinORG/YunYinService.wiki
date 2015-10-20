验证接口 之后会调整登陆策略

## 登陆验证 POST /auth/
```
POST /auth/
{number:'学号',password:'密码',sch_id:'学校ID，可选'}
```

学号`number`，密码`password`为必须
学校`sch_id`，学校可选（可以无此参数）支持数字，数组（多个学校）


## 注销 GET /auth/logout
```
GET /auth/logout
```