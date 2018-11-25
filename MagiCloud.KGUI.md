# 框架GUI集成KGUI

KGUI是基于UGUI中的Image、Canvas、BoxCollider碰撞体进行二次封装与扩展，形成一套适合作者项目开发的KGUI插件，它采用的是射线Ray和屏幕坐标的方式，开发出Button(按钮)、Backpack(背包)、Table(表格)、Scrollbar(滚动条)、ScrollView(滚动视图)、Toggle(开关)、Dropdown(下拉框)、Label(物体标签)等控件。
KGUI使用需要满足以下几个条件：
* 添加“button” Tag。
* 直接使用框架预制物体
![Xnip2018-11-25_14-50-12]($resource/Xnip2018-11-25_14-50-12.jpg)
![Xnip2018-11-25_14-48-35]($resource/Xnip2018-11-25_14-48-35.jpg)

只需要给Canvas绑定相机即可，当然在框架预制物体中就已经提供了UI相机，只需要去查找即可。
由于KGUI使用比较简单，在这里添加几幅图片即可。
![Xnip2018-11-25_14-43-34]($resource/Xnip2018-11-25_14-43-34.jpg)
![backpack]($resource/backpack.jpg)
![scrollBar]($resource/scrollBar.jpg)
![scrollView]($resource/scrollView.jpg)
![table]($resource/table.jpg)

可以通过右键菜单直接创建相关KGUI控件。
![right_kgui]($resource/right_kgui.jpg)

