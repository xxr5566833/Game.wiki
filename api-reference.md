## 一.Game场景api：


### 1. ProjectGenerator

任务发布类

***

#### properties:

##### 1. Project projects_[N]

保存了上次产生的 `N` 个任务的信息，一开始是 `null`，一旦调用一次 `createProject` 后可能更新

目前暂定为3个任务

#### functions:

##### 1. void createProject()

首先遍历自己的 `projects_` 数组：

1. 对于每一个 `project` ，如果是 `null` ，就需要全部重新产生，调用`this.updateAll()`。

2. 如果 `projects_` 数组中都是未被接受过的，那么就不更新。

3. 如果有 `project` 是已被接受且成功或者失败了，那么调用`this.updateAll()`。

具体的产生逻辑：根据对这个公司的评价，产生适合它的N个档次的任务，并存到自己的属性中，供UI界面显示以及之后的选择。

（这个关系到游戏玩法的设计，具体的评价逻辑尚未确定）


##### 2. void failProject(Project project)

设置这个`project`对应的项目的`state`为`已接受但未完成`;

设置这个`project`对应项目的完成时间；

降低对这个公司的能力的评价（这里具体逻辑还没定）；


##### 3. void finishProject(Project project)

根据这个 `project` 返回这个任务的报酬，并调用公司的`profit`；

同时设置这个 `project` 对应的标志位为被接受且已完成;

设置这个`project`对应项目的完成时间

同时会增加这个这个 `project` 对应公司的评价;

##### 4. void updateAll()

（待定）

产生三次，

每一次随机产生一个level，然后产生这个level对应的project

##### 5. generateProject(level) （这个方法暂定为这样，因为游戏机制还不确定）
根据level返回一个新的任务


##### 6. getProjects（）

返回`projects_`

##### 7. pause()

`this.unschedule(this.changeRequire);`

##### 8. resume()

`this.schedule(this.changeRequire, 2);`

##### 9. changeRequire()

目前设置的一个随机事件，该需求导致当前`personControl`的正在做的任务的开发点数损失(目前暂定损失为原来的0.8)


### 2. Project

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

### 3. Company

#### properties:

***

##### 1. Account account_

自己的会计部门，负责资金的管理和记录

##### 2. PersonControl personControl_

自己的人事部门，负责人员的雇佣，解雇，培养，工作

##### 3. Project project_

考虑到如果你在做一个项目，那么就不能做另一个项目，所以这里我把这个属性设置为一个

多个项目以后有时间好好规划后再拓展

***

#### functions:

##### 1. receiveProject(Project project)

@require:project!=null && project合法

在用户选中了一个任务，并点击了`确定`按钮后，会触发这个方法；

设置`project`的开始时间，改变其状态为`已接受但未完成`

设置`project_`为`project`；
 
调用 `personControl_` 的 `work` 方法开始工作；

##### 3. boolean profit(number num, string cause)

调用`account_`的profit方法

##### 4. boolean expend(number num, string cause)

调用`account_`的expend方法


##### 5. boolean hire(Person person)


调用 `this.personControl_.getComponent('PersonControl')` 的`canHire`：
1. 如果返回 `false` ，那么雇佣失败，返回 `false`
2. 如果返回 `true`，调用`this.account_`的`isEnough(person.getEmployMoney())`方法：
	1. 如果返回`false`，那么雇佣失败，返回`false`
	2. 如果返回`true`，那么执行`this.account_.getComponent('Account').expend(person.getEmployMoney())`，再执行`this.personControl_.getComponent('PersonControl').hire(person)`，最后返回`true`

##### 6. boolean fire(Person person)

调用 `personControl` 的 `fire`，这里可以增加相应的提示信息，

##### 7. showPersons()

调用`personControl_`的`showPersons`方法返回当前所有职员信息







### 4. Account

会计类负责账单的记录和资金管理

***

#### properties:

##### 1. double gold_

表示当前的资金

##### 2. records_	（待考虑）

表示资金流动记录

##### 3. negFlag_ 	（待考虑）

资产从正到负时设置这个标志位为`false`，从负到正就设置为`true`

***

#### functions:


#####  void profit(number num， string cause)

gold_+=num;

