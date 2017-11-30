###  ProjectGenerator

任务发布类


#### properties:

#####  Project projects_[N]

保存了上次产生的 `N` 个任务的信息

目前暂定为3个任务

##### object[] projs_

是从json文件中读取出来的project的信息列表，初始化project需要用到列表中的信息

##### number[] availableList_

这个列表表示当前被`解锁`的project的`index_`属性的列表，具体的解锁机制简单的说就是树，子节点都完成了父节点才能解锁

目前生成3个任务的机制就是：从`this.avaliableList_`中随机取三个不同index，然后生成这三个index对应的project

#### functions:
## 修改
#####  void failProject(Project project)

弹出相应提示信息即可，这里没相关设计
## 修改

##### void finishProject(Project project)

根据这个 `project` 返回这个任务的报酬，调用`Account.profit()`

调用	`this.updateAvailable(project.getIndex())`，表示可能有新的任务解锁

弹出相应提示信息

##### void updateAll()

首先根据`this.availableList`的长度生成3个不同的在[0,length-1]范围内的随机数

获得这三个随机数对应的`index`

对每一个`index`生成对应的`project`并保存到属性`this.projects_`中

##### Project[] getProjects（）

返回`this.projects_`

##### void pause()

`this.unschedule(this.changeRequire);`

##### void resume()

`this.schedule(this.changeRequire, 2);`

##### void updateAvailable(index)

根据任务的完成情况解锁

##### void changeRequire()

目前设置的一个随机事件，该需求导致当前`personControl`的正在做的任务的开发点数损失(目前暂定损失为原来的0.8)