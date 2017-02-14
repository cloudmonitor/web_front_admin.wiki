#### 获取所有云主机api
请求类型： `GET`

请求URL: `/v1.0/admin/all_instances`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| token|   string|  用户token|

返回数据：

说明：返回所有的云主机

```json
{
  "servers": [
    {
      "OS-EXT-STS:task_state": null,
      "addresses": {
        "test1": [
          {
            "OS-EXT-IPS-MAC:mac_addr": "fa:16:3e:9b:f1:c7",
            "version": 4,
            "addr": "10.0.1.5",
            "OS-EXT-IPS:type": "fixed"
          }
        ]
      },
      "links": [
        {
          "href": "http://controller:8774/v2/5d03fc15631048d19bedaf1f911568e8/servers/ca45d1b1-5ae9-4a65-8ecb-5ebcdb58e7a4",
          "rel": "self"
        },
        {
          "href": "http://controller:8774/5d03fc15631048d19bedaf1f911568e8/servers/ca45d1b1-5ae9-4a65-8ecb-5ebcdb58e7a4",
          "rel": "bookmark"
        }
      ],
      "image": {
        "id": "c9083954-2329-45ab-a391-d76393118c29",
        "links": [
          {
            "href": "http://controller:8774/5d03fc15631048d19bedaf1f911568e8/images/c9083954-2329-45ab-a391-d76393118c29",
            "rel": "bookmark"
          }
        ],
        "image_name": "centos_ftp"
      },
      "OS-EXT-STS:vm_state": "stopped",
      "OS-EXT-SRV-ATTR:instance_name": "instance-0000002c",
      "OS-SRV-USG:launched_at": "2017-01-12T01:37:39.000000",
      "flavor": {
        "id": "24b3bd5c-fe0d-4dba-ab4f-9a949df1af72",
        "links": [
          {
            "href": "http://controller:8774/5d03fc15631048d19bedaf1f911568e8/flavors/24b3bd5c-fe0d-4dba-ab4f-9a949df1af72",
            "rel": "bookmark"
          }
        ],
        "flavor_name": "micro-2"
      },
      "id": "ca45d1b1-5ae9-4a65-8ecb-5ebcdb58e7a4",
      "security_groups": [
        {
          "name": "default"
        }
      ],
      "user_id": "0177b5dfc1024ae1a380644c0601c239",
      "OS-DCF:diskConfig": "AUTO",
      "accessIPv4": "",
      "accessIPv6": "",
      "OS-EXT-STS:power_state": 4,
      "OS-EXT-AZ:availability_zone": "compute03",
      "config_drive": "",
      "status": "SHUTOFF",
      "updated": "2017-01-13T03:39:50Z",
      "hostId": "40832fa586a7b886a92ca97aee66138a20721fcce35ca2b35a3a276f",
      "OS-EXT-SRV-ATTR:host": "compute03",
      "OS-SRV-USG:terminated_at": null,
      "key_name": null,
      "interfaceAttachments": [
        {
          "port_state": "ACTIVE",
          "port_id": "12b2f190-5ad6-45ff-92c7-930f6890bdf7",
          "fixed_ips": [
            {
              "subnet_id": "7fcdcfee-83f7-4a48-9fbf-7852ded8cb6d",
              "ip_address": "10.0.1.5"
            }
          ],
          "net_id": "d1308464-297a-48da-98b9-bf4276c955cd",
          "mac_addr": "fa:16:3e:9b:f1:c7"
        }
      ],
      "OS-EXT-SRV-ATTR:hypervisor_hostname": "compute03",
      "name": "centos1",
      "created": "2017-01-12T01:37:16Z",
      "tenant_id": "c2c170d7fb79407db72f655fc02db56f",
      "os-extended-volumes:volumes_attached": [
        
      ],
      "metadata": {
        
      }
    }
  ]
}
```
#### 为虚拟主机创建快照api
请求类型： `POST`

请求URL: `/v1.0/admin/create_image/<server_id>`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| token|   string|  用户token|

POST请求包含的数据格式为以下

```json
{
    "createImage" : {
        "name" : "foo-image" #这个为快照名字
   }
}
```

返回数据：202的正常状态码

说明：为当前的虚拟主机创建快照

#### 获取虚拟机控制台URL的api
请求类型： `POST`

请求URL: `/v1.0/admin/get_vnc/<server_id>`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| token|   string|  用户token|

POST请求包含的数据格式为以下

```json
{
    "os-getVNCConsole": {
        "type": "novnc"
    }
}
```

返回数据：

```json
{"console": {"url": "http://controller:6080/vnc_auto.html?token=cd8fe0b5-8b4e-414b-bc83-bb9253f35032", "type": "novnc"}}
```

说明：返回数据中的url是控制台的url

#### 将虚拟机软重启和硬重启
请求类型： `POST`

请求URL: `/v1.0/admin/admin_reboot/<server_id>`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| token|   string|  用户token|

POST请求包含的数据格式为以下

```json
{
    "reboot" : {
        "type" : "HARD"  #该为硬重启
    }
}

{
    "reboot" : {
        "type" : "SOFT" # 软重启
    }
}
```

返回数据：202的正常状态码

说明：将虚拟主机硬、软重启

#### 根据虚拟机id将虚拟机进行终止
请求类型： `POST`

请求URL: `/v1.0/admin/admin_delete`

URL路径参数：

| 名称   |     字段类型 |    说明|
| :-------- | --------:| :------: |
| token|   string|  用户token|

POST请求包含的数据格式为以下

```json

{"servers_ids":["8a95521b-d649-4572-b4cc-c72e1104bcdf","7086c89d-239b-4a9d-b806-cb0d1ba02d69"]}
```

返回数据：
{"8a95521b-d649-4572-b4cc-c72e1104bcdf": 204, "7086c89d-239b-4a9d-b806-cb0d1ba02d69": 204}

说明：将虚拟主机进行终止