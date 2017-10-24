### 设计产生的整体思路：

下面定义昨晚7点多的会议是第一次会议，之后我们四个人讨论的是第二次会议。

昨天晚上第一次最后我们确定了我们的大致的功能实现目标：

借鉴开罗游戏的《游戏发展国》：

1. 实现员工的雇佣，解雇，培养等
2. 实现项目的产生，接受，完成，结算等
3. 还有资金的赚和赔

以上是我们在第一次会议最后确定的简单框架。

之后在第二次会议中，我们又在这个基础上仔细的讨论了具体要实现的功能细节以及如何实现的细节，我们在讨论时的思路是这样的：

1. 根据第一次会议的那三点，我们可以先把这个游戏的第一个场景给大致的描述出来。（见附图）

2. 考虑到我们是第一次接触这里，所以目前仅仅就考虑第一次会议的那几个基本功能。（经过讨论后发现这几个基本功能细节也很多）所以我们在具体功能设计时，完全就是通过“实现这个场景里各个组件的具体功能”这个思路来思考该设计哪些功能。这里我们把设计先分为**UI**和**游戏内逻辑**

3. **UI功能**的大致描述，我们可以从这个场景的左上角到右下角扫描一遍要实现的功能，同时定义UI功能是指：
	1. 日期（即记录游戏内部的时间）的表示和自动增加
	2. 金币的表示和自动增加
	3. 我们可能需要一些对话框用来：①新手引导②随机事件的触发等
	4. 员工的状态表示（这里我们可以定义员工有多个状态：①闲着，即随时准备工作②工作中③放假或者休息），这里的状态表示具体是指要根据员工的状态让他能做出不同的动作，比如工作中会敲键盘，闲着会左顾右盼，放假会离开，放完假会回来等。
	5. 员工可能的随机事件等
	6. 接下来就是菜单栏了，在《开罗游戏》中，菜单栏是点击弹出并暂停游戏，这里我们可以借鉴它的做法，或者我们可以自己设计一种表现形式。但不管怎样，菜单栏和子菜单栏的按钮交互要设计好
	7. 然后在点击菜单栏的某个选项，比如点击了“开发”栏中的“接受外包任务”这个选项后，我们需要弹出一个框，其中包含每个可接受任务的相关信息，并且提供“接受”和“关闭”按钮供点击，所以这种**触发具体功能**的UI框也需要设计，再举个例子就是在点击“职员”的“解雇”后会提供包含所有职员的信息框，并提供“解雇”按钮。总之就是这种触发具体功能的UI框也是需要设计的。
	7. 状态栏的实现。在这里状态栏就是指《开罗游戏》中的最下方的状态栏，可以记录当前进度，全年受益等等信息

所以我觉得大致的UI功能是上面这些了，大家有什么意见可以补充或者有什么不明白的地方说出来。

4. **游戏内部逻辑**的大致描述，其实我设计游戏内部逻辑的思路就是：通过实现之前UI的内部游戏逻辑就好，所以下面叙述游戏内部逻辑的思路也是这样：
	1. 左上角的日期具体实现：我们游戏内部需要有一个**全局的单一的****日期类**来记录游戏内部的时间
	2. 右上角的资金具体实现：我们游戏内部可能需要有一个类似于**会计类**来管理公司的资金的流动，资金的流动其实之前也总结了，目前支出就是员工的工资或者还可能用于职员的培养，收入就是外包，并且可以把资金流动记录下来后面其他功能实现可能会用到
	3. 职员在不同状态下的不同行为：比如职员在“工作”状态下，肯定需要实现相应的工作方法，在《开罗游戏》里的表现就是会给当前的项目增加点数。还有就是职员在不同状态之间的转换方法等。这些我觉得可能需要**职员类**和**职员管理类**共同完成。
	4. 菜单栏中“开发”的具体实现：我们肯定需要**任务产生类**来根据当前公司状态和公司之前的“开发经验”产生适合的任务。同时肯定也有**任务类或者说是项目类**来描述一个任务对象，会有相应的目标，截止时间，报酬等属性。
	5. 菜单栏中“职员”相关按钮的具体实现：
		1. 职员雇佣：职员雇佣的具体步骤是：①**人才市场类**（目前先这么叫）提供可选的职员②我们选定某个职员后就把它加入到我们的**职员管理类**中作为公司的一员
		2. 职员解雇：这个用**职员管理类**提供具体的方法就好
		3. 职员培养：这个我觉得可以让**职员管理类**提供相应的方法就可以吧

	6. 菜单栏中“设置”相关按钮的实现：
		1. 可能需要设置相关音乐声音大小，音效，游戏速度等等，所以可能需要一个全局的**游戏控制类**来控制所有的音乐大小，游戏速度等等
		2. 可以把玩家的成就记录放这里，这个优先级不高
		3. 可以设置一个“存档”功能，不过还没想好存档的具体实现
		
