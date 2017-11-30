###  abstract Project

项目类

#### properties:

##### double currentFunc_

目前功能点数

##### double requireFunc_

目标功能点数

##### double currentUi_

目前用户体验点数 ，为了尽可能不改变原来的代码，就用这个名字

##### double requireUi_

目标UI点数

##### double currentOriginality_

目前创意点数

##### double requireOriginality_

目标创意点数

##### double currentSafety_

目前安全点数

##### double requireSafety_

目标安全点数

##### double currentPerformance_

目前性能点数

##### double requirePerformance_

目标性能点数

##### double currentBugs_[]

目前bug集合，每个bug是一个double，大小表示其严重程度

##### ProjectCategory[] categories_

所属类型，可能会属于多种类型

##### number receiveDay_

记录这个任务开始开发于第几天

##### number finishDay_

完成时间

##### string content_
增加游戏趣味性的任务描述，比如这是一个“办公系统软件”等等

##### string name_

名字

##### double reward_
酬金

#### functions:

#####  void setReward(double reward)

	this.reward_=reward;

##### double getReward()

返回自己的报酬

##### abstract void init()

让子类来实现，子类会覆盖掉这个方法

#####  object getRequire()

@effects: 返回一个`object`类型的`require`，其中：

	require.func = this.requireFunc_;
	require.ui = this.requireUi_;
	require.originality = this.requireOriginality_;
	require.safety = this.requireSafety_;
	require.performance = this.requirePerformance_;

#####  void setRequire(object require)

	this.requireFunc_=require.func
	this.requireUi_=require.ui
	this.requireOriginality_=require.originality
	this.requireSafety_=require.safety
	this.requirePerformance_=require.performance



#####  object getCurrent()

@effects: 返回一个`object`类型的`current`，其中：

	current.func=this.currentFunc_;
    current.ui=this.currentUi_;
	current.originality = this.currentOriginality_;
	current.safety = this.currentSafety_;
	current.performance = this.currentPerformance_;
	current.bugs = this.currentBugs_;

#####  void augment(string attribute, double increment)

##### (这里attribute 最好用枚举变量或者一个全局的对象属性来表示，但是cocos creator对于这个设定十分不友好，目前先用string来区分)（同时为了尽可能不改代码，名字还是这个。）

@modify:`this`

@effect：

case `"func"` : `this.currentFunc_` = min(`this.currentFunc_` + `increment` , `this.requireFunc_`)

case `"ui"`: 同上

case `"safety"`:	因为目前没有对应的目标要求，所以这里就不用min函数

case `"performance"`: 同上

case `"originality"`: 同上

case `"bug"`: `this.bugs`包含这个`increment`元素，表示新增一个bug



但是在实际测试时发现可能会出现增加超过相应的要求值，所以这里检测如果（以func属性为例）`this.currentFunc_ > this.requireFunc_`
那么`this.currentFunc_ = this.requireFunc_`，即维持当前的属性最大是要求的属性

#####  boolean isFinished()

除了`this.currentBugs`以外，剩下的属性都要与它的目标属性比较一下看是否完成

return `this.currentFunc_` >= `this.requireFunc_` &&  `this.currentUi_` >= `this.requireUi_` && `this.currentOriginality_` >= `this.requireOriginality_` && `this.currentSafety_` >= `this.requireSafety_`  && 
`this.currentPerformance_` >= `this.requirePerformance_` 

##### void addCategory(ProjectCategory category)

`this.categories_` 包含 `category`

##### ProjectCategory getCategoryies()

return `this.categories_`

##### void setReceiveDay()

`this.receiveDay_ = date.getDate()`

##### number getReceiveDay()

return `this.receiveDay_`

##### void setFinishDay()

`this.finishDay_ = date.getDate()`

#####  number getFinishDay()

返回自己的完成日期

#####  string getContent()

返回任务的描述

#####  void setContent(string content)

`this.content_` = `content`

##### void setName(String name)

`this.name_` = `name`

##### string getName()

return `this.name_`