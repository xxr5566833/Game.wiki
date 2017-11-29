###  PersonControl

相当于人事部吧

***

#### propertites:

#####  职员数组 persons_[]

当前员工的数组

#####  当前员工数量 currentNum_

当前有多少员工，初始为0

#####  当前最大员工数量 maxNum_

当前最多可以有多少员工，暂时设置为5

#####  boolean flag_

是否在工作状态,默认值为false，表示不在工作状态

#####  当前在做的 Project project_

只有在`flag_`为true时，这个属性才有意义

***

#### functions:

#####  boolean canHire()

目前的逻辑就是，如果已经满了，那么返回false，没有满返回true


#####  boolean hire(Person person)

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

##### Person fire(Number index)

@require: `index`和当前`persons_`数组的其中某个`person`元素的`index_`相等

遍历`persons_`，由`index`找出这个员工

1. 如果找到了，从`persons_`中去掉这个员工，`currentNum_`自减1,返回这个员工
2. 没找到，返回`null`

#####  void work(Project project)

表示要开始做这个项目

更新自己要做的`project_`；

调用每个员工的`work`;

设置自己的`flag`为true;

#####  stop()

设置自己的`flag`为false;

调用每个人的`stop`;

（这里不把`project_`设为null了，因为`project_`一直都是先赋值，后使用的，改变`flag`的只有`work`，而`work`中一定会更新`project_`）

#####  void commit()

1. 如果`flag_`为false，表示不在工作状态，直接return

如果`flag_`为true

遍历所有员工，调用每个人的commit方法;

然后判断当前`project_`是否已经完成：

1. 如果当前项目已经完成了，那么先调用自己的`stop`方法，并直接调用`projectGenerator`的`finishProject`方法
2. 如果当前项目并未完成，那么判断：
	1. 如果当前项目已经逾期，那么我们先调用自己的`stop`方法，并调用`projectGenerator`的`failProject`方法
	2. 如果还没有逾期，那么什么都不做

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

#####  isWorking()

是否在工作状态，返回`this.flag_`即可

#####  void pause()

`unschedule` `commit`方法和`paySalary`方法

#####  void resume()

`schedule` `commit`方法和`paySalary`方法 ，频率为1s

#####  getProject()

返回`project_`
