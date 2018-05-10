参考自 [EOSIO](https://github.com/EOSIO/eos/wiki/Local-Environment)

# 概述

EOSIO包含一个重要组件，他们分别是：

* `nodeos`- 区块链服务端组件
* `cleos`- 区块链客户端，负责提供命令行工具、与服务端交互以及和钱包服务交互等功能
* `keosd`- 钱包服务组件

上面大致介绍了各个组件的基本含义，我们的重点在于编译EOS，以便为下一步JNI封装的SDK调用提供基础环境。

# 获取代码

下载全部eos和子模块代码，将其克隆在eos目录下

``` 
git clone https://github.com/EOSIO/eos --recursive 
```

如果之前没用使用--recursive参数，或者是后续更新代码，可以用下面的命令更新

``` 
git submodule update --init --recursive 
```
# 构建工程

依赖包安装和代码编译链接只需要运行eosio_build.sh即可，构建完之后所有的库和执行程序会出现在`eos/build`目录下，可执行程序都在`eos/build/programs`目录下

## 自动构建脚本

脚本目前支持一下几个操作系统：

* Amazon 2017.09 and higher.
* Centos 7.
* Fedora 25 and higher (Fedora 27 recommended).
* Mint 18.
* Ubuntu 16.04 (Ubuntu 16.10 recommended).
* MacOS Darwin 10.12 and higher (MacOS 10.13.x recommended).

硬件要求（适用于所有平台）

* 8GB RAM free required
* 20GB Disk free required

运行构建脚本

在eos目录下运行

```
cd eos
./eosio_build.sh
```

## 安装可执行程序

为了方便开发，我们将eos的几个重要组件安装在/usr/local 目录下，安装时可能需要root权限，所以我们在安装时带上sudo：

```
cd build
sudo make install
```
