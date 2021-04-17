# 简介
`BDSpyrunner`是一个运行在BDS(Bedrock Dedicated Server)的的插件加载平台，
它通过使用CPython与Detours给Python提供多种监听器和API函数，简化了插件开发成本，你也可以使用C/C++开发pyd进行扩展
# 安装
* 您可以使用BDXCore或者LiteLoader加载`BDSpyrunner`
* 请前往 https://www.python.org/ftp/python/3.7.9/python-3.7.9-amd64.exe 下载安装Python 记得勾选添加到环境变量(Path)
* 启动后会自动创建./plugins/py目录，所有插件都需要放这个目录加载
# 插件开发
BDSpyrunner成功加载后，即可开始编写插件了，可在以下页面获得一些帮助。
* [API接口](https://github.com/twoone-3/BDSpyrunner/wiki/API)
* [监听器](https://github.com/twoone-3/BDSpyrunner/wiki/Listener)
# 联系我们
QQ group : 1167270197