到现在我们其实就粗略的实现了对UI和游戏内部两大逻辑的分析，但是之前也说了上面分析的思路是按照：从需要实现的初始场景的左上角到右下角扫描一遍，分析出所有需要的UI和对应游戏内部逻辑。所以我们还没有细致的考虑很多功能的具体代码实现和各个类之间的依赖关系，还没有考虑类之间的耦合性问题。所以下面的思路着重从这些方面来描述设计。

<<<<<<< HEAD
##接下来是目前想清楚的api文档

### 1. ProjectGenerator
=======


### 1. ProjectGenerator（个人感觉这是一个单例对象）
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce

#### properties:

##### 1. Project projects_[N]

<<<<<<< HEAD
保存了上次产生的 `N` 个任务的信息，一开始是 `null`，一旦调用一次 `createProject` 后更新，所以 `ProjectGenerator` 不仅可以产生任务还会负责监管任务，就好比自己有一个外包项目需要交给外包公司来做，那么自己需要监视外包公司是否及时完成

#### functions:

##### 1. void createProject()

首先遍历自己的 `projects_` 数组：

1. 对于每一个 `project` ，如果是 `null` ，就需要全部重新产生。

2. 如果 `projects_` 数组中都是未被接受过的，那么就不更新。

3. 如果有 `project` 是已被接受且成功或者失败了，那么全部重新产生。

具体的产生逻辑：根据对这个公司的评价，产生适合它的N个档次的任务，并存到自己的属性中，供UI界面显示以及之后的选择。

（这个关系到游戏玩法的设计，具体的评价逻辑尚未确定）


##### 2. void failProject(Project project)

设置这个`project`对应的项目的`state`为`已接受但未完成`;

设置这个`project`对应项目的完成时间；

降低对这个公司的能力的评价（这里具体逻辑还没定）；


##### 3. void finishProject(Project project)

根据这个 `project` 返回这个任务的报酬，并调用公司的；

同时设置这个 `project` 对应的标志位为被接受且已完成;

设置这个`project`对应项目的完成时间

同时会增加这个这个 `project` 对应公司的评价;


### 2. Project

#### properties：

##### 1. 需要达到的三个标准(object require_)：

以下都是整数，同时最好是用个结构体放在一起操作。
=======
保存了上次产生的 `N` 个任务的信息，一开始是 `null`，一旦调用一次 `createProject` 后更新，所以 `ProjectGenerator` 不仅可以产生任务还会负责监管任务，就好比自己有一个外包项目，自己需要监视外包公司是否及时完成

#### functions:

##### 1. void createProject(Company company)

首先遍历自己的 `projects_` 数组，对于每一个 `project` ，如果是 `null` ，就需要产生，如果 `projects_` 数组中都是未被接受过的，那么就不更新。

如果有个 `project` 是已被接受且未完成，那么不会更新。如果有 `project` 是已被接受且成功或者失败了，那么都会产生新的三个任务。

根据公司能力评价，产生适合它的高/中/低三档任务（高、中、低都是相对于公司的**"能力"**而言的。这里评价公司状况的标准，以及如何根据这个标准产生任务还需要商量，昨天讨论是用这个公司每天能贡献的项目点数来表示），并存到自己的属性中。


