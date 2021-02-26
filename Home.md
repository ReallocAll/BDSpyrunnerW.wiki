# BDSpyrunner wiki
## 简介
BDSpyrunner是一个用于在BDS编写py插件的平台，它提供了多种监听器和函数，并且能使用Python的库
## 安装
* 您可以使用BDXCore或者LiteLoader加载BDSpyrunner
* 请前往[这里](https://www.python.org/ftp/python/3.6.5/python-3.6.5-amd64.exe)下载安装Python3.6.5
安装成功之后，您需要将Python的安装目录添加到Path，这样BDSpyrunner才能搜索到python36.dll
## 插件开发
BDSpyrunner成功加载后，即可开始编写插件了，可在以下页面获得一些帮助。
* [API接口](https://github.com/twoone-3/BDSpyrunner/wiki/API)
* [监听器](https://github.com/twoone-3/BDSpyrunner/wiki/Listener)
## 联系我们
QQ group : 1167270197
## 特殊功能
### 测试模式
在控制台输入`pydebug`即可进入debug模式，在debug模式下，你的输入会被当成Python脚本执行，再次输入`pydebug`即可退出
### 运行日志
在py文件夹下创建一个log文件夹即可开启日志功能，插件的运行情况会实时记载，当插件出现问题，就可以将日志发送给我们
## 不足
插件暂时不能使用threading模块