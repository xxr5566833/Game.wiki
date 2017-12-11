### ProjectGroup

为了实现同时开发多个项目，还是把每个项目组单独拎出来作为一个类比较好


#### properties:

##### cc.node node

为了让 项目组作为一个对象也可以调用事件处理，所以这里设置它的`node`为`PersonControl`，这个的设置是在对象创建时,是PersonControl里面设置

(注意为了和之前的时间调用统一，所以这里的属性名就是`node`)

##### Persons[] persons_

参与开发，测试，销售的人员数组，因为每个阶段仅会有一个数组存在（最后维护单独提出来）

##### Persons[] maintainers_

参与维护的人员

##### Project project_

正在开发的项目

##### eState state_

表示目前的状态

枚举定义为：

var eState = cc.Enum({
	end : -1,
	develop :0,
	test : 1,
	operative : 2,
	
});
分别是开发，测试，运营

##### eIncomeWay incomeWay_

表示不同收入方式

eIncomeWay = cc.Enum({
	oneoff : 0,
	period : 1,
});

分别表示一次性和隔一段时间

##### Number usernum_

这个软件的用户数量，初始为0


#### functions

##### void begin(Project project, Persons persons)

表示要开始开发这个项目了

1. `this.project_` = `project`
2. 让`this.persons_` 和 `persons`包含相同元素
3. 设置`this.state_ = develop`
3. 遍历`this.persons_`，令每一个员工为`person`
	1. 调用`person.begin()`


##### void stop()

+ 遍历`this.persons_`，设每一个元素为`person`

	+ 调用`person.stop()`

##### void work()

表示工作，具体工作方式与当前状态有关

switch(`this.state_`)

case 开发状态:

+ 获得`this.persons_`的长度`n`和最大管理能力的那个人的管理能力`manager`

+ 遍历`this.persons_`，假设每一个元素为`person`

+ 调用`person.develop(manager, n, this.project_, true)`

接下来需要判断是否可以结束或者进入下一阶段，这里需要根据`this.project_`分类

+ 如果是委托开发任务，那么首先看是否完成， 如果已经完成， 那么发出`PROJECTSUCCESS`事件，并设置自己的状态为`end`，如果没有完成，那么看是否预期，如果已经逾期，那么发出`PROJECTFAIL`事件，并设置自己的状态为`end`，
+ 如果是独立开发任务，那么首先看是否已经达到完成标准，如果可以进入下一阶段，那么发出`CANTEST`事件，如果开发已经可以结束了，那么发出`TEST`事件，弹框进入下一阶段，并设置自己的状态为测试阶段
+ 如果是竞标任务

case 测试状态：

+ 按照游戏说明书的方式找bug

case 运营状态：

+ 按照策划书的方式找bug
+ 设置`event.detail.lastusernum = this.usernum`，然后dispatch事件`"GETUSERCHANGE"`，让`this.usernum_ = event.detail.back `，获得最新用户数
+ 根据`this.incomeWay_`:
	+ 如果是一次性付款，那么如果用户增长即`event.detail.back - event.detail.lastusernum > 0`，那么就计算`(event.detail.back - event.detail.lastusernum ) * this.project_.getPrice()`，然后执行`"MONEYADD"`
	+ 如果是订阅，那么直接计算`this.usernum_ *  this.project_.getPrice()`，并执行`"MONEYADD"`

+  获得当前是哪一天`nowday`,调用`this.project_.getTimeFromPublish(nowday)`计算`t`
+ `this.project_.updateM(t)`，表示更新自己的市场影响力


##### void generateBug()

+ 计算有多少bug，这里我们并没有把bug放在开发过程中一步步算，而是最后统一产生一个符合范围的bug数组，具体产生机制：
	+ 首先获得`this.project_`的`currentFunction_`属性,还需要调用`getPeriod()`方法，获得开发时间
	+ 依照这个游戏玩法说明的机制生产三种bug数量，并设置到相应project属性中


##### eState evolve()

根据当前状态，设置下一状态，并返回这个状态

调用`this.removeAllPerson()`,把上个状态参加工作的人先解散

switch(当前状态)

case 开发状态 ，调用`this.generateBug()`，设置为测试状态,发出事件,设置`event.detail.group`,`"TEST"`,表示调用测试阶段开始的界面ui

case 测试状态 ，设置为运营状态,发出事件，设置`event.detail.group`,`"PUBLISH"`，表示调用发布界面ui,设置`this.project_`的发布日期

##### boolean isDevelopEnd()

开发是否可以结束

return `当前是开发状态 && this.project.isDevelopEnd()`

##### boolean isDevelopEnough()

开发是否可以手动结束

return `当前是开发状态 && this.project.isDevelopEnough()`

##### boolean isOverdue()

return `this.project_.isOverdue()`

##### boolean isFinished()

return `this.project_.isFinished()`

##### boolean isConsign()

判断当前所做的`project_`是不是一个委托开发任务

return `this.project_ instanceof ConsignProject`

##### Project getProject()

return `this.project_`

##### double getReward()

return `this.project_.getReward()`

##### void removePerson(Person person)

根据当前状态，让相应数组不再包含`person`，其中前两个阶段都对应`this.persons_`,而运营阶段则要求两个数组都不能包含`person`

调用`person.stop()`

##### void addPerson(Person person, boolean isSale)

根据当前阶段，让相应person数组包含`person`

前两个阶段对应`this.persons_`，

运营阶段就要看`isSale`，如果是`true`那么让`this.persons_`包含，如果是`false`那么让`this.maintainers_`包含

调用`person.begin()`

##### void removeAllPerson()

遍历两个数组里的`person`，执行`person.stop()`

让 `this.persons_` 和 `this.maintainers` 为空

##### void setReward(double reward)

设置当前软件的定价

`this.project_.setReward(reward)`

##### void setIncomeWay(eIncomeWay way)

设定发布方式

`this.incomeWay_ = way`
