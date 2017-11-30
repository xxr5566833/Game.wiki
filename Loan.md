### Loan

贷款类，每一笔贷款可以抽象出一个类

#### properties:

#####  double originMoney_

这笔贷款初始的金钱数

#####  double interest_

这笔贷款的利率

#####  number deadline_

这笔贷款的最长多少天就需要归还

#####  number initDay_

这笔贷款是在哪一天被借出

#####  double currentMoney_

目前需要还款的数量


#### functions

#####  void init(double money, number deadline, double interest)

初始化这笔贷款:

`this.originMoney_` = `money`

`this.interest_` = `interest`

`this.deadline_` = `deadline`

`this.initDay` = `date.getDate()`

`this.currentMoney_` = `money`

#####  void grow()

按照利率公式，更新自己的 `this.currentMoney_`

#####  boolean isExpiry()
是否到期

 return `this.deadline_` + `this.initDay_` >= `当前天数日期`

##### double getOriginMoney()

##### double getInterest()

##### number getInitDay()

##### double getCurrentMoney()

##### bool repay()

表示还这笔贷款

+ if `! Account.isEnough(loan.getCurrentMoney())`，说明需要还款的金额超过了当前的资产，此时return false
+ else 说明当前资产足够还款，那么调用`Account.expend(loan.getCurrentMoney(), "还款")` 此时 return true



