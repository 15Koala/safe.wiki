参考自 [EOSIO](https://github.com/EOSIO/eos/wiki/Local-Environment)

# 概述

EOSIO包含一个重要组件，他们分别是：

* `nodeos`- 区块链服务端组件
* `cleos`- 区块链客户端，负责提供命令行工具、与服务端交互以及和钱包服务交互等功能。
* `keosd`- 钱包服务组件

上面大致介绍了各个组件的基本含义，我们的重点在于编译EOS，以便为下一步JNI封装的SDK调用提供基础环境。