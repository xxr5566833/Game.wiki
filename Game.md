###  Game

Game类，定义了游戏的控制逻辑


#### properities:

#####  music_

背景音乐..

##### double time_

游戏中每一天的在现实世界中的时间间隔，默认为1s


#### functions:

#####  void pause()

分别调用`PersonControl`,`Date`,`Account`,`ProjectGenerator`等的`pause(time)`方法

#####  void resume()

分别调用`PersonControl`,`Date`,`Account`,`ProjectGenerator`等的`resume(this.time_)`方法

#####  onload()

初始化时：

1. 把人物信息读入，并调用`PersonGenerator`的`init`方法
2. 把项目信息读入，并调用`ProjectGenerator`的`init`方法
3. 调用`resume`
4. 播放`music`

#####  关于save和load各种方法需要等接下来验证正确后再补上