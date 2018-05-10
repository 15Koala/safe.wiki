参考自 [EOSIO](https://github.com/EOSIO/eos/wiki/Local-Environment)

# 目录

* [概述](#overview)
* [获取代码](#gettingthecode)
* [构建工程](#build)
  - [自动构建脚本](#autorun)
  - [安装可执行程序](#install)

<h1 id="overview">概述</h1>

EOSIO包含一个重要组件，他们分别是：

* `nodeos`- 区块链服务端组件
* `cleos`- 区块链客户端，负责提供命令行工具、与服务端交互以及和钱包服务交互等功能
* `keosd`- 钱包服务组件

上面大致介绍了各个组件的基本含义，我们的重点在于编译EOS，以便为下一步JNI封装的SDK调用提供基础环境。

<h1 id="gettingthecode">获取代码<h1>

下载全部eos和子模块代码，将其克隆在eos目录下

``` 
git clone https://github.com/EOSIO/eos --recursive 
```

如果之前没用使用--recursive参数，或者是后续更新代码，可以用下面的命令更新

``` 
git submodule update --init --recursive 
```
<h1 id="build">构建工程</h1>

依赖包安装和代码编译链接只需要运行eosio_build.sh即可，构建完之后所有的库和执行程序会出现在`eos/build`目录下，可执行程序都在`eos/build/programs`目录下

<h2 id="autorun">自动构建脚本<h2>

脚本目前支持一下几个操作系统：

* Amazon 2017.09 版本或者更高
* Centos 7
* Fedora 25 版本或者更高 (推荐 Fedora 27)
* Mint 18
* Ubuntu 16.04 (推荐 Ubuntu 16.10)
* MacOS Darwin 10.12 版本或者更高 (推荐 MacOS 10.13.x)

硬件要求（适用于所有平台）

* 至少 8GB 内存容量剩余
* 至少 20GB 硬盘容量剩余

运行构建脚本

在eos目录下运行

```
cd eos
./eosio_build.sh
```

<h2 id="install">安装可执行程序</h2>

为了方便开发，我们将eos的几个重要组件安装在/usr/local 目录下，安装时可能需要root权限，所以我们在安装时带上sudo：

```
cd build
sudo make install
```
