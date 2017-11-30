### YourOwnProject

独立开发的project

#### properties:

##### PlatForm platform_

所属开发平台

##### Function[] functions_

所选的功能，可能会有多种功能

##### Technology[] techs_

所使用的技术，可能会使用多种技术

##### double budget_

最后预算


#### functions:

##### 重写 boolean isOverdue()

return `false`

对于独立开发项目，永远都不不会超过截止时间

##### void setPlatform(Platform platform)

`this.platForm_` = `platform`

`this.budget_` += `platform.budget_`


##### void addFunction(Function func)

`this.functions_` 包含 `func`

`this.requireFunc_` += `func.function_`

目前就是直接加，以后有了具体机制再说

##### void addTech(Technology tech)

`this.techs` 包含`tech`

`this.budget_` += `tech.budget_`


##### 重写 void init(Platform platform, ProjectType[] types, Function[] funcs, string name, Technology[] techs)

根据玩家选择，设置相应的platform，type，function，name和technology

`this.setPlatform(platform)`

遍历 `types`，使用`this.addType()`方法，让`this.types_`和`types`包含的元素相同
遍历`funcs`，使用`this.addFunction()`方法，让`this.functions`和`funcs`包含的元素相同
遍历`techs`，使用`this.addTech()`方法，让`this.techs`包含和`techs`包含的元素相同

`this.setName(name)`