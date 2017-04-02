#### Demo示例
请求类型： `POST`

请求URL: `/<tenant_id>/user`

URL路径参数(包括`?detail=1`)：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| tenant_id|   String|  租户ID|
| detail|   int|  详情|

POST请求参数： 

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| name |   String|  用户名|

返回数据：

说明：返回用户名`name`

```json
{"name": "zhangshan"}
```

```json
{"username": "zhangshan"， # 用户名
 "password":"123",  # 密码
 "email":"123@qq.com", # 邮箱
 "realname":"小强",  # 真实名字
 "osname":"user01",  #　OpenStack 对应的用户名
 "ospword":"user01",  # OpenStack 对应的密码
}
```

