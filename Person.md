### 6. Person

人物类

#### properties:

#####  描述一个人能力的3个属性:

具体实现时，属性分别为：

`abilityCoding_`

`abilityManage_`

`abilityArt_`

#####  薪资 salary_

一个人需要的工资

#####  状态 state_
（待定）

这个人目前的状态，可能有：①闲着②工作③放假

状态与这个人物表现出的动作有关

#####  所属公司 company_
（似乎根本不需要，删掉）

引用，这个人所属的公司

#####  正在做的任务 project_

#####  雇佣金 employMoney_

雇佣这个人时需要的金钱

#####  名字 name_

#####  职业 profession_

#####  index_ 唯一标识码

#####  supplicateLine 

这个名字以后可能要改.. 目前暂定为被解雇时的台词


#### Functions:

#####  getCommit(persons)

根据游戏策划给的公式得到它的贡献值

#####  commit(persons)
（暂定）

先通过`this.getCommit(persons) `获得自己可以做的贡献点数

然后通过`project.augment()`方法增加对应的点数

这里暂定`ui`和`func`这两个属性都加

#####  work(Project project)

表示要开始工作了;

设置当前 `project_`;

设置自己的工作状态为工作状态；


#####  stop()

1. 设置自己的状态为闲着

（这里人员的state与personcontrol的flag重复，之所以这样是为了以后设置人员的动画做准备，之后UI需要加上人员不同状态的不同动作，而且之后会加入`休息`状态，但是目前还没想清这块逻辑）

#####  setSalary(salary) 和 getSalary()

#####  setEmployMoney(money) 和 getEmployMoney()

#####  setName(name) 和 getName()

#####  getAbility()和setAbility(ability)

#####  getProfession()和setProfession(profession)

提升`type`方面属性`num`点

#####  init(person)

根据参数person的相关信息初始化一个人物