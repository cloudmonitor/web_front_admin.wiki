`请求URL：/abstract/<token_id>/<tenant_id>/<start_time>/<stop_time> `

参数信息：
`
 token_id:超级管理的ID
 tenant_id:超级管理员的租户ID
 start_time：监控的开始时间
 stop:监控的结束时间
`

功能：获取概要信息

请求方式：GET

返回值实例：
`

{

  "tenant_usages": [

    {
      "total_memory_mb_usage": 26624.0, #虚拟机内存大小（以MB为单位）乘以虚拟机存在的小时数，将每个虚拟机内存相加
      "total_vcpus_usage": 16.0,#虚拟机虚拟内核大小（以MB为单位）乘以虚拟机存在的小时数，将每个虚拟机内存相加
      "total_hours": 10.0, # 虚拟机存在时间之和
      "tenant_id": "fab30037b2d54be484520cd16722f63c", # 租户ID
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
`
