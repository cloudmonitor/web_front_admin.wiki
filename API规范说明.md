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
{
"labId":"23343434", # 实验ID
"labName":"shiyan1", # 实验名字
"username":"user01", # 用户名字
"userId":"212122121", # 用户ID
"beginTime":"2017-3-31 11:22", # 开始时间
"durTime":"5",  # 实验总时间

"lines": [ # 拓扑图中的线
    {
      "srcDeviceId": "e480aa0e-c0a9-4f0d-a48c-54a0af62bdc6", # 两个连在线上的设备
      "dstDeviceId": "fcb26bf6-e8ec-400a-aff0-0e76b7894580",
      
    }
  ],
  "devices": [
    {
      "name": "wordpress-2",  # 设备名字
      "device_name": "server", # 设备类型
      "id": "6d3f6839-de41-45b7-9ad0-071809a48392" # 设备的ID
    }
  ]
}
```