## 一.Game场景api：


### 1. ProjectGenerator（个人感觉这是一个单例对象）

#### properties:

##### 1. Project projects_[N]

保存了上次产生的 `N` 个任务的信息，一开始是 `null`，一旦调用一次 `createProject` 后可能更新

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

根据即将定好的游戏机制，产生适宜难度和报酬的三个任务

##### 5. generateProject() （这个方法暂定为这样，因为游戏机制还不确定）
返回一个新的任务



### 2. Project

#### properties:

##### 1. 需要达到的两个标准(object require_)：

UI的优劣程度(`number require_.ui`)，   
功能的优劣程度(`number require_.func`),   

（暂定）

在具体实现时，因为cocos creator的type中不允许是自己定义的object，故这里只能分开写：

`requireUi_`

`requireFunc_`


##### 2. 目前达到的两个标准(object current_)：

目前UI的优劣程度(`number current_.ui`)，   
目前功能的优劣程度(`number current_.func`),   
（暂定）

同上，分别为

`currentUi_`

`currentFunc_`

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

这个项目最长几天需要完成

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

利用参数`project`初始化this的属性，其中主要设置：

		this.setCategory(project.category);
        this.setRequire(project.require);
        this.setDeadline(project.deadline);
        this.setReward(project.reward);
        this.state_=projectstate.notReceived;
##### 20. getContent()


##### 21. setContent(string content)

set这个project的工作描述，

### 3. Company

#### properties:

##### 1. Account account_

自己的会计部门，负责资金的管理和记录

##### 2. PersonControl personControl_

自己的人事部门，负责人员的雇佣，解雇，培养，工作

##### 3. Project project_

考虑到如果你在做一个项目，那么就不能做另一个项目，所以这里我把这个属性设置为一个

多个项目以后有时间好好规划后再拓展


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

#### properties:

##### 1. gold_

表示当前的资金

##### 2. records_

表示资金流动记录（待考虑）

#### functions:


##### 1. void profit(number num， string cause)

gold_+=num;

同时记录下cause

##### 2. boolean expend(number num,string cause )

计算`gold_-num`

1. 如果结果小于0，那么结合可能的UI提示信息，并return false
2. 如果结果大于等于0，那么记录下相应的cause，并return true

##### 3. boolean isEnough(number num)

判断当前资金`gold_`是否够`num`的支出，仅仅是判断而不会影响自己的`gold_`

##### 3. update(dt)

随时更新相应的label为当前的金钱





### 5. PersonControl

相当于人事部吧

#### propertites:

##### 1. 职员数组 persons_[]

当前员工的数组

##### 2. 当前员工数量 currentNum_

当前有多少员工

##### 3. 当前最大员工数量 maxNum_

当前最多可以有多少员工


##### 4. 所属公司（考虑到公司已经是个全局组件了，可以不要这个属性，但是考虑到之后的扩展，这里加上也行）

##### 5. boolean flag_

是否在工作状态,默认值为false，表示不在工作状态

（这个状态主要用于update时的判断）

##### 6. 要做的 Project project_



#### functions:

##### 0. boolean canHire(Person person)

目前的逻辑就是，如果已经满了，那么返回false，没有满返回true
（之后可能加入某些人物雇佣的特殊条件，故目前需要拿待雇佣的person作为参数）

##### 1. boolean hire(Person person)

@require：自己的列表中没这个person；且这个person合法；
且当前没有达到最大人数

@modify:this

@effect:

判断是不是人员已满：

1. 如果当前已满，那么可以提示一些信息，并返回false
2. 如果没满，那么增加这个员工并返回true

##### 2. fire(Person person)

@require: 自己的列表中有这个员工且在这个person合法

从数组中去掉这个员工，返回true

##### 3. void work(Project project)

表示要开始做这个项目

更新自己要做的`project_`；

调用每个员工的`work`;

设置自己的`flag`为true;

##### 4. stop()

设置自己的`flag`为false;

调用每个人的`stop`;

（这里不把`project_`设为null了，因为`project_`一直都是先赋值，后使用的，改变`flag`的只有`work`，而`work`中一定会更新`project_`）

##### 5. void commit()

遍历所有员工，调用每个人的commit方法;

然后判断当前`project_`是否已经完成：

1. 如果当前项目已经完成了，那么先调用自己的`stop`方法，并直接调用`projectGenerator`的`finishProject`方法（因为`projectGenerator`的全局性，这里不需要通过Company来传递了）;
2. 如果当前项目并未完成，那么判断：
	1. 如果当前项目已经逾期，那么我们先调用自己的`stop`方法，并调用`projectGenerator`的`failProject`方法（我们的公司是个诚实的公司...原来是想着让`projectGenerator`来判断，但是那样`projectGenerator`需要一直检查，不如在这里让公司自己判断项目是不是逾期，逾期自动触发相应逻辑）
	2. 如果还没有逾期，那么什么都不做

##### 6. showPersons()

