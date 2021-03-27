* 内置模块导入请使用`import mc`或`form mc import *`

# Tool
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
`logout('消息')`
## setCommandDescription
添加指令说明`setCommandDescription('test','说明')`
## setServerMotd
设置服务器motd`setServerMotd('服务器名字')`
## getBlock & setBlock
获取指定位置的方块信息
`getBlock(x,y,z,dimensionid)`<br>
设置指定位置的方块
`setBlock('Stone',x,y,z,dimensionid)`

# player & actor 组件
* 参数`player`-玩家指针
* 参数`actor`-生物指针
## runcmd & runcmdAs
控制台发出命令`runcmd('say 消息')`<br>
玩家发出命令`runcmdAs(player,'/help')`
## tellraw & tellrawEx & talkAs
向玩家发送一个原始文本`tellraw(player,'消息')`<br>
向玩家发送各种消息`tellrawEx(player,'消息',TextPacketType)`
`(int)TextPacketType:`
  `Raw           = 0`
  `Chat          = 1`
  `JukeboxPopup  = 4`
  `SystemMessage = 6`
  `Whisper       = 7`
  `Announcement  = 8`
  `TextObject    = 9`<br>
模拟玩家发送一个文本`talkAs(player,'消息')`
## getPlayerList
获取玩家列表`getPlayerList()`
## getPlayerInfo & getActorInfo & getActorInfoEx
获取玩家信息`getPlayerInfo(player)`<br>
获取生物信息`getActorInfo(actor)`<br>
获取玩家/生物的nbt信息`getActorInfoEx(player|actor)`
## getPlayerPerm & setPlayerPerm
获取玩家权限`getPlayerPerm(player)`<br>
设置玩家权限`setPlayerPerm(player, 1)`
## teleport & transferServer
传送玩家到指定坐标`teleport(player, X, Y, Z, dimensionid)`
`X - x,Y - y,Z - z,dimensionid - 维度ID`<br>
传送玩家到指定服务器`transferServer(player, '127.0.0.1', 19132)`
## addLevel
增加玩家经验等级`addLevel(player, 1)`
## setName
设置玩家名字`setName(player, 'name')`
## getPlayerScore & modifyPlayerScore
获取玩家分数`getPlayerScore(player, 'test')`<br>
设置玩家分数`modifyPlayerScore(player, 'test', 1, mode)`
`mode - 修改模式{0,1,2}(对应set,add,remove)`
## setBossBar & removeBossBar
设置玩家BossBar`setBossBar(player, '标题', percent)`
`percent - 血条百分比(min:0,max:1)`<br>
移除玩家BossBar`removeBossBar(player)`
## setSidebar & removeSidebar
设置玩家自定义侧边栏`setSidebar(player, '自定义侧边栏', '{"第一行":0, "第二行":2, "我在哪行?":3}')`<br>
移除玩家自定义侧边栏`removeSidebar(player)`
## sendSimpleForm & sendModalForm & sendCustomForm
发送表单
```py
#向指定的玩家发送一个简单表单
sendSimpleForm(player, '致命选项', '请选择：', '[{"text":"生存"},{"text":"死亡"},{"text":"求助"}]')
#向指定的玩家发送一个模式对话框
sendModalForm(player, '没有第三个选项', '请选择：', '生存', '死亡')
#向指定的玩家发送一个自定义表单
sendCustomForm(player,'{"content":[{"type":"label","text":"这是一个文本标签"},{"placeholder":"水印文本","default":"","type":"input","text":""},{"default":true,"type":"toggle","text":"开关~或许是吧"},{"min":0.0,"max":10.0,"step":2.0,"default":3.0,"type":"slider","text":"游标滑块！？"},{"default":1,"steps":["Step1","Step2","Step 3"],"type":"step_slider","text":"矩阵滑块？!"},{"default":1,"options":["Option 1","Option2","Option3"],"type":"dropdown","text":"如你所见 下拉框"}], "type":"custom_form","title":"这是一个自定义窗体"}')
```
## getPlayerHand & getPlayerArmor & <br>getPlayerItem & getPlayerItems & getPlayerEnderChests 
获取玩家手持物品`getPlayerHand(player)`<br>
获取玩家装备栏`getPlayerArmor(players,slot)`
`slot - (int)背包格子`<br>
获取玩家物品信息`getPlayerItem(player,slot)`
`slot - (int)背包格子`<br>
获取玩家背包信息`getPlayerItems(player)`<br>
获取玩家末影箱`getPlayerEnderChests(player)`
## addItemEx & removeItem & setPlayerHand &<br>setPlayerArmor & setPlayerItems & setPlayerEnderChests
玩家物品nbt设置
```py
#增加一个物品
addItemEx(player,'{"Count1": 1,"Damage2":0,"Name8":"minecraft:netherite_sword","WasPickedUp1":0,"tag10":{"RepairCost3":3,"display10":{"Name8":"下界合金剑"},"ench9":[{"id2":9,"lvl2": 5},{"id2":13,"lvl2":2}]}}')
#移除物品
removeItem(player,slot,num)#slot-(int)背包格子,num-(int)数量
#设置玩家手持物品
setPlayerHand(player,'{"Count1": 1,"Damage2":0,"Name8":"minecraft:netherite_sword","WasPickedUp1":0,"tag10":{"RepairCost3":3,"display10":{"Name8":"下界合金剑"},"ench9":[{"id2":9,"lvl2": 5},{"id2":13,"lvl2":2}]}}')
#设置玩家装备栏
setPlayerArmor(player,slot,'{"Count1": 1,"Damage2":0,"Name8":"minecraft:netherite_sword","WasPickedUp1":0,"tag10":{"RepairCost3":3,"display10":{"Name8":"下界合金剑"},"ench9":[{"id2":9,"lvl2": 5},{"id2":13,"lvl2":2}]}}')
#设置玩家背包
setPlayerItems(player,'[{"Count1": 1, "Damage2": 0, "Name8": "minecraft:netherite_sword", "WasPickedUp1": 0, "tag10": {"RepairCost3": 3, "display10": {"Name8": "下界合金剑"}, "ench9": [{"id2": 9, "lvl2": 5}, {"id2": 13, "lvl2": 2}]}}]')
#设置玩家末影箱
setPlayerEnderChests(player,'[{"Count1": 1, "Damage2": 0, "Name8": "minecraft:netherite_sword", "WasPickedUp1": 0, "tag10": {"RepairCost3": 3, "display10": {"Name8": "下界合金剑"}, "ench9": [{"id2": 9, "lvl2": 5}, {"id2": 13, "lvl2": 2}]}}]')
```
## getStructure & setStructure
获取/放置一个结构<br>
获取两个坐标之间的结构，did是维度ID，返回值是结构JSON字符串<br>
`struct = mc.getStructure(x1,y1,z1,x2,y2,z2,did)`
在xyz设放置一个结构，did是维度ID，struct是结构JSON字符串<br>
`mc.setStructure(struct,x,y,z,0)`
# Listener相关组件
## createScoreBoardId & getScoreBoardId
`注：此函数为计分板改变监听相关组件`<br>
为玩家创建一个计分板ID`createScoreBoardId(player)`<br>
获取玩家的计分板ID`getScoreBoardId(player)`
## setDamage
`注：此函数仅在生物受伤监听下调用才能生效`<br>
设置生物受伤的伤害值`setDamage(damage)`
`damage-(int)伤害值`