### 超级管理员登录API
请求类型： `POST`

请求URL: `v1.0/admin/login`

URL路径参数(包括`?detail=1`)：无


POST请求参数： 

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| username |   String|  用户名|
| password |   String|  密码|

返回数据：

说明：返回用户登录token

```json
{
  "access": {
    "token": {
      "issued_at": "2017-01-13T07:48:37.428184",
      "expires": "2017-01-13T08:48:37Z",
      "id": "e877e05d418d48acba0483e355e16a50",
      "tenant": {
        "description": "Admin Project",
        "enabled": true,
        "id": "5d03fc15631048d19bedaf1f911568e8",
        "name": "admin"
      },
      "audit_ids": [
        "PEaEuerfTQSt6zn3zEYJIQ"
      ]
    },
    "user": {
      "username": "admin",
      "roles_links": [
        
      ],
      "id": "bfbe4e2b9bc24f7dab77319d290ea134",
      "roles": [
        {
          "name": "admin"
        }
      ],
      "name": "admin"
    }
  }
}
```
```