# Welcome to the heartbeatplus（TCP心跳检测工具库） wiki!
***
## 一、功能目标
1. 组成：客户端库和服务端工具
2. 功能：服务端通过心跳端口6969发送心跳包，客户端接收并反馈心跳应答。如果心跳超时（客户端指定时间内未收到心跳包），设置心跳异常标志。
3. 目标：为需要保持长期可用的tcp连接，提供网络的状态信息。防止因拔网线、系统崩溃等故障导致无法检测的tcp假连接，进而丢失数据。特别是服务端只发送、客户端只接收的场景。

## 二、特点
1. 跨平台
2. 客户端以库的方式提供，调用接口简单
3. 心跳检测功能独立运行，由客户端应用自行处理心跳异常
4. 心跳检测采用tcp协议。心跳异常标志可用于tcp、udp等各种协议。

## 三、客户端库调用方式
1. 初始化设置服务器地址、端口（缺省6969）、心跳间隔（缺省5秒）
2. 启动心跳库
3. 接收过程中，检测心跳异常标志
4. 如果心跳异常为True，则复位为False，同时：
	* 超过15秒（可设置）无数据，则重启主连接
	* 15秒内有数据，认为是网络忙导致的误报，不处理

## 四、参考
* [250bpm: TCP and heartbeats](http://250bpm.com/blog:22)
> In short, although designers of the Internet cleverly split the network layer (IP) from transport layer (TCP/UDP) to allow different transports for users with different QoS requirements, in reality — propelled by actions of multitude of a-bit-less-clever developers — the Internet stack have gradually fossilised, until, by now, there is no realistic chance of any new L4 protocol gaining considerable traction.

这篇文章告诉我们，在tcp上搭建心跳检测协议是一个糟糕的主意；而早在十三年前就新设计出了一个非常好的包含心跳检测在内的协议SCTP，但SCTP却永远不可能战胜占据统治地位的TCP/UDP和HTTP了。

## 五、架构设计
### 1、首先面对的问题就是，项目必须基于一个跨平台的网络库
#### 要求：
	* 跨平台
	* 轻量级，最好没有乱七八糟的依赖库
	* 名声好，值得信赖
	* 易于使用

#### 候选：
	* ZeroMq
	* RabbitMq
	* boost.asio
	* 其他或重量级、或轻量级的库

#### 为什么是nanomsg？
######显然，ZeroMq已经为作者带来足够的光环，而nanomsg是ZeroMq的c语言版，定位仅仅是msg，不是mq。对本项目而言，msg足矣。何况ZeroMq本身已经保证了断线重连等各种功能，与本项目不符。
[nanomsg github](https://github.com/nanomsg/nanomsg)

### 2、项目组织
#### 学习nanomsg这种优秀的开源项目的目录组织

### 3、nanomsg在windows下的使用
#### 安装：
	* 下载nanomsg-1.0.0.zip，解压缩到nanomsg-1.0.0目录
	* 下载安装cmake
	* 在nanomsg-1.0.0目录下，建立project子目录
	* 打开cmd控制台，cd进入project子目录，执行命令
              `cmake -G "Visual Studio 10" ..`
	* 从vs2010中打开project子目录下的nanomsg.sln，能够ALL_BUILD成功即可
#### 配置：
	* 为了程序安装方便，跨windows平台使用，采用ReleaseStatic方式发布nanomsgs.lib库；
	* 打开nanomsg项目属性，增加ReleaseStatic配置，从Release拷贝配置信息；
	* 设置目标文件为nanomsgs，扩展名.lib
	* 配置类型：静态库(.lib)，MFC使用标准Windows库
	* 编译查看成功生成nanomsgs.lib即可
#### 静态库的使用：
	* 新建c++空项目，增加一个cpp文件；
	* 打开项目属性页，选择Release配置
        * VC++目录中，包含目录增加nanomsg的src目录；
        * 确保你能引用到nanomsgs.lib；
	* c/c++的预处理器，预处理定义增加：
              `WIN32;_WINDOWS;NN_HAVE_WINDOWS;_CRT_SECURE_NO_WARNINGS;_WIN32_WINNT=0x0600;NN_HAVE_CONDVAR=1;NN_USE_WINSOCK;NN_STATIC_LIB;CMAKE_INTDIR="Debug";nanomsg_EXPORTS`
        * 链接器的输入中，增加`Mswsock.lib;ws2_32.lib;nanomsgs.lib`
        * 编译查看成功生成yqdsurvey.exe即可

## 六、yqdsurvey的使用
### 1、服务端
       `yqdsurvey server tcp://192.168.1.10:6969`
### 2、客户端
       `yqdsurvey client tcp://192.168.1.10:6969` client1`