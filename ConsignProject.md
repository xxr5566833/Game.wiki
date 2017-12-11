### ConsignProject
### extends Project

之前已经实现了的固定的委托任务类

#### properties:

##### number deadline_

这个项目最长几天就需要完成

##### number index_

固定委托开发任务的唯一标识码

#### Functions:

#####  boolean isOverdue()

根据当前时间和项目被接受时间判断是否已经逾期


##### void setDeadline(number deadline)

`this.deadline_`=`deadline`

##### number getDeadline()

return `this.deadline_`

##### number getIndex()

return `this.index_`

##### void setIndex(number index)

`this.index_` = `index`

##### void init(object project)

利用参数`project`初始化this的属性，`project`是存project的json列表中的一项，其属性名字细节在game中有详细规定，这个方法在执行后需要满足下面的条件：
		this.content_=project.content_;
        this.reward_=project.reward_;
        this.deadline_=project.deadline_;
        this.category_=project.category_;
        this.name_=project.name_;
        然后执行相应的setRequire方法，把要求达到的属性给设置好this.requireEntertainment_=project.requireEntertainment_;
        this.requireFunction_=project.requireFunction_;
        this.level_=project.level;
        this.index_ = project.index;

注意为了封装性必须要使用相应set方法来设置

