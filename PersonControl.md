###  PersonControl

相当于人事部吧


#### propertites:

#####  职员数组 persons_[]

当前员工的数组

#####  当前员工数量 currentNum_

当前有多少员工，初始为0

#####  当前最大员工数量 maxNum_

当前最多可以有多少员工，暂时设置为5

##修改 删去flag_ 新增projectGroups_

#####  当前在做的 ProjectGroup[] projectGroups_

项目组数组，表示当前正在 开发/销售/维护的项目组

##### 

#### functions:

#####  boolean canHire()

return `this.currentNum_` < `this.maxNum_`

##修改

#####  boolean hire(Person person)

@require：自己的列表中没这个person；且这个person合法；
且当前没有达到最大人数

@modify:this

@effect:

判断是不是人员已满：

1. 如果当前已满，那么返回false
2. 如果没满，那么：
	1. 判断`Account.enoughThenExpend(person.getEmployMoney())`
		1. 是`true`，那么
			1. `currentNum_`增加1
			3. `persons_`中包含`person`
			4. 返回`true`
		2. `false`，then return `false`
	
## 修改
##### Person fire(Number index)

@require: `index`和当前`persons_`数组的其中某个`person`元素的`index_`相等

遍历`persons_`，由`index`找出这个员工`person`

遍历`this.projectGroups_`，每一个记为`group`，调用`group.removeDevelopPerson(person)`

从`persons_`中去掉这个员工，`currentNum_`自减1，返回这个员工

##修改
#####  void begin(Project project, Persons persons)

表示要开始做这个项目,初始化项目组

+ new 一个`ProjectGroup` 实例`group`
+ 调用`group.begin(project,persons)`
+ 让`this.projectGroups_`包含`group`

## 修改
#####  void stop(PersonGroup group)
解散这个组

+ 调用`group.stop()`
+ 让`this.personGroups_`中不再包含`group`


##修改
#####  void develop()

每个组都开发

遍历`this.projectGroups_`，设置每一个元素是`group`

+ 调用`group.develop()`

### （待定）
##### void finish()
(这里只能想到用instanceof，因为委托开发和独立开发在功能点数完成后要做的实在差的太多了 )

检查项目是否完成，如果已完成那么解散

遍历`this.projectGroups_`，设置每一个元素是`group`
+ 判断`group.isFinished()`
	+ 如果是`true`，那么判断`group.isConsign()`
		+ 如果是`ConsignProject`实例，那么将当前group打上标记（或者其他方法记录），并调用`projectGenerator.finishProject(group.getProject())`
		+ 如果是`YourOwnProject`实例，这里逻辑还没想好

	+ 如果是`false`，那么判断`group.isOverdue`
		+ 如果是`true`，那么说明一定是`ConsignProject`实例，那么直接调用`projectGenerator.failProject(group.getProject())`，并给group做标记

把所有做标记的`group`，调用`this.stop(group)`

##### void work()
表示每过一段时间需要做的事情，包括开发，销售，维护，测试等等

遍历`this.projectGroups_`，设置每个元素是`group`

+ 调用`group.develop()`
+ 调用`group.finish()`
+ 未完待续	

#####  showPersons()

返回`persons_`


#####  paySalary()

（待定）

1. 如果当前日期余90不是1，那么return
2. 如果是1，那么计算自己的员工的总工资
	1. 如果为0，什么都不做
	2. 如果大于0，那么调用`Account`的`expend`方法，并输出提示信息
	
#####  onload()

需要在一开始初始化时提前init两个人物出来

##修改 删去isworking，目前不需要检查是否在工作状态，因为可以做多个工作


#####  void pause()

`unschedule` `this.work`方法和`paySalary`方法

#####  void resume()

`schedule` `this.work`方法和`paySalary`方法 ，频率为1s

#####  getProject()

返回`project_`
