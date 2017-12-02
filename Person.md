### 6. Person

人物类

#### properties:

#####  描述一个人能力的3个属性:

double 

`coding_` 编码能力
 
`science_`  科研能力

`art_`  艺术能力

`creativity_` 创造能力

`manager_` 管理能力

`business_` 商业能力

#####  double salary_

一个人需要的工资

#####  eState state_

这个人目前的状态，可能有：①闲着②工作③休息

状态与这个人物表现出的动作有关（后面加）

具体eState=cc.Enum({
    working : 0,
    free : 1,
    relaxing : 2

})

#####  雇佣金 employMoney_

雇佣这个人时需要的金钱

#####  名字 name_

#####  职业 profession_

#####  index_ 唯一标识码

#### Functions:



#####  develop(double manager, Number n, Project project)

表示开发工作，`manager`是项目开发组的最大管理能力最高的人的管理能力，`n`表示项目开发组的人数,`project`表示要开发的项目

按照下面的公式，计算增加的点数（不清楚可以查看游戏说明文档）

功能点增加：F = (1 / (`n` ^ (50 / (`manager` + 50)))) * (`this.coding_ / 10`) * (rand(0.9 , 1.1))

性能点增加：P = (1 / (`n` ^ (50 / (`manager` + 50))))  * (`this.science_ / 10`) * (rand(0.9 , 1.1))

体验点增加：E = (1 / (`n` ^ (50 / (`manager` + 50)))) * (`this.art_ / 10`) * (rand(0.9 , 1.1))

创意点增加：I = (1 / (`n `^ (50 / (`manager` + 50)))) * (`this.creativity_ / 10`) * (rand(0.9 , 1.1))

结算时还要考虑暴击

暴击：结算时有一定的概率产生暴击，产生暴击后该员工产生的点数会变为原来的暴击倍率倍。
 
暴击率 = `this.creativity_ `/(`this.creativity_ `+200)

暴击倍率 = 1+(5*sqrt(`this.science_ `))/100

再调用四次`project.augment(attribute,increase)`方法分别增加对应的点数

其中attribute是一个`eAttri`枚举变量，规定如下：

var eAttri = cc.Enum({
	function : 0,
	performance : 1,
	entertainment : 2,
	innovative : 3,
});


#####  begin()

`this.state_ = eState.working`


#####  stop()

1. `this.state_ = eState.free`


#####  setSalary(double salary) 和 getSalary()

#####  setEmployMoney(double money) 和 getEmployMoney()

#####  setName(string name) 和 getName()

#####  getAbility()和setAbility(object ability)

#####  getProfession()和setProfession(string profession)


#####  init(PersonInfo person)

根据`person`初始化自己相应的值,`PersonInfo`是初始人物的属性，具体规定在`PersonInfo`文件，因为目前人物还没设计详细，故这里先不管