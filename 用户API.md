### 用户模块API
#### 1、获取所有用户API
请求类型： `GET`

请求URL: `/v1.0/admin/users`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| token |   String|  用户认证token|

返回数据：

说明：返回所有用户信息

```json
{
  "users": [
    {
      "username": "user01",
      "name": "user01",
      "id": "b3316fd36b58436aa035bf3844deb768",
      "enabled": true,
      "email": null,
      "tenantId": "fab30037b2d54be484520cd16722f63c"
    },
    {
      "username": "admin",
      "name": "admin",
      "enabled": true,
      "email": null,
      "id": "bfbe4e2b9bc24f7dab77319d290ea134"
    }
  ]
}
```

#### 2、创建用户
请求类型： `POST`

请求URL: `/v1.0/admin/create/user`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| token |   String|  用户认证token|
|role_id| String| 角色id|

POST请求参数（json类型）：

```json
{
    "user": {
        "email": "newuser@example.com",
        "password": "123456",
        "enabled": true,
        "name": "newuser",
        "tenantId": "fab30037b2d54be484520cd16722f63c"
    }
}
```

返回数据：

说明：返回创建的用户信息

```json
{
  "user": {
    "username": "newuser",
    "name": "newuser",
    "id": "92f8f36178324d37ba35ecd5dcb9dae9",
    "enabled": true,
    "email": "newuser@example.com",
    "tenantId": "fab30037b2d54be484520cd16722f63c"
  }
}
```

#### 3、删除用户
请求类型： `GET`

请求URL: `/v1.0/admin/delete/user/<user_id>`

URL路径参数：

| 名称   |     字段类型 |    说明| 
| :-------- | --------:| :------: |
| user_id|   String|  用户id|
| token |   String|  用户认证token|


返回数据：

说明：返回删除成功状态码 `204`代表删除成功


#### 4、批量删除用户
请求类型： `POST`

请求URL: `/v1.0/admin/delete/user_list`

URL路径参数：

| 名称   |     字段类型 |    说明| 
| :-------- | --------:| :------: |
| token |   String|  用户认证token|

POST请求数据：

```json
{
    "user_id": ["123344544", "112233333"]
}
```

返回数据：

说明：返回删除成功状态码 `204`代表删除成功

```json
{
    "123344544": 204,
    "112233333": 500
}
```

#### 5、更新用户
请求类型： `POST`

请求URL: `/v1.0/admin/update/user/<user_id>`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| user_id|   String|  用户id|
| token |   String|  用户认证token|

POST请求参数（json类型）：
其中更新密码时只需要`password`字段

更改租户时只需要`tenantId`字段

需要哪个字段传入即可，不需要可以不传
```json
{
    "user": {
        "email": "newuser@example.com",
        "password": "123456",
        "enabled": true,
        "name": "newuser",
        "tenantId": "fab30037b2d54be484520cd16722f63c"
    }
}
```

返回数据：

说明：返回更新后的用户信息

```json
{
  "user": {
    "username": "test0001",
    "name": "test0001",
    "extra": {
      "email": "test0001@example.com",
      "roles": [
        {
          "id": "0107917c8f0943c7aec85a400af57443",
          "name": "user"
        }
      ]
    },
    "enabled": true,
    "id": "429d0ebc8a9b4b56a3938ed1017978f7",
    "tenantId": "fab30037b2d54be484520cd16722f63c",
    "email": "test0001@example.com"
  }
}
```

#### 6、获取租户的所有用户API
请求类型： `GET`

请求URL: `/v1.0/admin/tenants/<tenant_id>/users`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| token |   String|  用户认证token|
| tenant_id|   String|  租户id|

返回数据：

说明：返回租户下所有用户信息

```json
{
  "users": [
    {
      "username": "user01",
      "name": "user01",
      "id": "b3316fd36b58436aa035bf3844deb768",
      "enabled": true,
      "email": null,
      "roles":[
          {
              "id":"ecf3f10fe67a4f70905b5d79135e44dc",
              "name":"admin"
          }
       ]
    }
  ]
}
```
