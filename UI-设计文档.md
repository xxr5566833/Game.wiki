# UI设计文档
---
## 流程
1. 根据框架确定每个界面的原型图
    + 交付:原型图设计(至少包含独立开发、贷款、成就、科技树) 以及所有需要的组件列表
    + 窗口
    + 信息
    + 组件
    + 布局等
    PS:这一部分如果发现界面和操作方式有不合理或者可以改进的地方可以反馈给策划和开发
2. 进行总体风格设计，设计UI元素的整体风格、示例
    + 交付:UI元素设计示例表，部分整体概念图
3. 具体绘制各部分素材
    + 交付:最终UI素材
---
### UI设计
1. 贷款信息显示栏
+ 银行(标题
+ 贷款上限(小字显示
+ 已生效贷款(小字显示
+ 预期贷款\还款(重点显示
+ 贷款进度(滑动条显示
+ 调整(+-按钮)
2. 获得金钱\失去金钱动画
用浮动数字和图表表示
3. 成就
+ 成就进度
    需要计算每个成就完成的进度(#issue:策划)
    成就是不是可以带奖励(#issue:策划)
    未完成成就是否显示?隐藏成就(#
+ 成就解锁展示
+ 成就一览
4. 独立开发
5. 主界面  

### UI 设计风格标准
1. 前景   
以 独立开发/选择平台 为例
![](https://github.com/xxr5566833/Game/blob/art/combination.png?raw=true)     
整体风格：
+ 颜色：浅蓝+亮橙+浅灰
+ 形状：大圆角矩形，伪 3d 阴影
配色标准：
+ 前景背景：
    + 浅蓝面板：#79C5D5   
    ![](https://github.com/xxr5566833/Game/blob/art/color_blue.png?raw=true)
    + 浅蓝阴影：#529DB9   
    ![](https://github.com/xxr5566833/Game/blob/art/color_blue_dark.png?raw=true)
+ 主要按钮（确定等文字按钮）：   
    + 橙色面板：#F9BB32     
    ![](https://github.com/xxr5566833/Game/blob/art/color_orange.png?raw=true)   
    + 橙色阴影：#F19E32    
    ![](https://github.com/xxr5566833/Game/blob/art/color_orange_dark.png?raw=true)
+ 次主要按钮（带有选择功能的按钮，例如选择贷款的定期和活期）
    + 黄色面板：#F5E928
    + 黄色阴影：#CBBE23
+ 次要按钮（退出，取消等图形按钮）
    + 深灰色图标/阴影部分：#BCBDC0
    + 浅灰色面板：#E7E7E8
+ 文字
    + 白色主要文字：#FFFFFF
    + 灰色次要文字：#E7E7E8
    + 黄色重要文字：#F5E928
    + 浅底深蓝色文字：#0E5B54
2. 背景   
待设计


### 素材管理规范

Game/art分支中，在根目录下，   
存放 png 格式的素材，命名要求一目了然，层次用'_'表明   
例如：    
对于专用的素材：`独立开发_选择平台_图片框.png`   
对于复用的素材：`前景_弹窗面板.png` / `前景_主要按钮.png`   
制成的素材因为是纯增量开发，因此不需要参与版本管理，在art分支下直接上传即可。

### 素材使用说明：

1. 独立开发/选择平台

![](https://github.com/xxr5566833/Game/blob/art/%E7%94%BB%E5%9B%BE/%E7%8B%AC%E7%AB%8B%E5%BC%80%E5%8F%91_%E9%80%89%E6%8B%A9%E5%B9%B3%E5%8F%B0_%E8%AE%BE%E8%AE%A1.png?raw=true)   

说明：平台选中的使用PageView，切换时更新文字显示；左上角的 “<” 可以不要。
文字部分需要手动输入，字体是**微软雅黑**，Light或者Regular；
按钮需要添加文字。   
相关的素材都在art分支下可以找到

Link: `art/独立开发_选择平台_设计.png`

2. 独立开发/选择类型

![](https://github.com/xxr5566833/Game/blob/art/%E7%94%BB%E5%9B%BE/%E7%8B%AC%E7%AB%8B%E5%BC%80%E5%8F%91_%E9%80%89%E6%8B%A9%E7%B1%BB%E5%9E%8B_%E8%AE%BE%E8%AE%A1.png?raw=true)

说明：
框中按钮是可以选择的类型。按钮可以拖动，当被选中时，保持到按下状态，再次点击弹起表示取消：  

![](https://github.com/xxr5566833/Game/blob/art/%E5%89%8D%E6%99%AF_%E9%80%89%E9%A1%B9_%E9%80%89%E4%B8%AD.png)    

按钮位于滑动区域中，可以上下滑动。

按钮上的齿轮后是所需的技术点数。

3. 独立开发/技术确定

![](https://github.com/xxr5566833/Game/blob/art/%E7%94%BB%E5%9B%BE/%E7%8B%AC%E7%AB%8B%E5%BC%80%E5%8F%91_%E6%8A%80%E6%9C%AF%E7%A1%AE%E5%AE%9A_%E8%AE%BE%E8%AE%A1.png?raw=true)

主要是文字显示，起名处需要文本框（可能需要做内容检测，比如不能是空，不能太长之类的）   

4. 独立开发/选择员工

![](https://raw.githubusercontent.com/xxr5566833/Game/2f22daa3c2f4c3ce40d47953748f1523820e0f5a/%E7%94%BB%E5%9B%BE/%E7%8B%AC%E7%AB%8B%E5%BC%80%E5%8F%91_%E9%80%89%E6%8B%A9%E5%91%98%E5%B7%A5_%E8%AE%BE%E8%AE%A1.png?raw=true)

与选择类型类似，凹陷下去的表示员工被选中且将要加入小组；沙漏图标后面表示的是员工剩余的体力

5. 银行/贷款

![](https://github.com/xxr5566833/Game/blob/art/%E7%94%BB%E5%9B%BE/%E9%93%B6%E8%A1%8C_%E8%B4%B7%E6%AC%BE_%E8%AE%BE%E8%AE%A1.png?raw=true)

定期和活期按钮可以选择是定期还是活期，选择一个另外一个就会弹起。

6. 银行/还款/查看贷款

![](https://github.com/xxr5566833/Game/blob/art/%E7%94%BB%E5%9B%BE/%E9%93%B6%E8%A1%8C_%E8%BF%98%E6%AC%BE_%E6%9F%A5%E7%9C%8B%E8%B4%B7%E6%AC%BE_%E8%AE%BE%E8%AE%A1.png?raw=true)

一栏按顺序是：需要还的金额（本金加利息），贷款期限和还款按钮，还款按钮跳转到 银行/还款/主动还款

7. 银行/还款/主动还款

![](https://github.com/xxr5566833/Game/blob/art/%E7%94%BB%E5%9B%BE/%E9%93%B6%E8%A1%8C_%E8%BF%98%E6%AC%BE_%E4%B8%BB%E5%8A%A8%E8%BF%98%E6%AC%BE_%E8%AE%BE%E8%AE%A1.png?raw=true)

注意黄色按钮的素材是：https://github.com/xxr5566833/Game/blob/art/%E7%94%BB%E5%9B%BE/%E9%BB%84%E8%89%B2%E6%AC%A1%E4%B8%BB%E8%A6%81%E6%8C%89%E9%92%AE_%E5%AE%BD%E7%89%88.png

8. 委托开发

同步风格，功能与alpha阶段类似

![](https://github.com/xxr5566833/Game/blob/art/%E7%94%BB%E5%9B%BE/%E5%A7%94%E6%89%98%E5%BC%80%E5%8F%91_%E8%AE%BE%E8%AE%A1.png?raw=true)

9. 解雇员工

同步风格，功能和alpha阶段类似，显示的属性有所变动

![](https://github.com/xxr5566833/Game/blob/art/%E7%94%BB%E5%9B%BE/%E8%A7%A3%E9%9B%87%E5%91%98%E5%B7%A5_%E8%AE%BE%E8%AE%A1.png?raw=true)

10. 竞标/竞标信息

![](https://github.com/xxr5566833/Game/blob/art/%E7%94%BB%E5%9B%BE/%E7%AB%9E%E6%A0%87%E7%B3%BB%E7%BB%9F_%E7%AB%9E%E6%A0%87%E4%BF%A1%E6%81%AF_%E8%AE%BE%E8%AE%A1.png?raw=true)

一个框框中，一行是 项目名称 类别 查看按钮   
点击查看按钮的时候显示下方功能点信息   
玩家滑动条来决定出价，出价显示在左下角部分   

11. 竞标/竞标报价

![](https://github.com/xxr5566833/Game/blob/art/%E7%94%BB%E5%9B%BE/%E7%AB%9E%E6%A0%87%E7%B3%BB%E7%BB%9F_%E7%AB%9E%E6%A0%87%E6%8A%A5%E4%BB%B7_%E8%AE%BE%E8%AE%A1.png?raw=true)

点击查看竞标结果后，弹出一个框（alert）显示是否竞标成功，如果竞标成功，可以考虑转移到员工分配画面