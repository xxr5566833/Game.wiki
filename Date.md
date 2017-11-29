###  Date

存储当前的日期


#### properties:

#####  number time_

以天为单位的日期，初始为0

---

#### functions:

#####  void updateDate()

`time_`+=1

#####  number getDate()

return `time_`

#####  void resume()

重新`schedule` `updateDate`方法，频率为1秒

#####  void pause()

`unschedule` `updateDate`方法
