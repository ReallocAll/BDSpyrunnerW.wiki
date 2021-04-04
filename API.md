* 内置模块导入请使用`import mc`或`form mc import *`

# Tool
通用数据处理函数
## getVersion
返回一个当前加载平台的版本号
## setListener
设置监听器
详细用法请查看[Listener](https://github.com/twoone-3/BDSpyrunner/wiki/Listener)
```py
def use(e):
    print(e)
    print(e['player']) #玩家指针
    return True #返回False可拦截事件
setListener('使用物品', use)
#or: setListener('onUseItem', use)
```
## setTimer & removeTimer
设置/移除 一个定时执行的函数
```py
def fn():
    print('我是函数呀')
    removeTimer(fn)
setTimer(fn, 20)
```
`注意`第二个参数是以mc的tick为单位，1tick=0.05s，而且计时器在服务器启动后才能运作
## setShareData & getShareData
设置共享数据`setShareData('key', 1)`<br>
获取共享数据`getShareData('key')`
## logout
向控制台发送输出消息
`logout('msg')`
## runcmd
执行一条命令
`runcmd('list')`
## setCommandDescription
添加指令说明`setCommandDescription('test','说明')`
## setServerMotd
设置服务器motd`setServerMotd('服务器名字')`
## getBlock & setBlock
获取指定位置的方块信息
`getBlock(x,y,z,dimensionid)`<br>
设置指定位置的方块
`setBlock('Stone',x,y,z,dimensionid)`
## getPlayerList
获取玩家列表`getPlayerList()`

# Entity
> 这是一个使用cpp定义的Python类
它有以下属性
* name - 实体名字（可修改）
* uuid - 玩家UUID
* xuid - 玩家XUID
* pos - 实体坐标
* did - 实体维度ID（0,1，2）
* isstand - 实体是否站立在方块上
* health - 实体当前生命
* maxhealth - 实体最大生命
* perm - 玩家权限值（可修改，有0,1,2,3,4）
* 获取属性就像这样:`player.name`
> Q:属性是储存在每个对象里吗？那样会不会很耗内存？<br>
> A:不是，对象只存了一个实体指针，取属性时通过指针获取，相比老版本的getPlayerInfo，这种取属性的做法更加高效而且易于使用
Entity的成员函数
## sendCommandPacket
模拟玩家执行命令`player.sendCommandPacket('/help')`
## sendTextPacket
向玩家发送一个文本包`player.sendTextPacket('消息',TextPacketType)`<br>
```cpp
enum class TextPacketType : char {
  Raw           = 0,
  Chat          = 1,
  JukeboxPopup  = 4,
  SystemMessage = 6,
  Whisper       = 7,
  Announcement  = 8,
  TextObject    = 9,
};
```
## teleport & transferServer
传送玩家到指定坐标<br>`player.teleport(X, Y, Z, dimensionid)`
传送玩家到指定服务器<br>`player.transferServer('127.0.0.1', 19132)`
## addLevel
增加玩家经验等级<br>`player.addLevel(1)`
## getScore & modifyScore
获取玩家分数<br>`player.getScore('test')`<br>
修改玩家分数<br>`player.modifyScore('test', 1, mode)`
mode - 修改模式<br>
{0:set,1:add,2:remove}
## setBossBar & removeBossBar
设置玩家BossBar<br>`player.setBossBar('title', percent)`<br>
percent - 血条百分比(min:0,max:1)<br>
移除玩家BossBar<br>`player.removeBossBar()`
## setSidebar & removeSidebar
设置玩家自定义侧边栏<br>`player.setSidebar('自定义侧边栏', '{"第一行":0, "第二行":2, "我在哪行?":3}')`<br>
移除玩家自定义侧边栏<br>`player.removeSidebar()`
## sendSimpleForm & sendModalForm & sendCustomForm
发送表单
```py
#向指定的玩家发送一个简单表单
player.sendSimpleForm('致命选项', '请选择：', '[{"text":"生存"},{"text":"死亡"},{"text":"求助"}]')
#向指定的玩家发送一个模式对话框
player.sendModalForm('没有第三个选项', '请选择：', '生存', '死亡')
#向指定的玩家发送一个自定义表单
player.sendCustomForm('{"content":[{"type":"label","text":"这是一个文本标签"},{"placeholder":"水印文本","default":"","type":"input","text":""},{"default":true,"type":"toggle","text":"开关~或许是吧"},{"min":0.0,"max":10.0,"step":2.0,"default":3.0,"type":"slider","text":"游标滑块！？"},{"default":1,"steps":["Step1","Step2","Step 3"],"type":"step_slider","text":"矩阵滑块？!"},{"default":1,"options":["Option 1","Option2","Option3"],"type":"dropdown","text":"如你所见 下拉框"}], "type":"custom_form","title":"这是一个自定义窗体"}')
```
## getAllItem & setAllItem
获取/设置玩家所有物品<br>
共有五种容器:Hand,OffHand,Inventory,Armor,EndChest<br>
```py
items = player.getAllItem()
player.setAllItem(items)
```
## getStructure & setStructure
获取/放置一个结构<br>
获取两个坐标之间的结构，did是维度ID，返回值是结构JSON字符串<br>
`struct = mc.getStructure(x1,y1,z1,x2,y2,z2,did)`
在xyz设放置一个结构，did是维度ID，struct是结构JSON字符串<br>
`mc.setStructure(struct,x,y,z,0)`
# 特殊API
## setDamage
`注：此函数仅在生物受伤监听下调用才能生效`<br>
设置生物受伤的伤害值`setDamage(damage)`
`damage-(int)伤害值`