同时记录下cause

(待考虑)如果当前金钱达到了最大Number的十分之一，那么为了防止溢出就把当前金钱减半。

#####  boolean expend(number num,string cause )

计算`gold_ - num`

（待考虑）

1. 如果结果小于0，就把当前`gold_`设置为`gold_ - num`，
	1. 如果`negFlag_`是`false`那么提示相应信息，并置`negFlag_`为`true`，表示从正资产到负资产需要提示相应信息
	
最后返回`false`

2. 如果结果大于等于0，那么直接返回`true`

#####  boolean isEnough(number num)

判断当前资金`gold_`是否够`num`的支出，仅仅是判断而不会影响自己的`gold_`

#####  void pause()

`unschedule` `load`方法

#####  void resume()

`schedule` `loan`方法为每秒执行一次

#####  onload()

在onload函数中初始化自己的`msgBoxControl`属性

#####  void loan()
（待考虑）

判断`gold_`是否小于0

1. 如果小于0，那么设置`gold_`为`Math.floor(this.gold_ * 1.01)`
	1. 如果`gold_`小于`-5000万`,那么①输出相应信息②停止当前音乐③加载`end`场景

##### double getGold()
 





### 5. PersonControl

相当于人事部吧

***

#### propertites:

##### 1. 职员数组 persons_[]

当前员工的数组

##### 2. 当前员工数量 currentNum_

当前有多少员工，初始为0

##### 3. 当前最大员工数量 maxNum_

当前最多可以有多少员工，暂时设置为5

##### 4. boolean flag_

是否在工作状态,默认值为false，表示不在工作状态

##### 5. 当前在做的 Project project_

只有在`flag_`为true时，这个属性才有意义

***

#### functions:

##### 1. boolean canHire()

目前的逻辑就是，如果已经满了，那么返回false，没有满返回true


##### 2. boolean hire(Person person)

@require：自己的列表中没这个person；且这个person合法；
且当前没有达到最大人数

@modify:this

@effect:

判断是不是人员已满：

1. 如果当前已满，那么返回false
2. 如果没满，那么：
	1. `currentNum_`增加1
	2. 设置`person`的`project_`属性为自己的`project_`
	3. `persons_`中加入`person`
	4. 返回`true`

##### 3. Person fire(Number index)

@require: `index`和当前`persons_`数组的其中某个`person`元素的`index_`相等

遍历`persons_`，由`index`找出这个员工

1. 如果找到了，从`persons_`中去掉这个员工，`currentNum_`自减1,返回这个员工
2. 没找到，返回`null`

##### 4. void work(Project project)

表示要开始做这个项目

更新自己要做的`project_`；

调用每个员工的`work`;

设置自己的`flag`为true;

##### 4. stop()

设置自己的`flag`为false;

调用每个人的`stop`;

（这里不把`project_`设为null了，因为`project_`一直都是先赋值，后使用的，改变`flag`的只有`work`，而`work`中一定会更新`project_`）

##### 5. void commit()

1. 如果`flag_`为false，表示不在工作状态，直接return

如果`flag_`为true

遍历所有员工，调用每个人的commit方法;

然后判断当前`project_`是否已经完成：

1. 如果当前项目已经完成了，那么先调用自己的`stop`方法，并直接调用`projectGenerator`的`finishProject`方法
2. 如果当前项目并未完成，那么判断：
	1. 如果当前项目已经逾期，那么我们先调用自己的`stop`方法，并调用`projectGenerator`的`failProject`方法
	2. 如果还没有逾期，那么什么都不做

##### 6. showPersons()

返回`persons_`


##### 8. paySalary()

（待定）

1. 如果当前日期余90不是1，那么return
2. 如果是1，那么计算自己的员工的总工资
	1. 如果为0，什么都不做
	2. 如果大于0，那么调用`Account`的`expend`方法，并输出提示信息
	
##### 10. onload()

需要在一开始初始化时提前init两个人物出来

##### 11. isWorking()

是否在工作状态，返回`this.flag_`即可

##### 12. void pause()

`unschedule` `commit`方法和`paySalary`方法

##### 13. void resume()

`schedule` `commit`方法和`paySalary`方法 ，频率为1s

