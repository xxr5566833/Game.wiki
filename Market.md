### Market

市场类

#### properties:

##### Number initDay_

这个市场的产生时是哪一天

##### double totalPeopleNum_

总用户数量（潜在用户群体）

##### double A_

潜在用户群体的增长率

##### double currentPeopleNum_

实际用户群体的数量

##### double a_

实际用户群体增长率

##### void update()

按照`N(T)=N(T-1)*(1+A%)`，更新`this.totalPeopleNum_`

按照`n(T)=max(N,(1+a%)*n(T-1))`,更新`this.currentPeopleNum()`

##### Number getCurrentPeople(Project project)
获取这个project所应该有的用户数量

+ 调用`project.getM()`获取最新的m'
+ 计算m0，根据1000 * sqrt(T),T即为`getTimeFromInit()`
+ n(用户数量) = m'/ (m' + m0) * `currentPeopleNum_` 

如果不是刚刚发布,那么按照`n(T)=max(N,(1+a%)*n(T-1))`计算目前的值

##### Number getTimeFromInit()

从市场产生到现在过了多少天，先获取现在是第几天`nowday`

return `nowday - this.initDay_`

##### Number init()

初始化`this.currentPeopleNum_`和`this.totalPeopleNum_`

##### void pause()

`unschedule this.update()` 

##### void resume(time)

`schedule this.update()`频率为time