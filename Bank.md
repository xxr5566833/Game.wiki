### Bank

银行类


#### properties

#####  double maxLoanMoney_

最大贷款金额

##### number maxLoanNum_

最多可以贷几笔款

#####  double outMoney_

借出的总金额（是这几笔贷款的原始金钱的和）

#####  double protectedLoanMoney_

负资产保护的金额，在你第一次达到负资产时，主动帮你支付这个数值的钱，但也仅限这一次

#####  Loan loans_[]

所有贷款都放在这个数组里

##### number currentLoanNum_

当前你申请了几笔贷款

***

#### functions:

#####loan[]	getLoans()

return `this.loans_`

##### double getMaxLoanMoney()

##### double  getOutMoney()

##### double getProtectedLoanMoney()

##### double getCurrentLoanNum()

##### double getRemainLoanMoney()

return `this.maxLoanNum_` - `this.outMoney_`

##### void increaseMaxLoanMoney()

最大贷款额度`this.maxLoanMoney_`肯定是需要随着游戏的进行而提高的，但是具体怎么提高还暂定

#### void applyLoan(number money)

在用户点击`申请`按钮后触发

@require: 由UI的滑动块保证`money`满足： `money > 0 && money <= this.maxLoanMoney_`

+ if `this.currentLoanNum_ >= this.maxLoanNum_ ` then UI提示达到了最大贷款笔数，return
+ else 
	+ 设置一个利率`interest`
	+ 设置一个截止日期`deadline`
	+ 根据`interest`,`deadline`,`money`初始化一个贷款对象:`loan.init(money, deadline, interest)`
	+ 把`loan`加入到`loans`
	+ 调用Account的`profit`方法，`profit(money,"贷款")`
	+ 调用UI相关，表示贷款成功
	+ return

#### void grow()

调用`this.loans_`的每一个元素的`grow()`

#### void pause()

`this.unshedule(this.grow)`

#### void resume()

`this.shedule(this.grow, 1)`

#### void demandLoans()

检查当前有没有截止时间到的贷款，如果有，那么自动扣除相应的金钱，且去掉这笔贷款的记录，如果还不起，那么GG

遍历`this.loans_`，假设每个元素为`loan`

+ if `loan.isExpiry()`
	+ if `loan.repay()`是false, 调用`game.gameover()`，表示GG
	+ else 说明成功还款，并弹出提示框，并给当前`loan`元素做标记
+ else 不做任何操作

遍历完后，把所有做了标记的`loan`元素从`this.loans`中去掉

这里之所以用标记而不是直接去掉这笔贷款，是因为如果直接去掉会影响原来数组的遍历，故先标记。当然最后`this.loans`中没有带标记的这些元素即可，具体实现自行处理

#### void repay(number index)

用户可以主动还款，在用户点击`还款`后，调用这个方法

@require: `index` >=0 && `index` < `this.loans.length`，即index是多笔贷款中的一笔贷款对应的下标

调用`this.loans[index].repay()`

+ if 返回false，那么说明当前钱不够还，弹出相应的提示信息

+ else 返回 true，那么说明当前钱够还，弹出相应的提示信息，并把这个`index`对应的元素从`this.loans`中去掉

#### void protect()
在发员工工资后达到负资产时触发这个方法，但仅限一次

+ if `this.protectedLoanMoney` > 0，then :①`Account.gold_`= `Account.gold_` + `this.protectedLoanMoney`②`this.protectedLoanMoney ` = 0 ③弹出提示信息
+ else 什么都不做