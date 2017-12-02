### Event

管理事件的类，负责事件的处理

为了降低类与类之间的耦合度，Event节点是整个后端逻辑的父节点，然后其他节点的事件都会交给它来处理

平级节点之间直接用接口，如果是子节点与父节点或者后端节点与UI节点的交互用事件


使用教程：[cocos creator 官方教程](http://docs.cocos.com/creator/manual/zh/scripting/events.html) 还有 [cocos creator 官方的Event.EventCustom](http://docs.cocos.com/creator/api/zh/classes/Event.EventCustom.html)

统一使用方法：

1. `event = new EventCustom(事件类型字符串, true)`(true表示需要沿着节点树传递)
2. 根据下面的`传递参数`，设置好相应的参数
3. 使用`this.node.dispatchEvent(event)`
4. 如果需要得到返回值，那么就从`event.detai.back`中获取（统一用`event.detail.back`）

在设计文档中，我会用"事件类型字符串"代指这个事件发出操作，例如，我会用`"MONEYADD"`代指金钱增加的事件发出操作（即上面的使用方法的前三步）


#### 目前的事件

|事件编码|事件类型|事件对应说明|事件发出节点|
|:---:|:---:|:---:|
|0|protect|弹出破产保护的相关信息，提醒玩家注意不要让资产再为负了|Account|
|1|maxloannum|弹出贷款数量达到最大的信息|Bank|
|2|loansuccess|贷款成功的消息|Bank|
|3|notenoughmoney|金钱不足|Account|
|4|backfail|还款失败|Bank
|5|backsuccess|还款成功|Bank
|6|consignprojectfinish|委托外包任务成功|ProjectGenerator
|7|consignprojectfail|委托外包任务失败|ProjectGenerator
|8|consignprojectunlock|委托外包任务解锁|ProjectGenerator




|事件类型字符串|事件类型|传递参数|返回参数含义 |事件可能发出方|事件处理方|事件具体处理办法|
|:---|:---|:---|:---|:---|:---|:---|
|"GAMEOVER"|游戏结束|无    |无|`Account 节点`|`Game 节点`|调用 `Game.gameover()`|
|"MONEYADD"|金钱增加|`event.detail.money ` , `event.detail.record`|无|`Bank 节点` |`Account 节点`| 调用 `Account.profit(event.money, event.record)`|
|"GETDATE"|获取当前天数|无|返回当前是第几天|`Bank 节点`|`Date`节点|`event.detail.back = Date.getDate()`|
|"MESSAGE"|弹出提示信息|`event.detail.id` 表示事件的编码(具体编码见含义见另一表格)|无|`Account 节点`(很多) |`Event`节点|根据编码，调用UI的相关逻辑，弹出提示框，提示框内是相关信息|
|"MONEYCUT"|表示金钱可能减少|`event.detail.money`,`event.detail.force`表示是否强制扣钱,`event.detail.record`表示原因|表示是否成功|`Bank 节点`|`Account节点`|`force`为true，那么调用`Account.expend`，并让事件返回值为true，如果`force`为false，那么调用`Account.enoughThenExpend`，并把它的返回值作为事件返回值|
|"GETCREDIT"|获得信誉度|无|返回公司信誉度|`Bank节点`|`PersonControl`|调用`PersonControl.getCredit()方法`|
|"CREDITCHANGE"|信誉度改变|`event.detail.change`|无|`ProjectGnerator`|`PersonControl`|调用`PersonControl.changeCredit()方法改变信誉度`
|"TEST"|测试阶段开始|`event.detail.group`表示进入测试阶段的选人的项目组|无|`PersonGroup`| |调用相关UI逻辑，进入选测试人员的阶段|
|"PUBLISH"|发布并进入运营|`event.detail.group`表示要发布运营的项目组|无|`PersonGroup`||调用相关UI逻辑，进入选择发布方式阶段
|"GETUSERNUM"|获取最新用户数量|`event.detail.project`表示产品|返回最新用户数量|`PersonGroup`（实际为`PersonGroup`）||调用`Market.updateCurrentPeople(project)获取当前人数并返回`
|"PROJECTSUCCESS"|委托任务完成|`event.detail.project`已完成的project|无|`PersonControl`|`ProjectGenerator`|调用`ProjectGenerator.finishProject(project)`	
|"PROJECTFAIL"|委托任务失败|`event.detail.project`|无|`PersonControl`|`ProjectGenerator`|调用`ProjectGenerator.failProject(project)`
|"HIRE"|雇佣|`event.detail.person`|是否成功|`PersonGenerator`|`PersonControl`|调用`PersonControl.hire(person)`|
|"FIRE"|解雇|`event.detail.person`||`PersonGenerator`|`PersonControl`|调用`PersonControl.fire(person)`|