##### 2. void observeProject()

每隔一段时间遍历每一个任务，如果这个任务的状态是已接受但未完成，那么就看当前日期并判断是否已经逾期，如果逾期，那么会调用惩罚这个项目对应公司的方法，并把这个任务状态设置为被接受却失败了

##### 3. void stopProject(Project project)

通知公司停止对这个项目的开发,降低对这个公司的能力的评价（这里具体逻辑还需细想）

##### 4. void rewardProject(Project project)

根据这个 `project` 返回这个任务的报酬，同时设置这个 `project` 对应的标志位为被接受且已完成，同时会增加这个这个 `project` 对应公司的评价

### 2. Project

#### properties:

##### 1. 需要达到的三个标准(object require_)：

以下都是整数。
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce

UI的优劣程度(`number require_.ui`)，   
功能的优劣程度(`number require_.func`),   
BUG的数量(`number require_.bugnum`).

<<<<<<< HEAD
（有没有更好的属性推荐？）

=======
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce

##### 2. 目前达到的三个标准(object current_)：

以下都是整数。


目前UI的优劣程度(`number current_.ui`)，   
目前功能的优劣程度(`number current_.func`),   
目前BUG的数量(`number current_.bugnum`).

<<<<<<< HEAD
##### 3. 状态位(eState state_)

一个项目目前自己有这么几种状态：

1. 已产生但未被接受 对应0
2. 被接受且尚未完成 对应1
3. 被接受已经被完成 对应2
4. 被接受却失败 对应3

相应的枚举变量`eState`已经定义在了相应的文件中

##### 4. 种类(string category_)

供以后扩展，现在可以先不考虑具体逻辑
=======
##### 3. 状态位(number state_)

一个项目目前自己有这么几种状态：①已产生但未被接受②被接受且尚未完成③被接受已经被完成④被接受却失败

##### 4. 种类(string category_)

属于哪一类
（可能有的种类之后再确定）
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce

##### 5. 报酬(number reward_)

这个项目的酬金

##### 6. deadline(number deadline_)

<<<<<<< HEAD
这个项目最长几天需要完成
=======
这个项目最长几周完成
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce

##### 7. 所属公司(Company company_)

这个项目被交给哪个公司完成
<<<<<<< HEAD

##### 8. 接受时间(number receiveDay_)

现在规定时间按天为单位，所以这里需要记录下来接受时在第几天

##### 9. 完成时间(number finishDay_)

记录下完成时在第几天，可以提供给评价公司成绩时使用，或者记录时使用

=======
（这里正在考虑要不要把公司作为一个全局单一对象，这样每个项目所属公司就是确定的，但是考虑到可扩展性，这里加了这个属性）
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce

#### Functions:

##### 1. void augment(string attribute, number increment)

<<<<<<< HEAD
@require：attribute 属于{`"ui"`,`"func"`,`"bugnum"`}之一，表示要增加的属性的类型；increment >=0 表示增加的数值；

attribute对应的属性增加相应的数值
=======
输入要求：attribute 属于{`"ui"`,`"func"`,`"bugnum"`}之一，表示要增加的属性的类型；increment >=0 表示增加的数值

效果：attribute对应的属性增加相应的数值，而且判断该项目是否已经达到标准，达到则调用finish
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce

##### 2. boolean isFinished()

根据当前的三个属性的值和目标值判断是否已经完成

<<<<<<< HEAD
##### 3. boolean isOverdue()

根据当前时间和项目被接受时间判断是否已经逾期

##### 4. 这里省去各种各样的set方法和get方法，方法的名字就遵循set/get+属性名，但注意方法名字没有后面的那一个`-`


=======
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce

### 3. Company

#### properties:

##### 1. Account account_

自己的会计部门，负责资金的管理和记录

##### 2. PersonControl personControl_

自己的人事部门，负责人员的雇佣，解雇，培养，工作

<<<<<<< HEAD
##### 3. Project project_

考虑到如果你在做一个项目，那么就不能做另一个项目，所以这里我把这个属性设置为一个

