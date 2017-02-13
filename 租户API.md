### 租户模块API
#### 1、获取所有租户API
请求类型： `GET`

请求URL: `/v1.0/admin/tenants`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| token |   String|  用户认证token|

返回数据：

说明：返回所有租户信息

```json
{
  "tenants": [
    {
      "enabled": true,
      "description": "A description ...",
      "name": "test",
      "id": "5c40e388d58040589e68fec04b20b2b8"
    },
    {
      "enabled": true,
      "description": "Admin Project",
      "name": "admin",
      "id": "5d03fc15631048d19bedaf1f911568e8"
    }
  ],
  "tenants_links": [
    
  ]
}
```

#### 2、创建租户
请求类型： `POST`

请求URL: `/v1.0/admin/create/tenant`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| token |   String|  用户认证token|

POST请求参数（json类型）：

```json
{
    "tenant": {
        "name": "test01",
        "description": "A description ...",
        "enabled": true
    }
}
```

返回数据：

说明：返回创建的租户信息

```json
{
  "tenant": {
    "enabled": true,
    "description": "A description ...",
    "name": "test01",
    "id": "676d2619d151466e9d1da24b37a61e74"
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

#### 5、获取租户基本配额信息
请求类型： `GET`

请求URL: `/v1.0/admin/tenant/<tenant_id>/basic_quota`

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

#### 6、更新租户基本配额信息
请求类型： `POST`

请求URL: `/v1.0/admin/update/tenant/<tenant_id>/basic_quota`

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

#### 7、获取租户网络配额信息
请求类型： `GET`

请求URL: `/v1.0/admin/tenant/<tenant_id>/neutron_quota`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| tenant_id|   String|  租户id|
| token |   String|  用户认证token|


返回数据：

说明：返回租户网络配额信息

```json
{
    "quota":{
        "subnet":10,
        "network":10,
        "floatingip":50,
        "security_group_rule":100,
        "security_group":10,
        "router":10,
        "port":50
    }
}
```

#### 8、更新租户网络配额信息
请求类型： `POST`

请求URL: `/v1.0/admin/update/tenant/<tenant_id>/neutron_quota`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| tenant_id|   String|  租户id|
| token |   String|  用户认证token|

POST请求参数（json类型）：

```json
{
    "quota":{
        "subnet":10,
        "network":10,
        "floatingip":50,
        "security_group_rule":100,
        "security_group":10,
        "router":10,
        "port":50
    }
}
```

返回数据：

说明：返回租户网络配额信息

```json
{
    "quota":{
        "subnet":10,
        "network":10,
        "floatingip":50,
        "security_group_rule":100,
        "security_group":10,
        "router":10,
        "port":50
    }
}
```