##### 14. getProject()

返回`project_`




### 6. Person

***

#### properties:

##### 1. 描述一个人能力的3个属性:

具体实现时，属性分别为：

`abilityCoding_`

`abilityManage_`

`abilityArt_`

##### 2. 薪资 salary_

一个人需要的工资

##### 3. 状态 state_
（待定）

这个人目前的状态，可能有：①闲着②工作③放假

状态与这个人物表现出的动作有关

##### 4. 所属公司 company_
（似乎根本不需要，删掉）

引用，这个人所属的公司

##### 5. 正在做的任务 project_

##### 6. 雇佣金 employMoney_

雇佣这个人时需要的金钱

##### 7. 名字 name_

##### 8. 职业 profession_

##### 9. index_ 唯一标识码

##### 10. supplicateLine 

这个名字以后可能要改.. 目前暂定为被解雇时的台词

***

#### Functions:

##### 1. getCommit(persons)

根据游戏策划给的公式得到它的贡献值

##### 2. commit(persons)
（暂定）

先通过`this.getCommit(persons) `获得自己可以做的贡献点数

然后通过`project.augment()`方法增加对应的点数

这里暂定`ui`和`func`这两个属性都加

##### 3. work(Project project)

表示要开始工作了;

设置当前 `project_`;

设置自己的工作状态为工作状态；


##### 4. stop()

1. 设置自己的状态为闲着

（这里人员的state与personcontrol的flag重复，之所以这样是为了以后设置人员的动画做准备，之后UI需要加上人员不同状态的不同动作，而且之后会加入`休息`状态，但是目前还没想清这块逻辑）

##### 5. setSalary(salary) 和 getSalary()

##### 6. setEmployMoney(money) 和 getEmployMoney()

##### 7. setName(name) 和 getName()

##### 8. getAbility()和setAbility(ability)

##### 9. getProfession()和setProfession(profession)

提升`type`方面属性`num`点

##### 11. init(person)

根据参数person的相关信息初始化一个人物



### 7. Date

存储当前的日期

***

#### properties:

##### 1. number time_

以天为单位的日期，初始为0

---

#### functions:

##### 1. void updateDate()

`time_`+=1

##### 2. number getDate()

return `time_`

##### 3. void resume()

重新`schedule` `updateDate`方法，频率为1秒

##### 4. void pause()

`unschedule` `updateDate`方法




### 8. PersonGenerator

人才市场吧算是

***

#### properties:

##### 1.  Person persons_[]

可供选择的人员数组

（现在先固定可选人员，之后会增加不同档次的人才市场）

***

#### functions:

##### 1. showPersons(level)

(待定)

目前是随机的选择一个level的人才列表


##### 2. removePerson(Number index)

(这个方法待考虑)

前端传入`index`，以识别该招哪个人

首先由`index`找到这个人

调用Company的hire方法，

1. 如果返回true，那么就在自己的列表中去掉这个person
2. false可能有信息的提示，具体再定

##### 3. addPerson(Number index)

前端传入要解雇的人的`index`

调用Company的fire方法，

1. 如果返回true。那么就把这个person加入到自己的列表中

##### 4. init(persons)

`persons`是人物信息的json文件中提取出的人物列表

##### 5. onload()

目前的onload方法还有些乱，待整理好后更新，主要还是不同招聘的具体机制未实现


### 9. Game

Game类，定义了游戏的控制逻辑

***

#### properities:

##### 1. music

背景音乐..

***

#### functions:

##### 1. void pause()

分别调用`PersonControl`,`Date`,`Account`,`ProjectGenerator`的`pause`方法

##### 2. void resume()

分别调用`PersonControl`,`Date`,`Account`,`ProjectGenerator`的`resume`方法

##### 3. onload()

初始化时：

1. 把人物信息读入，并调用`PersonGenerator`的`init`方法
2. 把项目信息读入，并调用`ProjectGenerator`的`init`方法
3. 调用`resume`
4. 播放`music`

##### 4. 关于save和load各种方法需要等接下来验证正确后再补上




## 二.loding场景api：

### 1. SceneControl

#### 1.void startGame()

开始一局新的游戏

#### 2. void continueGame()

读取文件，并继续游戏


