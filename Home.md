# 简介
`BDSpyrunner`(以下简称pyr)是一个运行在BDS(Bedrock Dedicated Server)的的插件加载平台<br>
pyr通过使用CPython与Detours给Python提供多种监听器和API函数，大大简化了插件开发成本
# 安装
* 您可以使用`BDXCore`或者`LiteLoader`加载pyr
* BDXCore的使用 在群文件下载BDXCore 解压到BDS根目录 然后运行Rodb 然后运行BDS 如果BDXCore 成功加载 将会自动生成 bdxcore_mod 文件夹 将pyr放入这个文件夹
* 请前往 https://www.python.org/ftp/python/3.7.9/python-3.7.9-amd64.exe 下载安装Python<br>
记得勾选添加到`环境变量`
* 启动后会自动创建./plugins/py目录，所有插件都需要放这个目录加载
# 插件开发
pyr成功加载后，即可开始编写插件了，可在以下页面获得一些帮助。
* [API接口](https://github.com/twoone-3/BDSpyrunner/wiki/API)
* [监听器](https://github.com/twoone-3/BDSpyrunner/wiki/Listener)
# 联系我们
QQ group : 1167270197