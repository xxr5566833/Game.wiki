###  Account

会计类负责账单的记录和资金管理

#### properties:

#####  double gold_

表示当前的资金

#####  records_	（待考虑）

表示资金流动记录

#####  negFlag_ 	（待考虑）

资产从正到负时设置这个标志位为`false`，从负到正就设置为`true`

***

#### functions:


#####  void profit(number num， string cause)

gold_+=num;

同时记录下cause

(待考虑)如果当前金钱达到了最大Number的十分之一，那么为了防止溢出就把当前金钱减半。

#####  boolean expend(number num,string cause )

计算`gold_ - num`

（待考虑）

1. 如果结果小于0，就把当前`gold_`设置为`gold_ - num`，
	1. 如果`negFlag_`是`false`那么提示相应信息，并置`negFlag_`为`true`，表示从正资产到负资产需要提示相应信息
	
最后返回`false`

2. 如果结果大于等于0，那么直接返回`true`

#####  boolean isEnough(number num)

判断当前资金`gold_`是否够`num`的支出，仅仅是判断而不会影响自己的`gold_`

#####  void pause()

`unschedule` `load`方法

#####  void resume()

`schedule` `loan`方法为每秒执行一次

#####  onload()

在onload函数中初始化自己的`msgBoxControl`属性

#####  void loan()
（待考虑）

判断`gold_`是否小于0

1. 如果小于0，那么设置`gold_`为`Math.floor(this.gold_ * 1.01)`
	1. 如果`gold_`小于`-5000万`,那么①输出相应信息②停止当前音乐③加载`end`场景

##### double getGold()