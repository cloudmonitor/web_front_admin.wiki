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

说明：返回创建的租户信息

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

#### 3、删除租户
请求类型： `GET`

请求URL: `/v1.0/admin/delete/tenant/<tenant_id>`

URL路径参数：

| 名称   |     字段类型 |    说明| 
| :-------- | --------:| :------: |
| tenant_id|   String|  租户id|
| token |   String|  用户认证token|


返回数据：

说明：返回删除成功状态码 `204`代表删除成功

#### 4、更新租户
请求类型： `POST`

请求URL: `/v1.0/admin/update/tenant/<tenant_id>`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| tenant_id|   String|  租户id|
| token |   String|  用户认证token|

POST请求参数（json类型）：

```json
{
    "tenant": {
        "name": "test02",
        "description": "A description ...",
        "enabled": true
    }
}
```

返回数据：

说明：返回更新的租户信息

```json
{
  "tenant": {
    "id": "676d2619d151466e9d1da24b37a61e74",
    "enabled": true,
    "description": "A description ...",
    "name": "test02",
    "extra": {
      
    }
  }
}
```

#### 5、获取租户配额信息
请求类型： `GET`

请求URL: `/v1.0/admin/tenant/<tenant_id>/quota`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| tenant_id|   String|  租户id|
| token |   String|  用户认证token|


返回数据：

说明：返回租户配额信息

```json
{
  "quota_set": {
    "injected_file_content_bytes": 10240,
    "metadata_items": 128,
    "server_group_members": 10,
    "server_groups": 10,
    "ram": 51200,
    "floating_ips": 10,
    "key_pairs": 100,
    "injected_file_path_bytes": 255,
    "instances": 10,
    "security_group_rules": 20,
    "injected_files": 5,
    "cores": 20,
    "fixed_ips": -1,
    "id": "676d2619d151466e9d1da24b37a61e74",
    "security_groups": 10
  }
}
```

#### 6、更新租户配额信息
请求类型： `POST`

请求URL: `/v1.0/admin/update/tenant/<tenant_id>/quota`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| tenant_id|   String|  租户id|
| token |   String|  用户认证token|

POST请求参数（json类型）：

```json
{
  "quota_set": {
    "injected_file_content_bytes": 10240,
    "metadata_items": 128,
    "server_group_members": 10,
    "server_groups": 10,
    "ram": 51200,
    "floating_ips": 10,
    "key_pairs": 100,
    "injected_file_path_bytes": 255,
    "instances": 10,
    "security_group_rules": 20,
    "injected_files": 5,
    "cores": 20,
    "fixed_ips": -1,
    "security_groups": 10
  }
}
```

返回数据：

说明：返回租户配额信息

```json
{
  "quota_set": {
    "injected_file_content_bytes": 10240,
    "metadata_items": 128,
    "server_group_members": 10,
    "server_groups": 10,
    "ram": 51200,
    "floating_ips": 10,
    "key_pairs": 100,
    "injected_file_path_bytes": 255,
    "instances": 10,
    "security_group_rules": 20,
    "injected_files": 5,
    "cores": 20,
    "fixed_ips": -1,
    "id": "676d2619d151466e9d1da24b37a61e74",
    "security_groups": 10
  }
}
```