返回所有person的信息，这里可以自己选择合适的形式



##### 7. update()

每隔一段时间（待确定多长），判断如下逻辑；

1. 如果当前状态`flag`为false，表示不工作，什么也不做（或许这里可以用于加上动画的控制）
2. 如果当前状态`flag`为true，那么调用自己的`commit`方法；
3. 并执行paySalary()

##### 8. paySalary()

如果当前时间是某个月1号，那么支付当前每个人的工资（这里也别用事件触发了，就直接依次调用Account的expend(person.getSalary(),"xxx工资支付")）就好吧

##### 9. train(person,type)
@require:type 必须是`{"art","manage","coding"}`中的一种

具体的游戏机制还需要，这里就先简单的实现：对于某个person，提升他的某种ability，即调用`changeAbility(type,num)`

##### 10. onload()

需要在一开始初始化时提前init两个人物出来

##### 11. isWorking()

是否在工作状态，返回this.flag_即可




### 6. Person

#### properties:

##### 1. 描述一个人能力的3个属性(object ability_):

都是整数：

编程能力 ability_.coding

管理能力 ability_.manage

艺术能力 ability_.art

（暂定）

具体实现时，属性分别为：

`abilityCoding_`

`abilityManage_`

`abilityArt_`

##### 2. 薪资 salary_

一个人每个月需要的工资

##### 3. 状态 state_

这个人目前的状态，可能有：①闲着②工作③放假

状态与这个人物表现出的动作有关

##### 4. 所属公司 company_

引用，这个人所属的公司

##### 5. 正在做的任务 project_

##### 6. 雇佣金 employMoney_

雇佣这个人时需要的金钱

##### 7. 名字 name_

##### 8. 职业 profession_


#### Functions:

##### 1. getCommit()

(就是因为这个函数我们需要让每个人知道他们在做什么项目)

根据这个人的能力值，获得他在一段时间（这里还有待商榷，需要确定职员对项目每隔多长时间贡献一次）内可以对项目的属性贡献多少（这里的算法涉及到人员的能力->对项目属性的贡献 这个转化算法，这关系到可玩性，所以需要一起商量）

而且要根据project当前已经达到的点数来确定自己的贡献值，对于已经达到目标的属性不需要增加了


##### 2. commit()

先通过this.getCommit() 获得自己可以做的贡献点数

然后通过project.augment()方法增加对应的点数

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

##### 10. changeAbility(type,num)

提升`type`方面属性`num`点

##### 11. init(person)

根据参数person的相关信息初始化一个人物，后面的人物信息的读档恢复也可能用这个



### 7. Date

存储当前的日期

#### properties:

##### 1. number time_

以天为单位的日期，初始为0，每隔speedPerday增加1

##### 2. number speedPerday_

每隔多少帧增加一天,在设置游戏速度可能会用到，会设置正常和较快两个档位

##### 3. number count_

距离上次日期更新后过了多少帧

#### functions:

##### 1. void updateDate()

time_+=1

当遇到每个月第一天就发出员工工资支付事件

##### 2. number getDate()

return time_

（经过测试，update的执行顺序是按照场景中的结点从上到下，从父到子依次执行的，所以我这里把Date组件放在最前面）

##### 3. update()
```
count_+=1;

if(count_ >= speedPerday)

	updateDate()
	
	count_=0
```
##### 4. string getDate()

return 以某种格式的日期，供UI使用

##### 5. TODO: 日程调用，统领所有每帧运行的函数



### 8. PersonGenerator

人才市场吧算是

#### properties:

##### 1.  Person persons_[]

可供选择的人员数组

（现在先固定可选人员，之后会增加不同档次的人才市场）

##### 2. number level_
当前人才市场等级

##### 3. number cost_

招募一次所需要的花费



#### functions:

##### 1. showPersons()

返回每个person的信息，供UI显示

##### 2. removePerson(Person person)

在用户点击`雇佣`按钮后，会触发这个函数

调用Company的hire方法，

1. 如果返回true，那么就在自己的列表中去掉这个person
2. false可能有信息的提示，具体再定

##### 3. addPerson(Person person)

在用户点击`解雇`按钮后触发这个函数

调用Company的fire方法，

1. 如果返回true。那么就把这个person加入到自己的列表中

##### 4. init()

根据当前这个人才市场的level，初始化它的person数组等数据


### 9. Game
Game类，定义了游戏的控制逻辑

#### 1. void pause()
调用cc.director.pause()方法来实现暂停

#### 2. void resume()

调用cc.director.resume()来实现游戏继续

#### 3. void save()

保存当前的游戏状态数据到一个文件中，但具体细节需要实现后再定义

### 10. PGControl

控制各个projectGenerator，以后会实现依次开放不同等级人才市场，现在就全部开放




## 二.loding场景api：

### 1. SceneControl

#### 1.void startGame()

开始一局新的游戏

#### 2. void continueGame()

读取文件，并继续游戏


