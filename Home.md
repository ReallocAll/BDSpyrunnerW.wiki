# BDSpyrunner wiki
## 简介
BDSpyrunner是一个用于在BDS编写py插件的平台，它提供了多种监听器和函数，并且能使用Python的库
## 安装
您可以使用任何插件加载器安装BDSpyrunner<br>
尝试运行服务器，确保插件已加载<br>
此时我们可能会看到报错提示没有安装环境<br>
安装环境有两种办法
1. 前往[这里](https://www.python.org/ftp/python/3.6.5/python-3.6.5-amd64.exe)下载安装Python3.6.5
2. 前往[这里](https://www.python.org/ftp/python/3.6.5/python-3.6.5-embed-amd64.zip)下载Python内嵌zip，解压后将其中的python36.zip放到bds根目录<br>

安装后我们把安装目录或者压缩包里的python36.dll复制到bds根目录<br>
以上两种办法任选一种，即可完成安装
## 插件开发
BDSpyrunner成功加载后，即可开始编写插件了，可在以下页面获得一些帮助。
* [API接口](https://github.com/twoone-3/BDSpyrunner/wiki/API)
* [监听器](https://github.com/twoone-3/BDSpyrunner/wiki/Listener)
在控制台输入`pydebug`即可进入debug模式，
再次输入即可退出
## 联系我们
QQ group : 1167270197
## 不足
由于cpython对多线程的支持极差，所以插件不能使用threading模块
