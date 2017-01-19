### 概览模块API
#### 获取超级管理员的概要信息
请求类型： `GET`

请求URL: `/v1.0/admin/abstract`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| token |   String|  超级管理员认证token|
| start_time |   String|  测量的开始时间2017-01-01 00:00:00.000000|
| end_time |   String|  测量的结束时间2017-01-02 00:00:00.000000|

返回数据：

说明：返回概要信息

```json
{

  "tenant_usages": [

    {
      "total_memory_mb_usage": 26624.0, #虚拟机内存大小（以MB为单位）乘以虚拟机存在的小时数，将每个虚拟机内存相加
      "total_vcpus_usage": 16.0,#虚拟机虚拟内核大小（以MB为单位）乘以虚拟机存在的小时数，将每个虚拟机内存相加
      "total_hours": 10.0, # 虚拟机存在时间之和
      "tenant_id": "fab30037b2d54be484520cd16722f63c", # 租户ID
      "tenant_name": "project01", # 租户名字
      "stop": "2017-01-13T02:00:00.000000", # 检测结束时间
      "memory_mb": 11264, #分配的内存大小 MB
      "start": "2017-01-13T00:00:00.000000", # 检测的开始时间
      "vcpus": 7, #分配的虚拟内核
      "local_gb": 110, #分配的硬盘
      "total_local_gb_usage": 260.0 #虚拟机虚拟内核大小（以MB为单位）乘以虚拟机存在的小时数，将每个虚拟机内存相加
    },
    {
      "total_memory_mb_usage": 18432.0,
      "total_vcpus_usage": 14.0,
      "total_hours": 14.0,
      "tenant_id": "c2c170d7fb79407db72f655fc02db56f",
      "stop": "2017-01-13T02:00:00.000000",
      "memory_mb": 6656,
      "start": "2017-01-13T00:00:00.000000",
      "vcpus": 5,
      "local_gb": 61,
      "total_local_gb_usage": 164.0
    }
  ],
  "num_info": [

    {
      "user_num": 8 #总的用户个数
    },
    {
      "physical_num": 3 #总的物理机
    },
    {
      "server_num": 9 #总的虚拟机个数
    },
    {
      "network_num": 5 #总的网络个数
    },
    {
      "subnet_num": 1 #总的子网个数
    }, 
    {
      "router_num": 1 #总的路由器个数
    }
  ]
}
```
