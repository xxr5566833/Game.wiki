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

##### Number[] bugnum_

长度为6的数组，分别表示 低级未发现bug数，低级已发现bug数，中级未发现bug数，中级已发现bug数，高级未发现bug数，高级已发现bug数

目前bug有三种严重程度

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

#### functions:

##### void setDifficulty(double difficulty)

`this.difficulty_` = `difficulty`

#####  void setReward(double reward)

`this.reward_=reward;`

##### double getReward()

 return `this.reward_`

##### abstract void init()

让子类来实现，子类会覆盖掉这个方法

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

增加了难度控制，所以这里设置一个衰减因子`negrate= this.difficulty_ * 0.06/ (1 + this.difficulty_ * 0.06)`

switch(attribute)	

case `function` : `this.currentFunction_` = min(`this.currentFunction_` + `increment * (1 - negrate)` , `this.requireFunction_`)

case `performance`: `this.currentFunction_` = `this.currentFunction_ * (1 - negrate)` + `increment` (除了功能点，其他的都没有需要达到的目标点数)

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

##### boolean isDevelopEnd()

功能点数是否达到要求

return `this.currentFunc_ >= this.requireFunc_`


##### void setBug(Number highnum, Number midnum, Number lownum)
 
按照 已发现：未发现 = 6:4 设置已发现bug和未发现bug数量，设置好`this.bugnum_`
通过生成随机数的方式确定数量，比例大约等于6:4

##### void findBug(eBug level, Number num)

规定eBug = cc.Enum({
	low : 0,
	mid : 1,
	high: 2,
});
按照level，让相应级别的未发现bug数减去num（注意最小数量为0），已发现bug数加上num

##### void removeBug(eBug level ,Number num)

按照level，让相应级别的已发现bug数减去num（注意最小数量为0）