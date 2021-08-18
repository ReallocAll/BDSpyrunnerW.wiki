# mc
mc模块的函数
> 本文格式：
> 函数原型
> 介绍
## getVersion() -> int
获取pyr的版本号
## logout(msg:str) -> None
标准输出流向控制台发送输出消息(可拦截)
## runcmd(cmd:str) -> None
执行一条控制台命令
## setListener(key:str,callback:function) -> None
将callback与key事件绑定，事件触发时callback将会被调用，
可用的key可在Listener界面查询
## setCommandDescription(cmd:str,description:str,callback:function = None) -> None
设置指令说明，参数三是可选参数，
用于触发命令回调，回调函数原型：callback(player:mc.Entity) -> None
## setServerMotd(motd:str)
设置服务器外显名字
## getBlock(x:int,y:int,z:int,did:int) -> dict
获取指定位置方块信息
## setBlock(name:str,x:int,y:int,z:int,did:int) -> none
设置指定位置的方块，name必须使用驼峰式，如RedStoneOre<br>
## getStructure(x1:int,y1:int,z1:int,x2:int,y2:int,z2:int,did:int) -> str
获取两个坐标之间的结构nbt数据
## setStructure(data:str,x:int,y:int,z:int,did:int)
在(x,y,z)处设放置一个结构，data是结构JSON字符串<br>
## getPlayerByXuid(xuid:str) -> mc.Entity
根据Xuid获取玩家
## getPlayerList() -> list
获取在线玩家列表
## setDamage(dmg:int) -> None
设置生物受伤的伤害值<br>
注:此函数仅在onMobHurt事件下调用才能生效
## explode(x:float,y:float,z:float,did:int,power:fliat,destroy:bool,range:float,fire:bool) -> None
产生爆炸
# Entity
所有玩家和实体指针都存放在这个类中
## 属性列表
* name - str - 实体名字（可修改）
* uuid - str - 玩家UUID
* xuid - str - 玩家XUID
* pos - list - 实体坐标
* did - int - 实体维度ID
* isstand - bool - 实体是否站立在方块上
* issneak - bool - 实体是否潜行
* health - int - 实体当前生命
* maxhealth - int - 实体最大生命
* perm - int - 玩家权限值（可修改，有0,1,2,3,4）
* deviceid - int - 玩家设备ID
* deviceos - int - 玩家设备操作系统（1代表Android，7代表Win10）
* ip - str - 玩家IP
## getAllItem
参数:none<br>
返回值:str<br>
介绍:获取玩家所有物品，返回的是JSON字符串<br>
共有五种容器:Hand,OffHand,Inventory,Armor,EndChest<br>
## setAllItem
参数:str<br>
返回值:none<br>
介绍:设置玩家所有物品<br>
共有四种容器:OffHand,Inventory,Armor,EndChest<br>
## setHand
参数:str<br>
返回值:none<br>
介绍:设置玩家手中物品<br>
## addItem
参数:str<br>
返回值:none<br>
介绍:新增物品<br>
## removeItem
参数:int,int<br>
返回值:none<br>
介绍:移除玩家背包a1格子的a2个物品<br>
## teleport
参数:float,float,float,int<br>
返回值:none<br>
介绍:传送玩家到指定坐标和维度<br>
## sendCommandPacket
参数:str<br>
返回值:none<br>
介绍:模拟玩家执行命令<br>
## sendTextPacket
参数:str,int = 0<br>
返回值:none<br>
介绍:向玩家发送一个文本包（0为原始文本，1为聊天文本）<br>
## resendAllChunks
参数:none<br>
返回值:none<br>
介绍:刷新玩家区块<br>
## disconnect
参数:str<br>
返回值:none<br>
介绍:断开玩家连接<br>
## transferServer
参数:str,int<br>
返回值:none<br>
介绍:传送玩家到指定服务器<br>
## getScore
参数:str<br>
返回值:int<br>
介绍:获取玩家计分板分数<br>
## modifyScore
参数:str,int,int<br>
返回值:none<br>
介绍:修改玩家分数，第三个参数是修改模式{0:set,1:add,2:remove}<br>
## addLevel
参数:int<br>
返回值:none<br>
介绍:增加玩家经验等级<br>
## setBossBar
参数:str,float<br>
返回值:none<br>
介绍:设置玩家BOSS栏，a2是血条百分比(min:0,max:1)<br>
## removeBossBar
参数:none<br>
返回值:none<br>
介绍:移除玩家BOSS栏<br>
## addTag
参数:str<br>
返回值:none<br>
介绍:增加标签<br>
## removeTag
参数:str<br>
返回值:none<br>
介绍:移除标签<br>
## getTags
参数:none<br>
返回值:str<br>
介绍:获取标签<br>
## setSidebar
参数:str,str<br>
返回值:none<br>
介绍:设置玩家侧边栏，原理是发包<br>
例:`player.setSidebar('自定义侧边栏', '{"第一行":0, "第二行":2, "我在哪行?":3}')`<br>
## removeSidebar
参数:none<br>
返回值:none<br>
介绍:移除玩家自定义侧边栏<br>
## sendSimpleForm
参数:str,str,str<br>
返回值:int<br>
介绍:向指定的玩家发送一个简单表单<br>
例:player.sendSimpleForm('致命选项', '请选择:', '[{"text":"生存"},{"text":"死亡"},{"text":"求助"}]')<br>
## sendModalForm
参数:str,str,str,str<br>
返回值:int<br>
介绍:向指定的玩家发送一个模式对话框<br>
例:player.sendModalForm('没有第三个选项', '请选择:', '生存', '死亡')<br>
## sendCustomForm
参数:str<br>
返回值:int<br>
介绍:向指定的玩家发送一个自定义表单<br>
例:player.sendCustomForm('{"content":[{"type":"label","text":"这是一个文本标签"},{"placeholder":"水印文本","default":"","type":"input","text":""},{"default":true,"type":"toggle","text":"开关~或许是吧"},{"min":0.0,"max":10.0,"step":2.0,"default":3.0,"type":"slider","text":"游标滑块！？"},{"default":1,"steps":["Step1","Step2","Step 3"],"type":"step_slider","text":"矩阵滑块？!"},{"default":1,"options":["Option 1","Option2","Option3"],"type":"dropdown","text":"如你所见 下拉框"}], "type":"custom_form","title":"这是一个自定义窗体"}')<br>