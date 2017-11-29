###  Game

Game类，定义了游戏的控制逻辑


#### properities:

#####  music

背景音乐..


#### functions:

#####  void pause()

分别调用`PersonControl`,`Date`,`Account`,`ProjectGenerator`的`pause`方法

#####  void resume()

分别调用`PersonControl`,`Date`,`Account`,`ProjectGenerator`的`resume`方法

#####  onload()

初始化时：

1. 把人物信息读入，并调用`PersonGenerator`的`init`方法
2. 把项目信息读入，并调用`ProjectGenerator`的`init`方法
3. 调用`resume`
4. 播放`music`

#####  关于save和load各种方法需要等接下来验证正确后再补上