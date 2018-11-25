
Table of Contents
=================

   * [MInputHandStatus](#minputhandstatus)
   * [MInputHand](#minputhand)
      * [HandStatus属性](#handstatus属性)
      * [Platform属性](#platform属性)
      * [HandIndex属性](#handindex属性)
      * [HandUI属性](#handui属性)
      * [IsPressed属性](#ispressed属性)
      * [IsEnable属性](#isenable属性)
      * [ScreenPoint属性](#screenpoint属性)
      * [ScreenVector属性](#screenvector属性)
      * [OnUpdate()方法](#onupdate方法)
      * [SetGrip()方法](#setgrip方法)
      * [SetIdle()方法](#setidle方法)
      * [SetHandIcon()方法](#sethandicon方法)
   * [IHandUI](#ihandui)
      * [IsEnable属性](#isenable属性-1)
      * [SetHandIcon()方法](#sethandicon方法-1)
      * [SetNormalIcon()](#setnormalicon)
      * [MoveHand()](#movehand)
   * [IHandController](#ihandcontroller)
      * [InputHands属性](#inputhands属性)
      * [IsPlaying属性](#isplaying属性)
      * [GetInputHand方法](#getinputhand方法)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc)

# MInputHandStatus

* Idle-释放
默认为Idle状态，当手从握拳操作释放时，为Idle状态，类似鼠标按下后抬起的状态。
* Grip-握拳
握拳状态，当手握拳时为此状态，比如鼠标的按下。
* Grab-抓取
当射线照射到物体时，在此物体中执行握拳操作时，会进入抓取Grab状态。
* Grabing-抓取中
当进行抓取状态后，会下一帧就进行Grabing状态，该状态每帧都会执行。
* Release-释放
当抓取物体释放时，会为此状态，接着会立刻为Idle状态。
* Invalid-超出范围
该状态主要用于Kinect设备，用于判断手是否超出界限。从而为此状态。
* Error-错误
该状态主要是手为错误时的一种状态。

# MInputHand
MInputHand为手状态，在Home界面中对框架思路有进行详细的介绍，MInputHand是对设备输入端手状态的一般关联绑定。

* * *

**注意：该MInputHand不是说每一个鼠标中的左键、右键、滚轮等三个键的状态。 而是对外部设备输入端中一个“光标”一个MInputHand。 这里的光标可以理解成以屏幕坐标点为基准，比如鼠标在unity中就只有一个屏幕坐标，那么他就代表着只有一个MInputHand。比如Kinect有两只手，每一手都有握拳-释放以及相应的屏幕坐标，那么它应该有两个MInputHand。andorid五个手指，每一个手指都有它的状态、屏幕坐标等。那么它就应该有5个MInputHand。**

* * *

提供了如下属性：

## HandStatus属性
结构体：`public MInputHandStatus HandStatus{get;set;}`
用途：手的状态
## Platform属性
结构体：`public OperatePlatform Platform { get; private set; }`
用途：所属平台
## HandIndex属性
结构体：`public int HandIndex { get; set; }`
用途：手编号
## HandUI属性
结构体：`public IHandUI HandUI { get; private set; }`
用途：在unity ui手势图表的接口对象，当状态改变时，需要显示手的UI。
## IsPressed属性
结构体：`public bool IsPressed {get;}`
用途：该手是否执行Grip操作
## IsEnable属性
结构体：`public bool IsEnable{get;set;}`
用途：是否激活此手。
## ScreenPoint属性
结构体：public Vector3 ScreenPoint {}
用途：该手的屏幕坐标
## ScreenVector属性
结构体：public Vector3 ScreenVector {}
用途：屏幕向量，当前帧与上一帧的差值。
## OnUpdate()方法
结构体：public void OnUpdate(Vector3 inputPoint){}
用途：根据外部输入设备该手在unity的屏幕坐标点，OnUpdate会处理该手的屏幕坐标点，然后根据该点，UI相机和物体相机会发射两条射线。

```cs
//获取到射线
Ray ray = MUtility.ScreenPointToRay(ScreenPoint);

Ray uiRay = MUtility.UIScreenPointToRay(ScreenPoint);

//发送射线信息
EventHandRay.SendListener(ray, HandIndex);
EventHandUIRay.SendListener(uiRay, HandIndex);
EventHandRays.SendListener(ray, uiRay, HandIndex);
```

## SetGrip()方法
结构体：`public void SetGrip()`
用途：设置为握拳状态，也就是按下状态。由外部设备处理某个键按下时，调用此方法。并且发送EventHandGrip事件。

## SetIdle()方法
结构体：`public void SetIdle()`
用途：设置为释放状态，当外部设备处理某键由按下到释放时，会调用此方法。并且发送EventHandIdle事件。
## SetHandIcon()方法
结构体：`public void SetHandIcon(Sprite icon, Vector2? size = null)`
参数：
* 参数1：`Sprite icon` 手UI图表
* 参数2：`Vector2? size = null `手图标的大小。

用途：自定义设置当手状态改变时，在Unity中手UI的变化。
# IHandUI
手的具体实现接口，用于当MInputHand状态改变时，相应的手图标也会发生改变，并且提供一些公用的方法给外部调用修改手图标。
## IsEnable属性
结构体：`bool IsEnable { get; set; }`
用途：显示与隐藏此UI。
## SetHandIcon()方法
结构体：`void SetHandIcon(Sprite sprite, Vector2? size = null);`
* 参数1：`Sprite icon` 手UI图表
* 参数2：`Vector2? size = null `手图标的大小。

用途：自定义设置当手状态改变时，在Unity中手UI的变化。
## SetNormalIcon()
结构体：`void SetNormalIcon();`
用途：设置默认的手图标状态。
## MoveHand()
结构体：`void MoveHand(Vector3 screenPoint);`
参数：`Vector3 screenPoint` 屏幕坐标
用途：将MInputHand的ScreenPoint屏幕坐标每zhen赋予UI图标，保证UI实时跟着手。以达到光标的效果。
# IHandController
IHandController是外部设备输入端控制，用于实例话几个MInputHand，以及实现一些动作，并且发送一些基础事件。
## InputHands属性
结构体：`Dictionary<int, MInputHand> InputHands { get; set; }`
用途：输入端集合，key为手的编号。因为每一个输入端手的编号都是唯一的。每一个编号绑定着一个MInputHand。
## IsPlaying属性
结构体：`bool IsPlaying { get; }`
用途：判断该输入端是否在运行中。
## GetInputHand方法
结构体：`MInputHand GetInputHand(int handIndex);`
参数：
* 参数1：int handIndex 手编号。

用途：根据编号获取到MInputHand对象。