多个项目以后有时间好好规划后再拓展
=======
##### 3. PersonGenerator personGenerator_

##### 4. Project projects_[]

当前待完成的project，当一个project完成或者逾期后，会设置其为null
2当从任务产生类那里接受一个project后，会设置其为对应任务
(考虑标志完成而不是设置为 `null` ？信息之后可能会用到)

##### 4.
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce


#### functions:

##### 1. receiveProject(Project project)
<<<<<<< HEAD

@require:project!=null && project.repOK()(这个project合法)

在用户选中了一个任务，并点击了`确定`按钮后，会触发这个方法；

设置`project`的开始时间，改变其状态为`已接受但未完成`

设置`project_`为`project`；
 
调用 `personControl_` 的 `work` 方法开始工作；

##### 3. boolean profit(number num, string cause)

调用`account_`的profit方法

##### 4. boolean expend(number num, string cause)

调用`account_`的expend方法




##### 5. boolean hire(Person person)


调用 `personControl_` 的`hire`，如果返回 `false` ，那么雇佣失败，返回 `false`
如果雇佣成功，那么返回`true`

##### 6. boolean fire(Person person)

调用 `personControl` 的 `fire`，这里可以增加相应的提示信息，
=======
1. 使 `projects_` 包含 `project`
2. 调用 `personControl_` 的 `work` 方法开始工作

##### 2. submit(Project project)

提交任务，调用 `projectGenerator` 的reward方法获得报酬，并交给会计类来处理，

##### 3. stop(Project project)

通知 `personControl_`停止工作，

##### 4. hire(Person person)

调用 `personControl_` 的hire，如果返回 `false` ，那么雇佣失败，返回 `false`
如果雇佣成功，那么调用PersonGenerator 的remove方法

##### 5. fire(Person person)

调用 `personControl` 的 `fire`，并调用 `PersonGenerator` 的 `add` 方法（这里有些问题，按理来说不能在公司中调用 `PersonGenerator` 的方法）
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce





### 4. Account

会计类负责账单的记录和资金管理

#### properties:

<<<<<<< HEAD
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

=======
##### 1. gold

表示当前的资金

##### 2. records

表示资金流动记录（待考虑）

##### 3. 

#### functions:

##### 1. 资金的增减方法

增和减方法的参数不仅有增减的数量还有相应的种类参数，表示这次收入/支出是那一类，所以可能需要提前定义相应的枚举变量 

##### 1. void profit(number num)

gold_+=num

##### 2. void expend(number num )

gold_-=num
（这里需要考虑很多）

##### 3. number getGold()

return gold

##### 4. onload()

在一开始要加上对发工资事件的响应，扣去相应的金钱
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce




### 5. PersonControl

相当于人事部吧

#### propertites:

##### 1. 职员数组

当前员工的数组

##### 2. 当前员工数量

当前有多少员工

##### 3. 当前最大员工数量

当前最多可以有多少员工

<<<<<<< HEAD
##### 4. 所属公司（考虑到公司已经是个全局组件了，可以不要这个属性，但是考虑到之后的扩展，这里加上也行）

##### 5. boolean flag

是否在工作状态,默认值为false，表示不在工作状态

（这个状态主要用于update时的判断）
=======
##### 4. 所属公司

##### 5. 是否在工作状态 boolean flag
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce

##### 6. 要做的 Project project 



#### functions:

##### 1. boolean hire(Person person)

<<<<<<< HEAD
@require：自己的列表中没这个person且这个person合法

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



##### 6. update()

每隔一段时间（待确定多长），判断如下逻辑；

1. 如果当前状态`flag`为false，表示不工作，什么也不做（或许这里可以用于加上动画的控制）
2. 如果当前状态`flag`为true，那么调用自己的`commit`方法；

=======
雇佣这个员工

如果当前已满，那么返回false
如果没满，那么增加这个员工并返回true

##### 2. fire(Person person)

从数组中去掉这个员工

##### 3. work(Project project)

开始做这个项目

0. 设置自己的project
1. 调用每个员工的work
2. 设置自己的flag为true

