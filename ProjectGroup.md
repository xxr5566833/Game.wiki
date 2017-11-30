### ProjectGroup

为了实现同时开发多个项目，还是把每个项目组单独拎出来作为一个类比较好

#### properties:

##### Persons[] developPersons_

参与开发的人员

##### Persons[] salesmen_

参与销售的人员

##### Persons[] maintainers_

参与维护的人员

##### Project project_

正在开发的项目

##### state

表示目前的开发状态


#### functions

##### void begin(Project project, Persons persons)

表示要开始开发这个项目了

1. `this.project_` = `project`
2. 让`this.developPersons_` 和 `persons`包含相同元素
3. 遍历`this.developPersons_`，设每一个员工为`person`
	1. 调用`person.begin()`

##### void stop()

遍历`this.developPersons_`，设每一个元素为`person`

+ 调用`person.stop()`

##### void develop()

表示贡献功能点数

遍历`this.developPersons_`，假设每一个元素为`person`

+ 调用`person.develop(this.developPersons_, this.project_)`

##### boolean isOverdue()

return `this.project_.isOverdue()`

##### boolean isFinished()

return `this.project_.isFinished()`

##### boolean isConsign()

判断当前所做的`project_`是不是一个委托开发任务

return `this.project_ instanceof ConsignProject`

##### Project getProject()

return `this.project_`

##### double getReward()

return `this.project_.getReward()`

##### void removeDevelopPerson(Person person)

让`this.developPersons_`不包含`person`

调用`person.stop()`

##### void addDevelopPerson(Person person)

让`this.developPersons_`中包含`person`

调用`person.begin()`

