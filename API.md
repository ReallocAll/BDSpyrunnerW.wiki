## getVersion
返回一个当前加载平台的版本号<br>
如:1.3.4就返回134
## logout
向控制台发送输出消息(可拦截)<br>
`logout('msg')`
## runcmd
执行一条控制台命令<br>
`runcmd('list')`
## setListener
设置监听器<br>
参数1:注册用关键字<br>
参数2:回调函数<br>
```py
def use(e):
    print(e)
    return True #返回False可拦截事件
setListener('onUseItem', use)
```
## newThread
创建一个新线程<br>
参数1:一个在新线程执行的函数(无参数)<br>
```py
def func():
    print('这是一个新线程')
newThread(func)
```
## setShareData & getShareData
这是一个用unordered_map储存的共享数据列表<br>
设置共享数据<br>
参数1:共享数据的名称字符串<br>
参数2:设置的共享数据<br>
获取共享数据<br>
参数1:共享数据的名称字符串<br>
返回值:共享的数据<br>
```py
setShareData('key', 1)
getShareData('key')#返回值就是上面设置的1
```
## setCommandDescription
添加指令说明，方便玩家补全<br>
参数1:命令
参数2:提示
`setCommandDescription('test','说明')`
## setServerMotd
设置服务器外显名字<br>
`setServerMotd('服务器名字')`
## getBlock & setBlock
获取指定位置的方块信息<br>
`getBlock(x,y,z,dimensionid)`<br>
设置指定位置的方块<br>
`setBlock('Stone',x,y,z,dimensionid)`
## getStructure & setStructure
获取/放置一个结构<br>
获取两个坐标之间的结构，did是维度ID，返回值是结构JSON字符串<br>
`struct = mc.getStructure(x1,y1,z1,x2,y2,z2,did)`
在xyz设放置一个结构，did是维度ID，struct是结构JSON字符串<br>
`mc.setStructure(struct,x,y,z,0)`
## getPlayerList
获取玩家列表<br>
`getPlayerList()`

# Entity
所有玩家和实体指针都存放在这个类中
## 属性列表
* name - 实体名字（可修改）
* uuid - 玩家UUID
* xuid - 玩家XUID
* pos - 实体坐标
* did - 实体维度ID（0,1，2）
* isstand - 实体是否站立在方块上
* health - 实体当前生命
* maxhealth - 实体最大生命
* perm - 玩家权限值（可修改，有0,1,2,3,4）
> Q:属性是储存在每个对象里吗？那样会不会很耗内存？<br>
> A:不是，对象只存了一个实体指针，取属性时通过指针获取，相比老版本的getPlayerInfo，这种取属性的做法更加高效而且易于使用Entity的成员函数
## sendCommandPacket
模拟玩家执行命令<br>
`player.sendCommandPacket('/help')`
## sendTextPacket
向玩家发送一个文本包<br>
参数1:发送的消息<br>
参数2:消息类型(如果不填则默认为0)<br>
```cpp
enum class TextPacketType : char {
  Raw           = 0,//发送原始文本
  Chat          = 1,//聊天文本
  JukeboxPopup  = 4,
  SystemMessage = 6,
  Whisper       = 7,
  Announcement  = 8,
  TextObject    = 9,
};
```
## teleport & transferServer
传送玩家到指定坐标<br>
`player.teleport(X, Y, Z, dimensionid)`
传送玩家到指定服务器<br>
`player.transferServer('127.0.0.1', 19132)`
## addLevel
增加玩家经验等级<br>
`player.addLevel(1)`
## getScore & modifyScore
获取玩家分数<br>
`player.getScore('test')`<br>
修改玩家分数<br>
`player.modifyScore('test', 1, mode)`<br>
mode - 修改模式<br>
{0:set,1:add,2:remove}
## setBossBar & removeBossBar
设置玩家BossBar<br>
`player.setBossBar('title', percent)`<br>
percent - 血条百分比(min:0,max:1)<br>
移除玩家BossBar<br>
`player.removeBossBar()`
## setSidebar & removeSidebar
设置玩家自定义侧边栏<br>
`player.setSidebar('自定义侧边栏', '{"第一行":0, "第二行":2, "我在哪行?":3}')`<br>
移除玩家自定义侧边栏<br>
`player.removeSidebar()`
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
返回值:物品nbtJSON字符串
```py
items = player.getAllItem()
player.setAllItem(items)
```
# 特殊API
## setDamage
`注：此函数仅在生物受伤监听下调用才能生效`<br>
设置生物受伤的伤害值`setDamage(damage)`
`damage-(int)伤害值`