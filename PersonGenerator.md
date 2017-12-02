###  PersonGenerator

人才市场


#### properties:

#####  Person persons_[]

可供选择的人员数组

（现在先固定可选人员，之后会增加不同档次的人才市场）


#### functions:

#####  showPersons(level)

(待定)

目前是随机的选择一个level的人才列表


#####  removePerson(Number index)


前端传入`index`，以识别该招哪个人

首先由`index`找到这个人`person`

设置`event.detail.person`，dispatch`"HIRE"`，判断`event.detail.back`

1. 如果返回true，那么就在自己的列表中去掉这个person
2. false可能有信息的提示，具体再定

#####  addPerson(Number index)

前端传入要解雇的人的`index`

设置`event.detailindex`，dispatch`"FIRE"`


#####  init(persons)

`persons`是人物信息的json文件中提取出的人物列表
