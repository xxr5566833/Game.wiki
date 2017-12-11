### Event

管理事件的类，负责事件的处理

为了降低类与类之间的耦合度，Event节点是整个后端逻辑的父节点，然后其他节点的事件都会交给它来处理

平级节点之间直接用接口，如果是子节点与父节点或者后端节点与UI节点的交互用事件


使用教程：[cocos creator 官方教程](http://docs.cocos.com/creator/manual/zh/scripting/events.html) 还有 [cocos creator 官方的Event.EventCustom](http://docs.cocos.com/creator/api/zh/classes/Event.EventCustom.html)

统一使用方法：

1. `event = new cc.Event.EventCustom(事件类型字符串, true)`(true表示需要沿着节点树传递)
2. 根据下面的`传递参数`，设置好相应的参数
3. 使用`this.node.dispatchEvent(event)`
4. 如果需要得到返回值，那么就从`event.detai.back`中获取（统一用`event.detail.back`）

在设计文档中，我会用"事件类型字符串"代指这个事件发出操作，例如，我会用`"MONEYADD"`代指金钱增加的事件发出操作（即上面的使用方法的前三步）


#### 目前可能的需要弹窗提示的事件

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


#### 目前可能的事件

|事件类型字符串|事件类型|传递参数|返回参数含义 |事件可能发出方|事件处理方|事件具体处理办法|
|:---|:---|:---|:---|:---|:---|:---|
|"GAMEOVER"|游戏结束|无    |无|`Account 节点`|`Game 节点`|调用 `Game.gameover()`|
|"MONEYADD"|金钱增加|`event.detail.money ` , `event.detail.record`|无|`Bank 节点` |`Account 节点`| 调用 `Account.profit(event.money, event.record)`|
|"GETDATE"|获取当前天数|无|返回当前是第几天|`Bank 节点`|`Date`节点|`event.detail.back = Date.getDate()`|
|"MESSAGE"|弹出提示信息|`event.detail.id` 表示事件的编码(具体编码见含义见另一表格)|无|`Account 节点`(很多) |`Event`节点|根据编码，调用UI的相关逻辑，弹出提示框，提示框内是相关信息|
|"MONEYCUT"|表示金钱可能减少|`event.detail.money`,`event.detail.force`表示是否强制扣钱,`event.detail.record`表示原因|表示是否成功|`Bank 节点`|`Account节点`|`force`为true，那么调用`Account.expend`，并让事件返回值为true，如果`force`为false，那么调用`Account.enoughThenExpend`，并把它的返回值作为事件返回值|
|"MONEYGET"|表示获得当前的金钱||返回当前金钱|||调用getGold()|
|"GETCREDIT"|获得信誉度|无|返回公司信誉度|`Bank节点`|`PersonControl`|调用`PersonControl.getCredit()方法`|
|"CREDITCHANGE"|信誉度改变|`event.detail.change`|无|`ProjectGnerator`|`PersonControl`|调用`PersonControl.changeCredit()方法改变信誉度`
|"PLAN"|计划阶段开始|||||调用UI一系列逻辑，获得新project和所选的人，调用`PersonControl.begin()`|
|"CANTEST"|可以进入测试阶段|`event.detai.group`||||调用相关ui逻辑，表示可以进入下一阶段了|
|"TEST"|测试阶段开始|`event.detail.group`表示进入测试阶段的选人的项目组|无|`PersonGroup`| |调用相关UI逻辑，进入选测试人员的阶段|
|"PUBLISH"|发布并进入运营|`event.detail.group`表示要发布运营的项目组|无|`PersonGroup`||调用相关UI逻辑，进入选择发布方式阶段，设置发布方式，选择发布价格，销售和维护人员，并设置`PersonGroup`的状态为运营阶段
|"GETUSERNUM"|获取最新用户数量|`event.detail.project`表示产品|返回最新用户数量|`PersonGroup`（实际为`PersonGroup`）||调用`Market.updateCurrentPeople(project)获取当前人数并返回`
|"PROJECTSUCCESS"|委托任务完成|`event.detail.project`已完成的project|无|`PersonControl`|`ProjectGenerator`|调用`ProjectGenerator.finishProject(project)`	
|"PROJECTFAIL"|委托任务失败|`event.detail.project`|无|`PersonControl`|`ProjectGenerator`|调用`ProjectGenerator.failProject(project)`
|"HIRE"|雇佣|`event.detail.person`|是否成功|`PersonGenerator`|`PersonControl`|调用`PersonControl.hire(person)`|
|"FIRE"|解雇|`event.detail.person`||`PersonGenerator`|`PersonControl`|调用`PersonControl.fire(person)`|
|"UPDATECOEF"|更新科技object|`event.detail.coef`|无|||更新account和personControl的coef属性|
|"ADDLIMIT"|增加可雇佣员工上限|||||调用`PersonControl.addLimit()`增加员工上限|
|"RECEIVEPROJ"|表示接受这个任务|`event.detail.project`|无|||弹出选人框，执行选人相关逻辑，获得工作的人员数组，调用`PersonControl.begin(project, persons)`|
|"ANNOUNCE"|表示发出招标信息|`event.detail.group`||||弹出宣布框，表示发布招标信息，显示酬金，参与竞争的公司等|
|"STEALBIDINFORMATION"|表示偷窃竞标信息|`event.detail.bestprice`||||调用相关的ui逻辑，告诉你最优出价是多少，如果bestprice是-2，那么说明偷窃失败，-1表示不能胜出，其他情况下表示最优出价|
|"GETPRICE"|表示获取玩家的出价||返回值是玩家的出价|||调用相关ui逻辑，获得玩家的出价|
|"TECHNOLOGYADD"|表示科技点数增加|`event.detail.technology`表示增加的点数||||调用相关的逻辑，增加相应的科技点数|



#### 关于Event类的具体属性和方法简单规定

Event是一个类也是后端逻辑结点的祖父结点，所以任何后端结点dispatch的事件，Event都是可以收到的。

除非这个事件在中途就已经被处理了，比如Date，Account也是其他结点的父节点，最底层后端结点（PersonControl Bank等）的事件传到它们这里时就可以被处理了，此时可以通过调用一个stop方法，具体可以看上面的教程来停止这个事件的传递

但是这里我们**统一规定都交给Event来处理**，这样做的目的有两个：

1. 由Event统一处理，就不需要再规定Account Date里怎么拦截事件了
2. Event节点的属性里有所有的后端结点，所以Event可以调用所有后端逻辑的接口，它可以处理一切后端相关的事件

所以下面规定一下Event类的属性和方法：

#### properties：

##### cc.Node personGenerator_

PersonGenerator的结点，可以通过拖拽来赋值

##### cc.Node projectGenerator_



##### cc.Node personControl_

##### cc.Node account_

##### cc.Node date_

##### cc.Node personGenerator_

##### cc.Node bank_



#### functions:

##### void onload()

onload方法里，需要规定好每种事件的处理办法，具体规定格式如下：

	this.node.on(事件字符串, function ( event ) {
      //在这里面完成这个事件的具体处理办法，这里举个例子，由PersonGenerator发出的雇佣事件处理办法：
	   	var back = this.personControl.hire(event.detail.person);
		event.detail.back = back;
    },this);

具体怎么处理具体事件具体来做，详细的事件处理办法在上面的表格中可查


所以Event目前就想到了处理事件这个办法，具体有什么新的功能以后再加
