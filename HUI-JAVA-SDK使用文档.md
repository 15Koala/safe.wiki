
***
### 背景 

&emsp;&emsp;区块链被认为是一种信任机器，是继互联网之后的又一个颠覆式创新。目前公链技术仍处于早期阶段，源于对共识效率的要求，达到商用级别或工业级要求的公链技术基本是以DPOS、DAG为共识机制的公链。然而目前较好的选型基本都是由C、C++编写，现有网联网生态产品所用组件语言分布各异，尤其是在大数据领域，java、Python占有一席之地，所以需要支持多种语言的SDK来适配，降低使用门槛，供不同领域的区块链开发者学习使用。

### 目标

&emsp;&emsp;主链是基于EOS DWAN3.0搭建的私有链网络，交互协议与EOS一致，SAFE-JAVA-SDK使用jni技术封装了钱包核心Native接口，实现了一个轻量化的java钱包，可以让应用无需依赖keosd服务发起交易（并对交易签名）请求。开发者也可以使用基础native接口开发属于自己的钱包应用、代理客户端等。

### 下载SDK

下载并编译代码：[SDK代码地址](https://github.com/15Koala/safe/tree/master/safe-sdks)

### 示例

``` //定义一个http客户端
``` ChainClient chainClient = new ChainClient( "ip of your node", port );`
`//定义一个简单钱包对象`
`Wallet wallet = new SimpleWallet();`
`//导入私钥到钱包`
`wallet.importKey("5KQwrPbwdL6PhXujxW37FSSQZ1JiwsST4cqQzDeyXtP79zkvFD3");`
`//初始化一个账户对象，第一个参数为账户名称`
`AcountClient ac = new AcountClient("afc", wallet, chainClient);`
`//转账给eosio账户100个AFC币`
`ac.issueAFC("eosio", 100, "airdrop")`
