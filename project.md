###  abstract Project

项目类

#### properties:

##### double currentFunction_

能够满足多少人们的使用需求，简称为F

当前功能点数

##### double requireFunction_

目标功能点数

##### double currentEntertainment_

当前体验点数


##### double requireEntertainment_

目标体验点数

##### double currentInnovation_

功能设计的是否有创意，有独到之处，简称为I

当前创意点数

##### double requireInnovation_

目标创意点数

##### double currentSafety_

意味着在遇到攻击或者破解时有多少防护能力，公式中暂时不需要

目前安全点数

##### double requireSafety_

目标安全点数

##### double currentPerformance_

软件的各个部分运行的效率，简称为P

目前性能点数

##### double requirePerformance_

目标性能点数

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

对于委托任务来说是酬金

对于独立开发任务来说就是单位收益

##### double difficulty_

难度，影响开发点数的增加

##### cc.Node node

设置project的node属性为PersonControl，便于传送事件

##### cc.Enum kind_

种类，用于区分是委托开发任务还是独立开发任务还是竞标任务

委托开发任务为0，独立开发任务为1，竞标任务为2

#### 委托开发特有：

##### number deadline_

这个项目最长几天就需要完成

##### number index_

固定委托开发任务的唯一标识码

#### functions:

##### void setDifficulty(double difficulty)

`this.difficulty_` = `difficulty`

#####  void setReward(double reward)

`this.reward_=reward;`

##### double getReward()

 return `this.reward_`

##### boolean void init(proj, kind)

proj是读入的json数据，kind是类型标识符

对于委托开发任务：

利用参数`project`初始化this的属性，`project`是存project的json列表中的一项，其属性名字细节在game中有详细规定，这个方法在执行后需要满足下面的条件：
		this.content_=project.content_;
        this.reward_=project.reward_;
        this.deadline_=project.deadline_;
        this.categories_=project.categories_;
        this.name_=project.name_;
		this.requireEntertainment_=project.requireEntertainment_;
        this.requireFunction_=project.requireFunction_;
        this.level_=project.level;
        this.index_ = project.index;

对于独立开发任务:

#####  boolean init(Platform platform, ProjectType[] types, Function[] funcs, string name, Technology[] techs)

根据玩家选择，设置相应的platform，type，function，name和technology

首先根据当前平台，技术的选择，计算最终的预算，记为`budget_`，设置好event属性，注意force=false,并分发`"MONEYCUT"`，获得返回值
如果是`false`，说明操作失败，返回`false`结束

如果为`true`，说明支付成功，执行下面：

+ `this.setPlatform(platform)`

+ 遍历 `types`，使用`this.addType()`方法，让`this.types_`和`types`包含的元素相同
+ 遍历`funcs`，使用`this.addFunction()`方法，让`this.functions`和`funcs`包含的元素相同
+ 遍历`techs`，使用`this.addTech()`方法，让`this.techs`包含和`techs`包含的元素相同

+ `this.setName(name)`
+ 根据平台，种类，功能，技术计算最后的`difficulty`
+ `this.setDifficulty(difficulty)`
+ 发出事件获取当前日期，并调用`this.setReceiveDay(day)`
+ 返回 true

#####  object getRequire()

(注意获取功能点数需要用get方法，因为功能点数还受到开发平台等的影响)

返回一个`object`类型的`require`，其中：

	require.function = this.requireFunction_;
	require.entertainment = this.requireEntertainment_;
	require.innovation = this.requireInnovation_;
	require.safety = this.requireSafety_;
	require.performance = this.requirePerformance_;

#####  void setRequire(object require)


	this.requireFunction_=require.function
	this.requireEntertainment_=require.entertainment
	this.requireInnovation_=require.innovation
	this.requireSafety_=require.safety
	this.requirePerformance_=require.performance



#####  object getCurrent()

返回一个`object`类型的`current`，其中：

	current.function=this.currentFunction_;
    current.entertainment=this.currentEntertainment_;
	current.innovation = this.currentInnovation_;
	current.safety = this.currentSafety_;
	current.performance = this.currentPerformance_;

#####  void augment(eAttri attribute, double increment)

根据`arrtribute`给相应属性增加`increment`点数

规定 ：var eAttri = cc.Enum({
	function : 0,
	performance : 1,
	entertainment : 2,
	innovative : 3,
});

switch(attribute)	

case `function` : `this.currentFunction_` = min(`this.currentFunction_` + `increment * (1 - negrate)` , `this.requireFunction_`)

case `performance`: `this.currentFunction_` = `this.currentFunction_  + increment` (除了功能点，其他的都没有需要达到的目标点数)

case `entertainment`: 同上

case `innovative`: 同上


#####  boolean isFinished()

除了`this.currentBugs`以外，剩下的属性都要与它的目标属性比较一下看是否完成

return `this.currentFunction_` >= `this.requireFunction_` &&  `this.currentEntertainment_` >= `this.requireEntertainment_` && `this.currentInnovation_` >= `this.requireInnovation_` && `this.currentSafety_` >= `this.requireSafety_`  && 
`this.currentPerformance_` >= `this.requirePerformance_` 

##### void addCategory(ProjectCategory category)

`this.categories_` 包含 `category`

##### ProjectCategory getCategoryies()

return `this.categories_`

##### void setReceiveDay(Number day)

`this.receiveDay_ = day`

##### number getReceiveDay()

return `this.receiveDay_`

##### void setFinishDay(Number day)

`this.finishDay_ = day`

#####  number getFinishDay()

返回自己的完成日期

##### number getPeriod()

返回软件开发用的天数

return `this.finishDay_` - `this.receiveDay_`

#####  string getContent()

返回任务的描述

#####  void setContent(string content)

`this.content_` = `content`

##### void setName(String name)

`this.name_` = `name`

##### string getName()

return `this.name_`

##### boolean isDevelopEnough()

功能点数是否达到了一定百分比，目前暂定 0.6

return `(double)this.currentFunc_ / this.requireFunc_ ` >= `0.6`

##### boolean isDevelopFinished()

功能点数是否达到要求

return `this.currentFunc_ >= this.requireFunc_`


### 委托开发特有方法：

#####  boolean isOverdue()

根据当前时间和项目被接受时间判断是否已经逾期

##### void setDeadline(number deadline)

`this.deadline_`=`deadline`

##### number getDeadline()

return `this.deadline_`

##### number getIndex()

return `this.index_`

##### void setIndex(number index)

`this.index_` = `index`