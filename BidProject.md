### BidProject

extends Project

竞标任务，继承原来的`project`的属性

#### properties:


##### string name_

名称

这里只是选择任务时需要，真正的任务并不需要



##### object level_





#### functions:

##### void init(proj)

根据proj的信息，赋好上述属性

##### boolean isSeriousOverdue()

是否超出了两周了还没有完成

