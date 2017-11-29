###  ProjectGenerator

任务发布类


#### properties:

##### 1. Project projects_[N]

保存了上次产生的 `N` 个任务的信息，一开始是 `null`，一旦调用一次 `createProject` 后可能更新

目前暂定为3个任务

#### functions:

##### 1. void createProject()

首先遍历自己的 `projects_` 数组：

1. 对于每一个 `project` ，如果是 `null` ，就需要全部重新产生，调用`this.updateAll()`。

2. 如果 `projects_` 数组中都是未被接受过的，那么就不更新。

3. 如果有 `project` 是已被接受且成功或者失败了，那么调用`this.updateAll()`。

具体的产生逻辑：根据对这个公司的评价，产生适合它的N个档次的任务，并存到自己的属性中，供UI界面显示以及之后的选择。

（这个关系到游戏玩法的设计，具体的评价逻辑尚未确定）


##### 2. void failProject(Project project)

设置这个`project`对应的项目的`state`为`已接受但未完成`;

设置这个`project`对应项目的完成时间；

降低对这个公司的能力的评价（这里具体逻辑还没定）；


##### 3. void finishProject(Project project)

根据这个 `project` 返回这个任务的报酬，并调用公司的`profit`；

同时设置这个 `project` 对应的标志位为被接受且已完成;

设置这个`project`对应项目的完成时间

同时会增加这个这个 `project` 对应公司的评价;

##### 4. void updateAll()

（待定）

产生三次，

每一次随机产生一个level，然后产生这个level对应的project

##### 5. generateProject(level) （这个方法暂定为这样，因为游戏机制还不确定）
根据level返回一个新的任务


##### 6. getProjects（）

返回`projects_`

##### 7. pause()

`this.unschedule(this.changeRequire);`

##### 8. resume()

`this.schedule(this.changeRequire, 2);`

##### 9. changeRequire()

目前设置的一个随机事件，该需求导致当前`personControl`的正在做的任务的开发点数损失(目前暂定损失为原来的0.8)