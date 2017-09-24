# 如何成为见证人节点说明文档

本文档介绍了如何在公信链网络中成为一个见证人。这里需要注意的是成为见证人需要注册费用。

注意：以下费用均可以通过提案来修改.

## 流程简介

1. 创建一个钱包
2. 导入账户和资金
3. 将账户升级为终身会员\(2000GXC\)
4. 登记成为新的见证人\(1000GXC\)
5. 为新的见证人投票\(10GXC\)

### 运行公信宝的见证节点

进入gxb目录，启动公信宝见证节点witness\_node

```
./programs/witness_node/witness_node --data-dir=trusted_node \
--rpc-endpoint=127.0.0.1:28090 --p2p-endpoint=0.0.0.0:6789   \
--log-file &
```

可使用--help 来查看命令参数

其中--data-dir指定区块数据存储路径

--rpc-endpoint指定rpc服务地址和端口\(端口可修改\)，127.0.0.1限定本地访问rpc服务，若不限定本地访问，可指定0.0.0.0

--p2p-endpoint=0.0.0.0:6789 用于连接p2p网络，端口6789不可修改

--log-file 输出日志文件，若无此参数，日志输出到控制台

&表示程序后台运行

完全同步区块，大约需要10分钟。通过后台日志文件witness\_node\_data\_dir/logs/witness.log可查看区块同步进度，访问[公信宝区块浏览器](https://block.gxb.io/)查看最新区块。区块同步完成后，可以运行命令行钱包。

### 运行命令行钱包cli\_wallet

命令行钱包cli\_wallet连接witness\_node，调用witness通过28090提供的websocket服务。

```
./programs/cli_wallet/cli_wallet -s ws://127.0.0.1:28090 \
--enable-rpc-log -r 0.0.0.0:8091 --data-dir=trusted_node
```

若需要后台运行，可加 -d &

其中-s指定连接witness\_node

--enable-rpc-log输出rpc日志文件

-r指定rpc服务的地址和端口

在使用钱包之前，需要设置钱包密码并解锁\(注意：你设置的钱包密码，会显示在终端\)：

```
new >>> set_password <my_password>
locked >>> unlock <my_password>
unlocked >>>
```

电子钱包的创建完成

### 基本账户管理

将账户名称（所有者密钥）和包含密钥的余额导入钱包。

```
unlocked >>> import_key <accountname> <owner wif key> true
unlocked >>> import_balance <accountname> [<balance wif key>] true
[a transaction in json format]
unlocked >>> list_my_accounts
[{
"id": "1.2.15",
...
"name": <accountname>,
...
]
unlocked >>> list_account_balances <accountname>
XXXXXXX GXC
```

升级账户为终身会员（费用为2000GXC，&lt;asset\_symbol&gt;为资产符号，例如“GXC”、“GXS”）。

```
unlocked >>> upgrade_account <accountname> <asset_symbol> true
[a transaction in json format]
```

### 成为见证人

要成为见证人并能够生产区块，首先需要创建一个可以投票的见证人对象。

注意：如果要对需要投票的事件进行实验，请注意，维护周期间每天只能投票一次。

`get_dynamic_global_properties` 接口能获取下一个维护周期 （字段：next\_maintenance\_time），一旦下一个维护间隔过去，调用`get_global_properties` 接口，就可以看到的你的见证已被投票。

在开始之前，可以看到目前投票的见证人名单（默认是个见证人）：

```
unlocked >>> get_global_properties
...
  "active_witnesses": [
"1.6.0",
"1.6.1",
"1.6.2",
"1.6.3",
"1.6.4",
"1.6.5",
"1.6.6",
"1.6.7",
"1.6.8",
"1.6.9"
  ],
...
```

下面创建一个可以投票的见证对象：

```
unlocked >>> create_witness <accountname> "url-to-proposal" <asset_symbol> true
{
  "ref_block_num": 139,
  "ref_block_prefix": 3692461913,
  "relative_expiration": 3,
  "operations": [[
  21,{
    "fee": {
      "amount": 0,
      "asset_id": "1.3.0"
    },
    "witness_account": "1.2.16",
    "url": "url-to-proposal",
    "block_signing_key": "PUBLIC KEY",
    "initial_secret": "00000000000000000000000000000000000000000000000000000000"
  }
]
  ],
  "signatures": [
  "1f2ad5597af2ac4bf7a50f1eef2db49c9c0f7616718776624c2c09a2dd72a0c53a26e8c2bc928f783624c4632924330fc03f08345c8f40b9790efa2e4157184a37"
  ]
}
```

备注：“url-to-proposal” 可以为空，用于在区块中记录见证人。客户可以在显示证人名单时看到。

见证人注册完成，但是由于没有人投票，所以不能生产区块，这时的活跃见证人名单`get_global_properties`：

```
unlocked >>> get_global_properties
{
  "active_witnesses": [
"1.6.0",
"1.6.1",
"1.6.2",
"1.6.3",
"1.6.4",
"1.6.5",
"1.6.7",
"1.6.8",
"1.6.9"
  ],
  ...
```

由股东投票（10GXC）：

```
unlocked >>> vote_for_witness <accountname> <witness accountname> true true
[a transaction in json format]
```

等到下一个维护间隔，即生效。

使用见证人对象`get_witness`并注意两件事情。该`id`显示在`get_global_properties`接口中的活跃见证人中，我们将需要使用`witness_node`命令行来产生区块。我们还需要公布`signing_key`可以用来查找对应的私钥。

运行`dump_private_keys`它列出公钥私钥对来查找私钥。

警告：`dump_private_keys`将在终端上不加密地显示密钥，不要让别人窥视。

```
unlocked >>> get_witness <accountname>
{
  [...]
  "id": "1.6.10",
  "signing_key": "GPH7vQ7GmRSJfDHxKdBmWMeDMFENpmHWKn99J457BNApiX1T5TNM8",
  [...]
}
```

`id`和`signing_key`是两个重要的参数，通过这两个参数获得签名密钥的私钥：

```
unlocked >>> dump_private_keys
[[
  ...
  ],[
"GPH7vQ7GmRSJfDHxKdBmWMeDMFENpmHWKn99J457BNApiX1T5TNM8",
"5JGi7DM7J8fSTizZ4D9roNgd8dUc5pirUe9taxYCUUsnvQ4zCaQ"
  ]
]
```

现在需要开始运行，所以关闭钱包（ctrl-d），并关闭证人（ctrl-c），并再次运行见证人节点。

```
./programs/witness_node/witness_node --data-dir=trusted_node \ 
--rpc-endpoint=127.0.0.1:28090 --p2p-endpoint=0.0.0.0:6789 \
--log-file -w '"1.6.12"' \
--private-key '["GPH7vQ7GmRSJfDHxKdBmWMeDMFENpmHWKn99J457BNApiX1T5TNM8", \
"5JGi7DM7J8fSTizZ4D9roNgd8dUc5pirUe9taxYCUUsnvQ4zCaQ"]'
```

或者，也可以将下面这一行添加到config.ini中：

```
witness-id = "1.6.10"
private-key = ["GPH7vQ7GmRSJfDHxKdBmWMeDMFENpmHWKn99J457BNApiX1T5TNM8",\
"5JGi7DM7J8fSTizZ4D9roNgd8dUc5pirUe9taxYCUUsnvQ4zCaQ"]
```

现在可以看到运行界面中显示见证人签名的区块：

```
Witness 1.6.10 production slot has arrived; generating a block now...
Generated block #367 with timestamp 2017-08-05T20:46:30 at time 2017-08-05T20:46:30
```



