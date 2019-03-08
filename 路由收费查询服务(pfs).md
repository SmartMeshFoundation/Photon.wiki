# 路由查询服务

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

* [路由查询服务](#路由查询服务)
	* [安装](#安装)
	* [公共接口](#公共接口)
		* [GET /api/1/pfs/*(channel_identifier)*](#get-api1pfschannel_identifier)
		* [PUT /pfs/1/*(peer_address)*/balance](#put-pfs1peer_addressbalance)
		* [GET /pfs/1/account_rate/*(peer_address)*](#get-pfs1account_ratepeer_address)
		* [GET /pfs/1/token_rate/*(token_address)*/*(peer_address)*](#get-pfs1token_ratetoken_addresspeer_address)
		* [GET /pfs/1/channel_rate/*(channel_identifier)*/*(peer_address)*](#get-pfs1channel_ratechannel_identifierpeer_address)
		* [POST /pfs/1/paths](#post-pfs1paths)

<!-- /code_chunk_output -->

一种集中式的路由查询服务，为光子网络提供最低费率路径。

## 安装
```sh
git clone https://github.com/SmartMeshFoundation/Photon-Path-Finder.git

cd /cmd/photon-pathfinding-service
go install
```
启动服务
```sh
photon-pathfinding-service  --eth-rpc-endpoint ws://192.168.124.13:28546 --registry-contract-address  0x3400aa968662Cfb6f7ea911Cd18254350e0C3d21  --port  9001  --verbosity 5
```
参数: 

- `eth-rpc-endpoint` 全节点
- `registry-contract-address` 合约地址
- `port` 端口

在使用pfs服务的时候，photon 启动必须加上：
- `fee` 收费
- `pfs` pfs服务地址
### 缺省地址
- Spectrum 主网 http://transport01.smartmesh.cn:7000
- Spectrum 测试网 http://transport01.smartmesh.cn:7001
## 公共接口

###   GET /api/1/pfs/*(channel_identifier)*
这个接口是photon 为pfs提供的查询余额证明接口

`GET http://127.0.0.1:5001/api/1/pfs/0x622924d11071238ac70c39b508c37216d1a392097a80b26f5299a8d8f4bc0b7a`

返回： 

```json
{
    "balance_proof": {
        "nonce": 4,
        "transfer_amount": 100,
        "locks_root": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "channel_identifier": "0x622924d11071238ac70c39b508c37216d1a392097a80b26f5299a8d8f4bc0b7a",
        "open_block_number": 7218036,
        "addition_hash": "0x158661e64ada377ec4164f91426b5c93dec9d90b9ded2944d9a82c55ec292022",
        "signature": "rupUzBuIRtUj2dEbvjMlUX7gm+6P1ZMOSHD+KMHTZegDtPLUK53XhaxXhvpcXgH48nmgCgkFmyBThaTzgPEalxw="
    },
    "balance_signature": "ADLsvd1iaRzfihYZkZeyNdjf3Grh6auZK/6vNQms95FWh7zKaiT6Rtzl39LVubRpQMPrlei5SEqfFsDWlfxUGhs=",
    "lock_amount": 0
}
```

###  PUT /pfs/1/*(peer_address)*/balance 
pfs更新余额证明

`PUT http://127.0.0.1:9001/pfs/1/0x10b256b3C83904D524210958FA4E7F9cAFFB76c6/balance`

参数：  

```json
{
    "balance_proof": {
        "nonce": 4,
        "transfer_amount": 100,
        "locks_root": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "channel_identifier": "0x622924d11071238ac70c39b508c37216d1a392097a80b26f5299a8d8f4bc0b7a",
        "open_block_number": 7218036,
        "addition_hash": "0x158661e64ada377ec4164f91426b5c93dec9d90b9ded2944d9a82c55ec292022",
        "signature": "rupUzBuIRtUj2dEbvjMlUX7gm+6P1ZMOSHD+KMHTZegDtPLUK53XhaxXhvpcXgH48nmgCgkFmyBThaTzgPEalxw="
    },
    "balance_signature": "ADLsvd1iaRzfihYZkZeyNdjf3Grh6auZK/6vNQms95FWh7zKaiT6Rtzl39LVubRpQMPrlei5SEqfFsDWlfxUGhs=",
    "lock_amount": 0
}	
```
返回： 

**200 OK**

###  GET /pfs/1/account_rate/*(peer_address)*

查询节点(`account`)收费费率

`GET http://127.0.0.1:9001/pfs/1/account_rate/0x6d946D646879d31a45bCE89a68B24cab165E9A2A`

返回：

```json
{
    "fee_policy": 2,
    "fee_constant": 5,
    "fee_percent": 10000
}
```

### GET /pfs/1/token_rate/*(token_address)*/*(peer_address)*

查询节点在某种`token`下的收费费率

`GET http://127.0.0.1:9001/pfs/1/token_rate/0x83073FCD20b9D31C6c6B3aAE1dEE0a539458d0c5/0x6d946D646879d31a45bCE89a68B24cab165E9A2A`

返回：

```json
{
    "fee_policy": 2,
    "fee_constant": 5,
    "fee_percent": 10000
}
```
### GET /pfs/1/channel_rate/*(channel_identifier)*/*(peer_address)*  

查询节点在某个通道`channel`下的收费

`GET http://127.0.0.1:9001/pfs/1/channel_rate/0x24bab913507cc9fcaa2c1efc4966ab35246448f19a7f0d44db21b8b3601db654/0x6d946D646879d31a45bCE89a68B24cab165E9A2A`

返回：  

```json
{
    "fee_policy": 2,
    "fee_constant": 7,
    "fee_percent": 10000
}
```
### POST /pfs/1/paths
查询最低收费路径,返回所有最低费用路径

`POST http://127.0.0.1:9001/pfs/1/paths`

参数： 

```json
{
	"peer_from":"0x201B20123b3C489b47Fde27ce5b451a0fA55FD60",
	"peer_to":"0x0D0EFCcda4f079C0dD1B728297A43eE54d7170Cd",
	"token_address":"0x37346b78de60f4F5C6f6dF6f0d2b4C0425087a06",
	"send_amount":20000
}
```

返回： 

```json
[
    {
        "path_id": 0,
        "path_hop": 2,
        "fee": 4,
        "result": [
            "0x10b256b3c83904d524210958fa4e7f9caffb76c6",
            "0x151e62a787d0d8d9effac182eae06c559d1b68c2"
        ]
    },
    {
        "path_id": 1,
        "path_hop": 2,
        "fee": 4,
        "result": [
            "0x10b256b3c83904d524210958fa4e7f9caffb76c6",
            "0xce92bddda9de3806e4f4b55f47d20ea82973f2d7"
        ]
    }
]
```

*tips:*

- fee_constant  固定收费费用
- fee_percent  比例收费费率 


 其中`fee_constant`为固定费率,比如5代表手续费固定部分为5个token,设置为0即不收费
 `fee_percent`为比例费率,计算方式为 交易金额/fee_percent,比如交易金额50000,fee_percent=10000,那么手续费比例部分=50000/10000=5,设置为0即不收费
 总收费费用=固定收费+比例收费

 一个节点有三种收费方式：
- account_fee 节点收费
- token_fee  节点在某种token上收费
- channel_fee  节点在某个通道收费
 三种收费方式的优先级是：`channel_fee`>`token_fee`>`account_fee`
