###  PersonControl

相当于人事部吧


#### propertites:

#####  Person persons_[]

当前员工的数组

#####  Number currentNum_

当前有多少员工，初始为0

#####  Number maxNum_

当前最多可以有多少员工，暂时设置为5

#####  PersonGroup[] projectGroups_

项目组数组，表示当前正在 开发/销售/维护的项目组


##### double credit_

信誉度，影响银行的贷款额度

##### 

#### functions:

##### void changeCredit(Number num)

num可以为正也可以为负

`this.credit_ += num;`

##### Number getCredit()

return `this.credit_ <= 0 ? 0 : this.credit_`

##### void addLimit()

可雇佣最大人数加1

#####  boolean canHire()

看当前人员是否已满

return `this.currentNum_` < `this.maxNum_` 


#####  boolean hire(Person person)

@require：自己的列表中没这个person；且这个person合法；
且当前没有达到最大人数

@modify:this

@effect:

判断是不是人员已满：

1. 如果当前已满，那么返回false
2. 如果没满，那么：
	1. 抛出事件`"MONEYCUT"`,force = false，判断返回值
		1. 是`true`，那么
			1. `currentNum_`增加1
			3. `persons_`中包含`person`
			4. 返回`true`
		2. `false`，then return `false`
	

##### Person fire(Number index)

@require: `index`和当前`persons_`数组的其中某个`person`元素的`index_`相等

遍历`persons_`，由`index`找出这个员工`person`

遍历`this.projectGroups_`，每一个记为`group`，调用`group.removePerson(person)`

从`this.persons_`中去掉这个员工，`currentNum_`自减1，返回这个员工


#####  void begin(Project project, Persons persons)

表示要开始做这个项目,初始化项目组,根据ui传入的project和persons参数

+ new 一个 ProjectGroup，记为`group`，设置`group.node = this.node`，即设置group的`node属性`为`PersonGenerator`
+ 调用`group.begin(project,persons)`
+ 让`this.projectGroups_`包含`group`

#####  void stop(PersonGroup group)

解散这个组

+ 调用`group.stop()`
+ 让`this.personGroups_`中不再包含`group`


##### void finish()

检查项目是否完成，如果已完成那么解散，专门对于委托开发任务设置的

遍历`this.projectGroups_`，设置每一个元素是`group`
+ 判断`group.isFinished()`
	+ 如果是`true`，那么判断`group.isConsign()`
		+ 如果是`ConsignProject`实例，那么将当前group打上标记（或者其他方法记录），并设置`event.detail.project = group.getProject()` ,`"PROJECTSUCCESS"`

	+ 如果是`false`，那么判断`group.isOverdue`
		+ 如果是`true`，那么说明一定是`ConsignProject`实例，那么设置`event.detail.project = group.getProject()`,`"PROJECTFAIL"`，并给group做标记

把所有做标记的`group`，调用`this.stop(group)`

##### void work()
负责每个项目组状态的改变以及具体的工作

遍历`this.projectGroups_`，设置每个元素是`group`

+ 调用`group.work()`工作
+ 调用`group.finish()`委托开发任务是否完成
+ 如果`group.isDevelopEnd()`，那么调用`this.evolve(group)`

（只有开发->测试这个阶段是可以自动完成的）

#####  showPersons()

返回`persons_`


#####  paySalary()

`"GETDATE"`获取日期，如果是30的倍数，那么

计算当前员工总工资，设置`event.detail.money ,event.detail.record = "付工资" 和 event.detail.force = true `,`"MONEYCUT"`
	
#####  void pause()

`unschedule` `this.work`, `paySalary`

#####  void resume(double time)

`schedule` `this.work`,`paySalary` ，频率为time