##### 4. stop()

设置project为null

调用每个人的stop

##### 5. commit()

调用每个人的commit方法

结束后检查这个任务是不是已经完成，

如果已经完成，那么执行submit，并stop这个project


##### 6. submit()

调用公司的submit提交任务

##### 7. renew()

如果当前处于工作状态，那么调用自己的commit()
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce

### 6. Person

#### properties:

##### 1. 描述一个人能力的6个属性(object ability_):

都是整数：

编程能力 ability_.coding

管理能力 ability_.management

架构能力 ability_.structure

测试能力 ability_.test

艺术能力 ability_.art

创新能力 ability_.creativity

（具体拿什么属性表示一个人的能力还有待商榷）

##### 2. 薪资 salary_

一个人每个月需要的工资

##### 3. 状态 state_

这个人目前的状态，可能有：①闲着②工作③放假

状态与这个人物表现出的动作有关

##### 4. 所属公司 company_

引用，这个人所属的公司

##### 5. 正在做的任务 project_

引用

#### Functions:

##### 1. getCommit()

(就是因为这个函数我们需要让每个人知道他们在做什么项目)

根据这个人的能力值，获得他在一段时间（这里还有待商榷，需要确定职员对项目每隔多长时间贡献一次）内可以对项目的属性贡献多少（这里的算法涉及到人员的能力->对项目属性的贡献 这个转化算法，这关系到可玩性，所以需要一起商量）

而且要根据project当前已经达到的点数来确定自己的贡献值，对于已经达到目标的属性不需要增加了

(如何输出出去？)

##### 2. commit()

先通过this.getCommit() 获得自己可以做的贡献点数

然后通过project.augment()方法增加对应的点数

##### 3. work(Project project)

表示要开始工作了，设置当前 `project_`，设置自己的工作状态

##### 3. setState(state)

设置自己的状态为对应状态

##### 4. stop()

1. 设置自己的状态为闲着
2. 设置自己的 `project` 为 `null`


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

<<<<<<< HEAD
（经过测试，update的执行顺序是按照场景中的结点从上到下，从父到子依次执行的，所以我这里把Date组件放在最前面）

=======
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce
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

<<<<<<< HEAD
（现在先固定可选人员，之后会增加不同档次的人才市场）

=======
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce
##### 2. 


#### functions:

##### 1. showPersons()

<<<<<<< HEAD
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


##下面简单说一下现在需要先实现的两个大功能的流程：

###一个任务产生->完成的过程

1. 用户点击`开发`后，会触发`projectGenerator.createProject()`方法，显示在相应UI上（可以自己先写个简单的UI检测正确性）
2. 用户选择了适合的任务后，会触发`company.receiveProject()`方法，这个方法会调用`personControl.work()`方法设置相关标志位，就开始工作了
3. 之后的每隔一段时间的update都会调用`presoncontrol.commit`方法，在每个commit的逻辑自己看吧

###人员的雇佣和解雇
1. 用户点击`雇佣`后，会展示出人才市场的各个职员的信息，
2. 用户选定某个人员并决定雇佣后，会触发`personGenerator.removePerson()`的方法

1. 用户点击`解雇`后，会展示出自己所拥有的职员，
2. 用户选定某个人并决定解雇后，会触发`personGenerator.addPerson()`方法

###最后想说的是
大家都仔细审核相关的逻辑对不对，如果有需要改动的地方，那么在群里讨论一下

我个人觉得在开发时是需要遵守设计文档
1. 如果文档有错或者你有可以改进的地方，需要提出来，然后先改动相关文档，当审核没问题后再开发
2. 如果文档没错我觉得尽量按照文档来，这样别人不需要看代码，看文档就知道代码什么样了。





=======
展示出可以选择的person

##### 2. addPerson(Person person)

某个被炒鱿鱼的会重新加入到人才市场

##### 3. removePerson(Person person)

这个人被雇佣走了就会把他从人才市场中删除
>>>>>>> f802ebc656cc883ded2b5a776da5edf613bd84ce



