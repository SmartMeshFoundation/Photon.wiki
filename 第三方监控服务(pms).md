

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

* [第三方监控服务](#第三方监控服务)
	* [安装](#安装)
	* [怎么使用PMS](#怎么使用pms)
	* [环境准备](#环境准备)
	* [pms实例](#pms实例)
		* [正常情况下pms，没有作恶没有惩罚](#正常情况下pms没有作恶没有惩罚)
			* [1. Alice向Bob发起一笔交易](#1-alice向bob发起一笔交易)
			* [2. Bob查询需要向pms提交的委托信息](#2-bob查询需要向pms提交的委托信息)
			* [3. 查询委托节点在代收费节点处是否有足够的余额](#3-查询委托节点在代收费节点处是否有足够的余额)
			* [4. Bob向pms提交委托信息](#4-bob向pms提交委托信息)
			* [5. Bob离线](#5-bob离线)
			* [6. Alice关闭通道](#6-alice关闭通道)
			* [7. pms等待通道一半的`settletime`后，代替委托方更新余额证明](#7-pms等待通道一半的settletime后代替委托方更新余额证明)
			* [8.结算通道](#8结算通道)
		* [带有惩罚机制的委托](#带有惩罚机制的委托)
			* [1. Alice和Bob通道内有一个作废了的锁，Alice想pms提交包含惩罚的余额证明](#1-alice和bob通道内有一个作废了的锁alice想pms提交包含惩罚的余额证明)
			* [2. 解锁放弃了的锁，窃取通道资产](#2-解锁放弃了的锁窃取通道资产)
			* [3. pms提交包含惩罚的余额证明](#3-pms提交包含惩罚的余额证明)

<!-- /code_chunk_output -->

# 第三方监控服务
第三方监控服务(SM)，主要是用于移动节点网络不稳定的情况下，可以委托第三方提交`balance_proof`及时更新，确保自己资金安全，当对方节点的作恶的情况下，还能`Punish`对方。

## 安装

```sh
git clone https://github.com/SmartMeshFoundation/Photon-Monitoring.git
cd cmd/photonmonitoring
go install
```
可以通过以下脚本运行服务

```sh
photonmonitoring --datadir=.photonmonitoring --eth-rpc-endpoint ws://192.168.124.13:28546--address="0x292650fee408320D888e06ed89D938294Ea42f99" --keystore-path=/Users/bai/privnet3/keystore  --registry-contract-address 0x7B319fB135811caeED9969E6a97544f74E312A65  --password-file 123 --verbosity 5  --debug   --smt 0x40db17463AD4A00cc824a37d851725aC7eA4E0B6
```
参数:
- `datadir` 本地数据储存路径
- `eth-rpc-endpoint` 全节点(主网/测试网已经上线) 
- `address` 第三方服务地址
- `keystore-path` 私钥路径
- `registry-contract-address` 合约地址(主网/测试网已经上线)
- `password-file` 私钥密码
- `smt` token

### 服务地址
- Spectrum 主网 http://transport01.smartmesh.cn:7003
- Spectrum 测试网 http://transport01.smartmesh.cn:7004

## 怎么使用PMS

下面我们通过一个实例来说明怎么使用pms

## 环境准备
一个完整的pms实例至少需要四个节点

节点描述|节点地址
--|--
pms节点|0x6b9e4d89ee3828e7a477ea9aa7b62810260e27e9
代理收费节点|0x69c5621db8093ee9a26cc2e253f929316e6e5b92
通道方`alice`|0x31ddac67e610c22d19e887fb1937bee3079b56cd
通道方`Bob`|0xf0f6e53d6bbb9debf35da6531ec9f1141cd549d5

**启动pms节点**
通过脚本启动pms节点
```sh
photonmonitoring  --datadir=.photonmonitoring --eth-rpc-endpoint ws://192.168.124.13:28546--address="0x6b9e4d89ee3828e7a477ea9aa7b62810260e27e9" --keystore-path ~/.ethereum/keystore --registry-contract-address 0x4dc3388E72e45E99061Ec4Fe17Db2ebfe3B4341f  --password-file /home/niexin/niexin/data.txt  --smt  0xc0dfdD7821c762eF38F86225BD45ff4e912fFA20
echo "quit ok"
```
*pms默认监听端口 : 6000*  

**启动代理收费节点**
```sh
echo run photon...
photon --datadir=.photon --api-address=0.0.0.0:5001 --listen-address=127.0.0.1:40011 --address="0x69c5621db8093ee9a26cc2e253f929316e6e5b92" --keystore-path ~/.ethereum/keystore --registry-contract-address 0x4dc3388E72e45E99061Ec4Fe17Db2ebfe3B4341f  --password-file 123  --eth-rpc-endpoint ws://192.168.124.13:28546  --ignore-mediatednode-request   
echo "quit ok"
```
*`ignore-mediatednode-request` 参数必须加上，避免作为中间节点收费*  

**启动通道双方节点:**
**Alice:**
```sh
echo privnet
echo run photon...
photon --datadir=.photon --api-address=0.0.0.0:5002 --listen-address=127.0.0.1:40002 --address="0x31ddac67e610c22d19e887fb1937bee3079b56cd" --keystore-path ~/.ethereum/keystore --registry-contract-address 0x4dc3388E72e45E99061Ec4Fe17Db2ebfe3B4341f --password-file 123  --eth-rpc-endpoint ws://192.168.124.13:28546  
echo "quit ok"
```
**Bob:**
```sh
echo privnet
echo run photon...
photon --datadir=.photon --api-address=0.0.0.0:5003 --listen-address=127.0.0.1:40003 --address="0xf0f6e53d6bbb9debf35da6531ec9f1141cd549d5" --keystore-path ~/.ethereum/keystore  --registry-contract-address 0x4dc3388E72e45E99061Ec4Fe17Db2ebfe3B4341f --password-file 123  --eth-rpc-endpoint ws://192.168.124.13:28546 
echo "quit ok"
```
到目前为止你已经做好了所有准备工作，让我一起来看pms是怎么工作的

## pms实例

**场景:**
`Alice`和`Bob`之间有一个支付通道，但有些特殊的原因，在接下来的几天里，`Bob`会离线处于无网状态。当`Bob`离线期间，如果`Alice`关闭了他们之间的通道，那么`Bob`如何及时更新`balance_proof`从而确保自身的资产安全？

这正是pms需要做的事情。

当`Bob`预计未来将会离线，他可以选择通过委托第三方服务来更新`balance_proof`，一旦`Bob`离线后，pms监控到通道对方`Alice`关闭通道，那么pms就会代替`Bob`更新提交`balance_proof`,从而确保`Bob`通道内的自己安全。

还有其它情况，例如通道一方企图作恶欺诈另一方通道里面的资金，比如欺诈方企图解锁他已经声明放弃了的锁，那么pms会通过`punish`功能来惩罚作恶的节点，作恶节点通道内的所有资产全部转移到对方节点。

### 正常情况下pms，没有作恶没有惩罚

#### 1. Alice向Bob发起一笔交易
接口：
`POST  /api/<version>/transfer/<token_address>/target_address`
例子：
`POST http://127.0.0.1:5002/api/1/transfers/0xc0dfdD7821c762eF38F86225BD45ff4e912fFA20/0x31DdaC67e610c22d19E887fB1937BEE3079B56Cd` 

参数：
```json
{
    "amount":200,
    "fee":0,
    "is_direct":false
}
```

#### 2. Bob查询需要向pms提交的委托信息
接口：
`GET: /api/<version>/thirdparty/<channel_address>/<thirdparty_address>` 

`func (a *API) ChannelFor3rdParty(channelIdentifier, thirdPartyAddress string) (result string)`

例子：  
`GET http://127.0.0.1:5003/api/1/thirdparty/0x2f6418b01422de6cc84fd52e4378fc4449436aeadf69dd543e79e87ee38b6dc8/0x6B9E4D89EE3828e7a477eA9AA7B62810260e27E9`  

返回：  
```json
{
    "channel_identifier": "0x2f6418b01422de6cc84fd52e4378fc4449436aeadf69dd543e79e87ee38b6dc8",
    "open_block_number": 4392735,
    "token_address": "0x445b92d89e21bea3510597a12fefa037718017c1",
    "partner_address": "0x31ddac67e610c22d19e887fb1937bee3079b56cd",
    "update_transfer": {
        "nonce": 2,
        "transfer_amount": 200,
        "locksroot": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "extra_hash": "0xb07638a54d4cbbec93d687d840f13c472df2addae79944dfa00aa2b66ec29b1c",
        "closing_signature": "vwA2lAU414nPajnk5s7dXS/8LHzgCXZ/gVt3lbrzbOhbLkbwcmEW3XtZAjN0qqNYOC8F2opBu7N05FLckrQ5kRw=",
        "non_closing_signature": "aJeOYwRShmkXUBdVTUEKoi5HKKElxn3NfcM8zCRGPcdYJPMv/u+tz9gS3vkb6ypGyvfn1yzKOU1vax3C5/vGMRw="
    },
    "unlocks": null,
    "punishes": null
}
```

#### 3. 查询委托节点在代收费节点处是否有足够的余额
接口：  
`GET /fee/<delegater_address>`  

例子： 
`http://127.0.0.1:6000/fee/0xf0f6E53d6bbB9Debf35Da6531eC9f1141cd549d5`  

返回： 
```json
{
    "Available": 0,
    "NeedSmt": 0
}
```
- `Available` - 可用余额
-  `NeedSmt` - 需要支付的金额

如果在代收费节点处没有足够的余额，需要进行photon转账，向代收费节点处存一点钱，实例中`Bob`向代收费节点转账`20token`。

例子： 
`POST http://127.0.0.1:5003/api/1/transfers/0xc0dfdD7821c762eF38F86225BD45ff4e912fFA20/0x69C5621db8093ee9a26cc2e253f929316E6E5b92` 

参数： 

```json
{
    "amount":20,
    "fee":0,
    "is_direct":false
}
```
再次查询`Bob`在代收费节点处是否有足够余额，可用余额就会变成`20`

```json
{
    "Available": 20,
    "NeedSmt": 0
}
```
#### 4. Bob向pms提交委托信息
接口：  
`POST: /delegate/<delegater_address>`  

例子：  
`http://127.0.0.1:6000/delegate/0xf0f6E53d6bbB9Debf35Da6531eC9f1141cd549d5`  

参数：

```json
{
    "channel_identifier": "0x2f6418b01422de6cc84fd52e4378fc4449436aeadf69dd543e79e87ee38b6dc8",
    "open_block_number": 4392735,
    "token_address": "0x445b92d89e21bea3510597a12fefa037718017c1",
    "partner_address": "0x31ddac67e610c22d19e887fb1937bee3079b56cd",
    "update_transfer": {
        "nonce": 2,
        "transfer_amount": 200,
        "locksroot": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "extra_hash": "0xb07638a54d4cbbec93d687d840f13c472df2addae79944dfa00aa2b66ec29b1c",
        "closing_signature": "vwA2lAU414nPajnk5s7dXS/8LHzgCXZ/gVt3lbrzbOhbLkbwcmEW3XtZAjN0qqNYOC8F2opBu7N05FLckrQ5kRw=",
        "non_closing_signature": "aJeOYwRShmkXUBdVTUEKoi5HKKElxn3NfcM8zCRGPcdYJPMv/u+tz9gS3vkb6ypGyvfn1yzKOU1vax3C5/vGMRw="
    },
    "unlocks": null,
    "punishes": null,
    "secrets":[
    {
  "secret":"",0x95bc4df4eb9c04c374138083f6bdc2a037fc04922984c7500e1fff4b1e90ed8d
  "register_block":3501127
  }
]
}
```
返回： 

```json
{
    "Status": 3,
    "Error": ""
}
```
- `status = 1 ` - 委托失败   
- `status = 2 ` - 委托成功，但是收费节点处余额不足   
- `status = 3` - 委托成功，收费节点处余额充足

#### 5. Bob离线
Bob与互联网断开，处于离线状态。如果Bob通过pms进行了委托，那么Bob在通道结算前必须处于离线状态，否则当Alice关闭通道时，BOb会自己主动更新余额证明。pms就不会提供有效的余额证明了

#### 6. Alice关闭通道
在Bob离线后，Alice关闭通道

#### 7. pms等待通道一半的`settletime`后，代替委托方更新余额证明

当委托方离线后，通道对方关闭通道，pms会代替委托方更新余额证明，确保委托方通道内资产安全，我们可以通过接口查询委托状态

接口： 
`GET /tx/<delegater_address>/<channel_address>` 

例子： 
`GET http://127.0.0.1:6000/tx/0xf0f6E53d6bbB9Debf35Da6531eC9f1141cd549d5/0x2f6418b01422de6cc84fd52e4378fc4449436aeadf69dd543e79e87ee38b6dc8`  

返回： 

```json
{
    "Status": 3,
    "Error": "",
    "Delegate": {
        "Key": "L2QYsBQi3mzIT9UuQ3j8RElDaurfad1UPnnofuOLbcjw9uU9a7ud6/NdplMeyfEUHNVJ1Q==",
        "Address": "0xf0f6e53d6bbb9debf35da6531ec9f1141cd549d5",
        "PartnerAddress": "0x31ddac67e610c22d19e887fb1937bee3079b56cd",
        "ChannelIdentifier": "L2QYsBQi3mzIT9UuQ3j8RElDaurfad1UPnnofuOLbcg=",
        "OpenBlockNumber": 4392735,
        "SettleBlockNumber": 0,
        "TokenAddress": "0x445b92d89e21bea3510597a12fefa037718017c1",
        "Time": "2018-09-20T16:42:40.411800993+08:00",
        "TxTime": "0001-01-01T00:00:00Z",
        "TxBlockNumber": 0,
        "MinBlockNumber": 0,
        "MaxBlockNumber": 0,
        "Status": 0,
        "Error": "",
        "Content": {
            "channel_identifier": "0x2f6418b01422de6cc84fd52e4378fc4449436aeadf69dd543e79e87ee38b6dc8",
            "open_block_number": 4392735,
            "token_address": "0x445b92d89e21bea3510597a12fefa037718017c1",
            "partner_address": "0x31ddac67e610c22d19e887fb1937bee3079b56cd",
            "update_transfer": {
                "nonce": 2,
                "transfer_amount": 200,
                "locksroot": "0x0000000000000000000000000000000000000000000000000000000000000000",
                "extra_hash": "0xb07638a54d4cbbec93d687d840f13c472df2addae79944dfa00aa2b66ec29b1c",
                "closing_signature": "vwA2lAU414nPajnk5s7dXS/8LHzgCXZ/gVt3lbrzbOhbLkbwcmEW3XtZAjN0qqNYOC8F2opBu7N05FLckrQ5kRw=",
                "non_closing_signature": "aJeOYwRShmkXUBdVTUEKoi5HKKElxn3NfcM8zCRGPcdYJPMv/u+tz9gS3vkb6ypGyvfn1yzKOU1vax3C5/vGMRw=",
                "TxStatus": 0,
                "TxError": "",
                "TxHash": "0x0000000000000000000000000000000000000000000000000000000000000000"
            },
            "unlocks": null,
            "punishes": null,
            "secrets":[
           {
        "secret":"",0x95bc4df4eb9c04c374138083f6bdc2a037fc04922984c7500e1fff4b1e90ed8d
        "register_block":3501127
           }
]
        }
    }
}
```

说明：最新版本增加委托注册功能，节点会在每次交易后将拥有的所有secret委托给PMS，防止下线时secret过期导致部分拥有secret的中转交易无法解锁。

#### 8.结算通道
通道结算后，Bob上线后可以去链上查看资产是否正确

### 带有惩罚机制的委托

pms提供了惩罚机制，为了防止通道内节点作恶，比如当节点一方离线后，通道另一方企图通过解锁作废的锁，来盗取通道资产。

**场景：**

Alice和Bob通道内有一个Bob声明放弃了的锁。Alice离线，并且提交了包含`punish`的余额证明。一旦Alcie离线后，Bob去解锁他已经申明放弃了的锁，窃取Alice通道内资产。由于alice在离线前已经向pms提交了包含`punish`的余额证明，那么Bob将会受到惩罚，通道内的所有资产都会转移到Alice名下。


#### 1. Alice和Bob通道内有一个作废了的锁，Alice想pms提交包含惩罚的余额证明

参数：  

```json
{
    "channel_identifier": "0x2f6418b01422de6cc84fd52e4378fc4449436aeadf69dd543e79e87ee38b6dc8",
    "open_block_number": 4399083,
    "token_address": "0x445b92d89e21bea3510597a12fefa037718017c1",
    "partner_address": "0xf0f6e53d6bbb9debf35da6531ec9f1141cd549d5",
    "update_transfer": {
        "nonce": 0,
        "transfer_amount": null,
        "locksroot": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "extra_hash": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "closing_signature": null,
        "non_closing_signature": null
    },
    "unlocks": null,
    "punishes": [
        {
            "lock_hash": "0x948443120c7e0c16dac5a0f1df1b3a37c9f19746dd6aca3ad4c28ec201be02c2",
            "additional_hash": "0x6518299834b647647ad4b57dc25ec8bd97b8c3ddd17017c8685065f98b3c0331",
            "signature": "6EemZ91/zqNF7s0wWfgGiPcbm69jOBhmHxfuJ3AQl1wb/NEa7XVrh/o+BDedTBnyA7cubQhssEJ4nHUUE58pMBs="
        }
    ]
}
```

#### 2. 解锁放弃了的锁，窃取通道资产

当Alice离线后，Bob解锁作废了的锁，窃取通道资产

#### 3. pms提交包含惩罚的余额证明

当Bob企图解锁作废的锁，并关闭通道后，pms会向链上提交包含惩罚的余额证明，能够证明锁是已经作废的(是bob声明放弃了的，拥有bob自己的签名)，那么Bob将会受到惩罚，bob通道内的所有资产的都会转移到Alice名下。
 说明： 惩罚不是发生在unlock时候，我们在settletimeout之后专门预留了257块的时间作为惩罚判定期，可以在事件查看中看到惩罚信息。也可以在通道settle之后，到链上验证是否惩罚成功。
