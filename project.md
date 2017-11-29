###  Project

项目类

#### properties:

##### 1. 需要达到的两个标准：

UI的优劣程度 `requireUi_`，   
功能的优劣程度 `requireFunc_`,   

（暂定）


##### 2. 目前达到的两个标准：

目前UI的优劣程度 `currentUi_`，   
目前功能的优劣程度 `currentFunc_`,   


##### 3. 状态位(eState state_)

一个项目目前自己有这么几种状态：

1. 已产生但未被接受 对应0
2. 被接受且尚未完成 对应1
3. 被接受已经被完成 对应2
4. 被接受却失败 对应3

相应的枚举变量`eState`已经定义在了相应的文件中

##### 4. 种类(string category_)

供以后扩展，现在可以先不考虑具体逻辑


##### 5. 报酬(number reward_)

这个项目的酬金

##### 6. deadline(number deadline_)

这个项目最长几周需要完成

##### 7. 所属公司(Company company_)

这个项目被交给哪个公司完成

##### 8. 接受时间(number receiveDay_)

现在规定时间按天为单位，所以这里需要记录下来接受时在第几天

##### 9. 完成时间(number finishDay_)

记录下完成时在第几天，可以提供给评价公司成绩时使用，或者记录时使用

（这里正在考虑要不要把公司作为一个全局单一对象，这样每个项目所属公司就是确定的，但是考虑到可扩展性，这里加了这个属性）

##### 10. 任务描述(string content_)
增加游戏趣味性的任务描述，比如这是一个“办公系统软件”等等

#### Functions:

##### 1. void augment(string attribute, number increment)

@require：attribute 属于{`"ui"`,`"func"`,`"bugnum"`}之一，表示要增加的属性的类型；increment >=0 表示增加的数值；

@modify:`this`

@effect：if attribute is not in {`ui`,`func`},then throw `"error attribute"+attribute`; else 在对应属性上加值

attribute对应的属性增加相应的数值

但是在实际测试时发现可能会出现增加超过相应的要求值，所以这里检测如果（以func属性为例）`this.currentFunc_ > this.requireFunc_`
那么`this.currentFunc_ = this.requireFunc_`，即维持当前的属性最大是要求的属性

##### 2. boolean isFinished()

根据当前的三个属性的值和目标值判断是否已经完成

##### 3. boolean isOverdue()

根据当前时间和项目被接受时间判断是否已经逾期

##### 4. void setRequire(object require)
@require:`require`合法

@modify:`this`

@effect:
	this.requireUi_=require.ui;
    this.requireFunc_=require.func;
##### 5. object getRequire()

@effects: 返回一个`object`类型的`require`，其中：

	require.func=this.requireFunc_;
    require.ui=this.requireUi_;

##### 6. object getCurrent()

@effects: 返回一个`object`类型的`current`，其中：

	current.func=this.currentFunc_;
    current.ui=this.currentUi_;
##### 7. object setState(object state)
@require:`state` 合法

@modify:`this`

@effect:`this.state_=state;`

##### 8. void getState()

@effect: 返回`this.state_`

##### 9. setCategory(type)

设置自己的种类为type_

##### 10. getCategory()

获得自己的种类type_

##### 11. setReward(reward)

@require:reward 是个整数，且大于等于0

@modify:`this`

@effect:

	this.reward_=reward;

##### 12. getReward()

返回自己的报酬

##### 13. setDeadline(deadline)

设置`this.deadline_`为deadline

##### 14. getDeadline()

返回自己的报酬

##### 15. setReceiveDay(receiveday)

设置自己的被接受日期

##### 16. getReceiveDay()

获得自己的被接受日期

##### 17. setFinishDay(finishday)

设置自己的完成日期

##### 18. getFinishDay()

返回自己的完成日期

##### 19. init(object project)

利用参数`project`初始化this的属性，`project`是存project的json列表中的一项，其中主要设置：
`content_`,`reward_`,`deadline_`,`category_`,`name_`,`requireUi_`,`requireFunc_`,`level_`
##### 20. getContent()


##### 21. setContent(string content)

set这个project的工作描述，