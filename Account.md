###  Account

会计类负责账单的记录和资金管理

#### properties:

#####  double gold_

表示当前的资金

#####  string[] records_	（待考虑）

表示资金流动记录


#### functions:


#####  void profit(double num， string cause)

gold_+=num;

同时记录下cause
## 修改
##### boolean enoughThenExpend(double num, string cause)

if `this.isEnough(num)` then `this.enpend(num, cause)` return `true`

else return `false`
##修改
#####  void expend(double num,string cause )

不看是否足够，直接扣除相应金钱，仅在发工资时使用这个方法

令`this.gold_` = `gold_ - num`

+ `this.gold_` >= 0 return ;
+ `this.gold_` < 0 ,调用`Bank.protect()`

#####  boolean isEnough(double num)

判断当前资金`gold_`是否够`num`的支出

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
return `this.gold_`