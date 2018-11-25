# 框架GUI集成KGUI

KGUI是基于UGUI中的Image、Canvas、BoxCollider碰撞体进行二次封装与扩展，形成一套适合作者项目开发的KGUI插件，它采用的是射线Ray和屏幕坐标的方式，开发出Button(按钮)、Backpack(背包)、Table(表格)、Scrollbar(滚动条)、ScrollView(滚动视图)、Toggle(开关)、Dropdown(下拉框)、Label(物体标签)等控件。
KGUI使用需要满足以下几个条件：
* 添加“button” Tag。
* 直接使用框架预制物体
![](https://github.com/iothua/MFrameworkCore/blob/develop/WikiPng/kgui/uicamera.jpg)
![](https://github.com/iothua/MFrameworkCore/blob/develop/WikiPng/kgui/kgui_canvas.jpg)
只需要给Canvas绑定相机即可，当然在框架预制物体中就已经提供了UI相机，只需要去查找即可。
由于KGUI使用比较简单，在这里添加几幅图片即可。
* * *
* Button按钮
![](https://github.com/iothua/MFrameworkCore/blob/develop/WikiPng/kgui/kgui_button.jpg)
* Backpack背包
![](https://github.com/iothua/MFrameworkCore/blob/develop/WikiPng/kgui/backpack.jpg)
* Scrollbar滚动条
![](https://github.com/iothua/MFrameworkCore/blob/develop/WikiPng/kgui/scrollBar.jpg)
* ScrollView滚动视图
![](https://github.com/iothua/MFrameworkCore/blob/develop/WikiPng/kgui/scrollView.jpg)
* Table表格
![](https://github.com/iothua/MFrameworkCore/blob/develop/WikiPng/kgui/table.jpg)
* * *
可以通过右键菜单直接创建相关KGUI控件。
![](https://github.com/iothua/MFrameworkCore/blob/develop/WikiPng/kgui/right_kgui.jpg)

