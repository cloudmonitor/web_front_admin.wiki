### 租户用户模块API
#### 1、获取所有租户API
请求类型： `GET`

请求URL: `/v1.0/admin/tenants`

URL路径参数：无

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
```