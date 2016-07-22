# Welcome to the heartbeatplus（TCP心跳检测工具库） wiki!
***
## 一、功能目标
1. 组成：客户端库和服务端工具
2. 功能：客户端通过心跳端口6969发送心跳包，服务端接收并反馈心跳应答。如果心跳超时（客户端指定时间内未收到应答），重新连接并设置心跳异常标志。
3. 目标：为需要保持长期可用的tcp连接，提供网络的状态信息。防止因拔网线、系统崩溃等故障导致无法检测的tcp假连接，进而丢失数据。特别是服务端只发送、客户端只接收的场景。

## 二、特点
1. 跨平台
2. 客户端以库的方式提供，调用接口简单
3. 心跳检测功能独立运行，由客户端应用自行处理心跳异常
4. 心跳服务器设置本机自备客户端，当所有心跳超时时，重启监听服务器
5. 心跳检测采用tcp协议。心跳异常标志可用于tcp、udp等各种协议。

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
#### 待续