# 如何配置VPN，在安卓手机，通过NekoBox上实现双层代理？

部分安卓设备的伙伴要为设备配置全局代理，且使用场景较为多样，这时可以使用NekoBox。由于市面上购买的许多 Socks5 代理 IP  无法在中国大陆直接访问，您需要先准备好自己的梯子节点，再通过NekoBox配置双层代理，将 Socks5 代理流量经梯子节点转发出去。

安卓手机链接ip工具：NekoBox

NekoBox下载地址：[https://github.com/Matsuridayo/NekoBoxForAndroid/releases](https://github.com/Matsuridayo/NekoBoxForAndroid/releases)

## 1. 如何配置NekoBox

### 1.1. 打开NekoBox导入咱们的中转节点

节点参考云梯：[https://my.ytjscloud.com/auth/login](https://my.ytjscloud.com/auth/login)

<p align="center">
  <img src="/assets-4/图片29.png" alt="打开NekoBox导入咱们的中转节点" width="80%">
</p>

### 1.2 导入中转节点

先去页面保存这个链接，点击右上角加号，选择从剪切板导入，会出现一个弹窗，点击是即可成功导入NekoBox

<p align="center">
  <img src="/assets-4/图片30.png" alt="导入中转节点" width="80%">
</p>

<p align="center">
  <img src="/assets-4/图片31.png" alt="导入成功截图" width="80%">
</p>

### 1.3 点击左上角回到配置页面添加自己购买的ip，点击右上角加号，手动输入选择ip支持的协议如socks5，名称也可以自定义

很多ip商直接给出的格式是XXX.XXX.XX.XXX:XXXX:XXXXXXXX:XXXXXXXXXXX很多小伙伴就不知道那部分信息是该填写哪里了最简单的就是按照冒拆分，第一个冒号前为服务器，第二个冒号前为端口第三个冒号前为用户名，剩下的就是密码了

<p align="center">
  <img src="/assets-4/图片32.png" alt="添加购买的ip" width="80%">
</p>

### 1.4 进行链式代理操作

右上角加号添加---手动输入---滑动到最下方找到链式代理，添加服务器配置【顺序固定梯子-购买ip】

<p align="center">
  <img src="/assets-4/图片33.png" alt="进行链式代理操作" width="80%">
</p>

<p align="center">
  <img src="/assets-4/图片34.png" alt="链式代理配置成功" width="80%">
</p>

### 1.5 选中链式代理并启动，判断是否为使用的ip

<p align="center">
  <img src="/assets-4/图片35.png" alt="选中链式代理并启动" width="80%">
</p>

<p align="center">
  <img src="/assets-4/图片36.png" alt="判断是否为使用的ip" width="80%">
</p>

注意：安卓链式代理顺序必须为出海节点在上方，落地节点在下方，顺序错误将导致无法连接

## 相关推荐

了解更多关于 vpn配置/代理IP设置等，如 安卓手机、苹果手机、v2rayN 等操作，可以看下面这篇文档：

[https://ipdaili147.github.io/proxy-docs/#/】](https://ipdaili147.github.io/proxy-docs/#/】)
