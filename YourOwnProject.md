### YourOwnProject

独立开发的project

#### properties:

(平台，功能，技术和种类的数据结构规定分别在对应的文件中，目前它们只有属性，目前还没有方法)

##### PlatForm platform_

所属开发平台

##### Function[] functions_

所选的功能，可能会有多种功能

##### Technology[] techs_

所使用的技术，可能会使用多种技术

##### double budget_

最后预算

##### Number publishDay_

在第几天发布

##### double price_

最终定价

##### double m_

影响力，仅仅和project自身属性有关，初始为0

#### functions:

##### 重写 boolean isOverdue()

return `false`

对于独立开发项目，永远都不不会超过截止时间

##### void setPlatform(Platform platform)

设置自己的平台，并且预算增加

`this.platForm_` = `platform`

`this.budget_` += `platform.budget_`


##### void addFunction(Function func)

设置自己的功能，并且需要的点数增加

`this.functions_` 包含 `func`

`this.requireFuncion_` += `func.function_`

目前就是直接加，以后有了具体机制再说

##### void addTech(Technology tech)

设置自己的技术，并且需要的预算增加

`this.techs` 包含`tech`

`this.budget_` += `tech.budget_`


#####  boolean init(Platform platform, ProjectType[] types, Function[] funcs, string name, Technology[] techs)

根据玩家选择，设置相应的platform，type，function，name和technology

首先根据当前平台，技术的选择，计算最终的预算，记为`budget_`，设置好event属性，注意force=false,并分发`"MONEYCUT"`，获得返回值
如果是`false`，说明操作失败，返回`false`结束

如果为`true`，说明支付成功，执行下面：

+ `this.setPlatform(platform)`

+ 遍历 `types`，使用`this.addType()`方法，让`this.types_`和`types`包含的元素相同
+ 遍历`funcs`，使用`this.addFunction()`方法，让`this.functions`和`funcs`包含的元素相同
+ 遍历`techs`，使用`this.addTech()`方法，让`this.techs`包含和`techs`包含的元素相同

+ `this.setName(name)`
+ 发出事件获取当前日期，并调用`this.setReceiveDay(day)`
+ 返回 true

##### void setPublishDay(Number day)

`this.publishDay_ = day`

##### Number getPublishDay()

return `this.publishDay_`

##### double getExpectPrice()

根据`Ve = F * F / 1000`返回预期定价

##### void setPrice(double price)

`this.price_ = price`

##### void updateM(Number t)

t表示自软件发布以来经历的时间t

如果`this.m_ == 0`，表示是第一次更新，那么根据
`m = sqrt(7E + 3P) *F *(t + sqrt(I))/t `
`Ve = F * F / 1000 ， 其中Ve为预期定价 `
`m' = Ve * m / V ，其中 V 为定价，即this.price_,Ve即getExpectPrice()`, 
计算,this.m_ = m'

如果`this.m_ != 0`，那么按照`this.m_=f(p,t)*this.m_`，进行更新

但是目前f(p,t)公式还没有明确。

##### double getM()

return`this.m_`

##### Number getTimeFromPublish(Number nowday)

即公式中的t，从发布开始到现在过了多少天

return `nowday - this.publishDay_`