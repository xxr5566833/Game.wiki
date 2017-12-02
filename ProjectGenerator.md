###  ProjectGenerator

任务发布类


#### properties:

#####  Project projects_[N]

保存了上次产生的 `N` 个任务的信息

目前暂定为3个任务

##### object[] projs_

是从json文件中读取出来的委托任务的project的信息列表，初始化project需要用到列表中的信息，具体属性规定在`ConsignProjectInfo`文件中



##### number[] availableList_

这个列表表示当前被`解锁`的project的`index_`属性的列表，具体的解锁机制简单的说就是树，子节点都完成了父节点才能解锁

目前生成3个任务的机制就是：从`this.avaliableList_`中随机取三个不同下标，然后生成这三个下标对应的project

#### functions:
## 修改
#####  void failProject(Project project)

任务失败，降低信誉，弹出信息

+ 具体参数为`event.detail.change = -2`（未完成-2）, `"CREDITCHANGE"`

+ 设置`event.detail.id = consignprojectfail` ,`"MESSAGE"`

## 修改

##### void finishProject(Project project)

任务成功，获取报酬，提高信誉，弹出信息，解锁任务

+ 根据这个 `project` 返回这个任务的报酬，设置`event.detail.record = "委托任务完成"`,`"MONEYADD"`
+ 具体参数为`event.detail.change = 1`（目前定为没完成一个外包加1），`"CREDITCHANGE"`

+ 设置`event.detail.id = consignprojectfinish`,`"MESSAGE"`

+ 调用	`this.updateAvailable(project.getIndex())`，表示可能有新的任务解锁

##### void updateAll()

首先根据`this.availableList`的长度生成3个不同的在[0,length-1]范围内的随机数

获得这三个随机数对应的`index`

对每一个`index`生成对应的`project`并保存到属性`this.projects_`中

##### Project[] getProjects（）

返回`this.projects_`

##修改

##### void updateAvailable(index)

`index`表示刚刚完成的任务的唯一标识码，也是`this.projs`的这个任务原始信息的下标

前面的逻辑后面再补。。这里需要在`if(available){}`中把原来的this.msgBoxControl和三个console换成抛出事件逻辑，具体参数为`event.detail.id = consignprojectunlock`,`"MESSAGE"`
