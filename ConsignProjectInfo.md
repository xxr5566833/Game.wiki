### ProjectInfo

为了方便处理，所有类型的project的信息导入都是用一个数据结构导入

#### properties:

##### double difficulty_

每个任务有自己的固定的难度

##### double reward_

任务的报酬

##### string name_

任务的名字

##### Number level_

任务的等级

##### Number index_

任务的唯一标识码

##### string content_

任务的内容说明

##### object require_

require_规定为：

{
	requireFunction_ : ,
	requireEntertainment_ : ,
	requireInnovation_ : ,
	requireSafety_ : ,
	requirePerformance_ : ,
}

##### Number[] unlockRequire_

委托开发任务解锁所需要完成的任务的标识码

##### Number deadline_

任务的最迟截止周数,

