###  Company

公司类

#### properties:


#####  Account account_

自己的会计部门，负责资金的管理和记录

##### PersonControl personControl_

自己的人事部门，负责人员的雇佣，解雇，培养，工作

#####  Project project_

考虑到如果你在做一个项目，那么就不能做另一个项目，所以这里我把这个属性设置为一个

多个项目以后有时间好好规划后再拓展

##### (新增) PlatForm platforms[]

目前已经解锁的开发平台


#### functions:

#####  receiveProject(Project project)

@require:project!=null && project合法

在用户选中了一个任务，并点击了`确定`按钮后，会触发这个方法；

设置`project`的开始时间，改变其状态为`已接受但未完成`

设置`project_`为`project`；
 
调用 `personControl_` 的 `work` 方法开始工作；

#####  boolean profit(number num, string cause)

调用`account_`的profit方法

#####  boolean expend(number num, string cause)

调用`account_`的expend方法


##### boolean hire(Person person)


调用 `this.personControl_.getComponent('PersonControl')` 的`canHire`：
1. 如果返回 `false` ，那么雇佣失败，返回 `false`
2. 如果返回 `true`，调用`this.account_`的`isEnough(person.getEmployMoney())`方法：
	1. 如果返回`false`，那么雇佣失败，返回`false`
	2. 如果返回`true`，那么执行`this.account_.getComponent('Account').expend(person.getEmployMoney())`，再执行`this.personControl_.getComponent('PersonControl').hire(person)`，最后返回`true`

#####  boolean fire(Person person)

调用 `personControl` 的 `fire`，这里可以增加相应的提示信息，

#####  showPersons()

调用`personControl_`的`showPersons`方法返回当前所有职员信息

#####  unlockPlatform(Platform platform)

`this.platforms_[]`中包含`platform`