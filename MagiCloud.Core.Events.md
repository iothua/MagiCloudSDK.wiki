
Table of Contents
=================

   * [ExecutionPriority](#executionpriority)
      * [Highest-最高](#highest-最高)
      * [High -高](#high--高)
      * [Mid-中等](#mid-中等)
      * [Low-低](#low-低)
      * [Lowest-最低](#lowest-最低)
   * [Handlers](#handlers)
      * [FloatHandler](#floathandler)
      * [GameIntHandler](#gameinthandler)
      * [IntFloatHandler](#intfloathandler)
      * [IntHandler](#inthandler)
      * [NoneHandler](#nonehandler)
      * [RaycastHitHandler](#raycasthithandler)
      * [RayHandler](#rayhandler)
      * [RaysHandler](#rayshandler)
      * [Vector3Handler](#vector3handler)
   * [Events基础](#events基础)
      * [EventFloat](#eventfloat)
      * [EventInt](#eventint)
      * [EventIntFloat](#eventintfloat)
      * [EventIntGameKey](#eventintgamekey)
      * [EventNone](#eventnone)
      * [EventRay](#eventray)
      * [EventRaycastHit](#eventraycasthit)
      * [EventRays](#eventrays)
      * [EventVector3](#eventvector3)
   * [Events静态](#events静态)
      * [EventHandGrip](#eventhandgrip)
      * [EventHandIdle](#eventhandidle)
      * [EventHandRay](#eventhandray)
      * [EventHandRays](#eventhandrays)
      * [EventHandStart](#eventhandstart)
      * [EventHandStop](#eventhandstop)
      * [EventHandUIRay](#eventhanduiray)
      * [EventCameraRotate](#eventcamerarotate)
      * [EventCameraZoom](#eventcamerazoom)
      * [EventHandGrabObject](#eventhandgrabobject)
      * [EventHandGrabObjectKey](#eventhandgrabobjectkey)
      * [EventHandReleaseObject](#eventhandreleaseobject)
      * [EventHandReleaseObjectKey](#eventhandreleaseobjectkey)
      * [EventHandRayTarget](#eventhandraytarget)
      * [EventHandRayTargetEnter](#eventhandraytargetenter)
      * [EventHandRayTargetExit](#eventhandraytargetexit)
      * [EventHandUIRayEnter](#eventhanduirayenter)
      * [EventHandUIRayExit](#eventhanduirayexit)
   * [Events扩展方法](#events扩展方法)
      * [AddGrabObject()](#addgrabobject)
      * [RemoveGrabObject()](#removegrabobject)
      * [RemoveGrabObjectAll()](#removegrabobjectall)
      * [AddReleaseObject()](#addreleaseobject)
      * [RemoveReleaseObject()](#removereleaseobject)
      * [RemoveReleaseObjectAll()](#removereleaseobjectall)
      * [AddRayTargetEnter()](#addraytargetenter)
      * [RemoveRayTargetEnter()](#removeraytargetenter)
      * [AddRayTargetExit()](#addraytargetexit)
      * [RemoveRayTargetExit()](#removeraytargetexit)

# ExecutionPriority

ExecutionPriority是事件的优先级，在事件集合中，优先级最高的先执行。执行顺序的值是从小到大。

## Highest-最高
## High -高
## Mid-中等
## Low-低
## Lowest-最低

一般Highest枚举与High是框架事件所用枚举值，在使用框架中，注册事件的优先级应在Mid枚举后，Mid枚举值也是默认值。

# Handlers

Handlers文件夹中的提供了事件参数的**结构信息**类，其中包括int、float、GmaeObject、Ray、以及事件优先级参数，用于存储事件的相关信息。

## FloatHandler
存储float参数的结构类。[ExecutionPriority](#executionpriority)是事件的优先级枚举。

```cs
public ExecutionPriority Priority { get; private set; }
public Action<float> Action { get; private set; }

public FloatHandler(ExecutionPriority priority, Action<float> action)
{
    this.Priority = priority;
    this.Action = action;
}
```

## GameIntHandler
存储Game参数和Int参数的结构类。[ExecutionPriority](#executionpriority)是事件的优先级枚举。
一般int参数是手（输入端MInputHand）的编号。

```cs
public ExecutionPriority Priority { get; private set; }
public Action<GameObject, int> Action { get; private set; }

public GameIntHandler(ExecutionPriority priority, Action<GameObject, int> action)
{
    Priority = priority;
    this.Action = action;
}
```

## IntFloatHandler
存储int和float两个参数的结构类。[ExecutionPriority](#executionpriority)是事件的优先级枚举。

```cs
public ExecutionPriority Priority { get; private set; }
public Action<int,float> Action { get; private set; }

public IntFloatHandler(ExecutionPriority priority, Action<int,float> action)
{
    this.Priority = priority;
    this.Action = action;
}
```

## IntHandler
存储int参数的结构类。[ExecutionPriority](#executionpriority)是事件的优先级枚举。

```cs
public ExecutionPriority Priority { get; private set; }
public Action<int> Action { get; private set; }

public IntHandler(ExecutionPriority priority, Action<int> action)
{
  this.Priority = priority;
  this.Action = action;
}
```

## NoneHandler
无参数的结构类。[ExecutionPriority](#executionpriority)是事件的优先级枚举。

```cs
public ExecutionPriority Priority { get; private set; }
public Action Action { get; private set; }

public NoneHandler(ExecutionPriority priority, Action action)
{
    this.Priority = priority;
    this.Action = action;
}
```

## RaycastHitHandler
存储RaycastHit参数的结构类。[ExecutionPriority](#executionpriority)是事件的优先级枚举。

```
public ExecutionPriority Priority { get; set; }
public Action<RaycastHit, int> Action { get; set; }

public RaycastHitHandler(ExecutionPriority priority, Action<RaycastHit, int> action)
{
    this.Priority = priority;
    this.Action = action;
}
```

## RayHandler
存储Ray参数的结构类。[ExecutionPriority](#executionpriority)是事件的优先级枚举。

```cs
public ExecutionPriority Priority { get; private set; }
public Action<Ray, int> Action { get; private set; }

public RayHandler(ExecutionPriority priority, Action<Ray, int> action)
{
    Priority = priority;
    this.Action = action;
}
```

## RaysHandler
存储两个Ray参数的结构类。[ExecutionPriority](#executionpriority)是事件的优先级枚举。
一般用于输入端发射线，在内部框架中，根据输入端（MInputHand）的光标和屏幕坐标，UI相机与物体相机需各自发出射线，用于满足KGUI和Object的两个操作。

```cs
public ExecutionPriority Priority { get; private set; }
public Action<Ray, Ray,int> Action { get; private set; }

public RaysHandler(ExecutionPriority priority, Action<Ray, Ray, int> action)
{
    Priority = priority;
    this.Action = action;
}
```

## Vector3Handler
存储Vector3参数的结构类。[ExecutionPriority](#executionpriority)是事件的优先级枚举。

```cs
 public ExecutionPriority Priority { get; private set; }
public Action<Vector3> Action { get; private set; }

public Vector3Handler(ExecutionPriority priority, Action<Vector3> action)
{
    this.Priority = priority;
    this.Action = action;
}
```



# Events基础

下面一些事件，根据[Handler](#handlers)事件结构类，进行事件结构类进行集合存储、以及执行相应的事件方法。每一个事件都有`AddListener()`、`IsHandler()`、`RemoveListener()`、`RemoveListenerAll()`、`SendListener()`等相关方法。
## EventFloat
对`float`参数事件的处理。
## EventInt
对`int`参数事件的处理。
## EventIntFloat
对`int`与`float`两个参数事件的处理。
## EventIntGameKey
对`int`和`gameobject`参数事件的处理。
## EventNone
对`无`参数事件的处理。
## EventRay
对`Ray`参数事件的处理。
## EventRaycastHit
对`RaycastHit`事件的处理。
## EventRays
对两个`Ray`参数事件的处理。
## EventVector3
对`Vector3`事件的处理。

# Events静态
Events静态事件是根据对Events基础类，进行了静态封装，从而提供外部使用。静态方法也是与Events基础方法进行绑定的。每一个事件都有`AddListener()`、`IsHandler()`、`RemoveListener()`、`RemoveListenerAll()`、`SendListener()`等方法。命名空间为**++MagiCloud.Core.Events++**。
## EventHandGrip
该事件提供了对[MInputHand](https://github.com/iothua/MFrameworkCore/wiki/MagiCloud.Core.MInput#minputhand)按下处理，当每一个外部输入设备执行按下操作时（比如鼠标光标左键执行按下操作时），会发送此事件。
注册：`EventHandGrip.AddListener(OnButtonPressed, ExecutionPriority.High);`
移除：`EventHandGrip.RemoveListener(OnButtonPressed);`
## EventHandIdle
该事件提供了[MInputHand](https://github.com/iothua/MFrameworkCore/wiki/MagiCloud.Core.MInput#minputhand)松开处理，每一个外部输入设备执行从按下操作松开时，会触发此事件（类似鼠标左键按下，抬起时，会触发此事件）。

注册：`EventHandIdle.AddListener(OnButtonRelease, ExecutionPriority.High);`
移除：`EventHandIdle.RemoveListener(OnButtonRelease);`
## EventHandRay
该事件提供了[MInputHand](https://github.com/iothua/MFrameworkCore/wiki/MagiCloud.Core.MInput#minputhand)根据该输入端的屏幕坐标以及物体相机，发射一条物体射线。
注册：`EventHandRay.AddListener(onRay);`
移除：`EventHandRay.RemoveListener(onRay);`
## EventHandRays
该事件提供了[MInputHand](https://github.com/iothua/MFrameworkCore/wiki/MagiCloud.Core.MInput#minputhand)根据绑定的输入端的屏幕坐标和两个相机，发射两条射线，从而通知此事件。一般这两条射线一条是UI、另一条是物体射线。
注册：`EventHandRays.AddListener(OnRays);`
移除：`EventHandRays.RemoveListener(OnRays);`
## EventHandStart
该事件提供了当[MInputHand](https://github.com/iothua/MFrameworkCore/wiki/MagiCloud.Core.MInput#minputhand)启动时，会触发此事件。
注册：`EventHandStart.AddListener(onstart);`
移除：`EventHandStart.RemoveListener(onstart);`
## EventHandStop
该事件提供了当[MInputHand](https://github.com/iothua/MFrameworkCore/wiki/MagiCloud.Core.MInput#minputhand)关闭时，会触发此事件。
注册：`EventHandStop.AddListener(onstop);`
移除：`EventHandStop.RemoveListener(onstop);`
## EventHandUIRay
该事件提供了[MInputHand](https://github.com/iothua/MFrameworkCore/wiki/MagiCloud.Core.MInput#minputhand)根据输入端屏幕坐标以及UI相机，发射一条UI相机。
注册：`EventHandUIRay.AddListener(onRay);`
移除：`EventHandUIRay.RemoveListener(onRay);`
## EventCameraRotate
该事件提供了根据根据不同的平台，一个[MInputHand](https://github.com/iothua/MFrameworkCore/wiki/MagiCloud.Core.MInput#minputhand)或多个MInputHand执行了“旋转”这个动作时会触发此事件。
比如（鼠标右键按住，进行移动，从而实现“**旋转**”这个动作），比如Kinect单手握拳，进行移动时，判定此动作属于“旋转”。以上这些判定会触发此事件。当然这需要在输入控制端中进行事件的发送。
注册：`EventCameraRotate.AddListener(onrotate);`
移除：`EventCameraRotate.RemoveListener(onrotate);`
## EventCameraZoom
该事件提供了根据不同的平台，一个[MInputHand](https://github.com/iothua/MFrameworkCore/wiki/MagiCloud.Core.MInput#minputhand)或多个MInputHand执行了“旋转”这个动作时会触发此事件。
比如（鼠标滚轮，从而实现“缩放”这个动作）、比如Kinect双手握拳，进行左右移动，判定此动作是否处于“缩放”操作，如果属于，则触发此“缩放”事件。
注册：`EventCameraZoom.AddListener(onzoom);`
移除：`EventCameraZoom.RemoveListener(onzoom);`
## EventHandGrabObject
该事件通过了当物体抓取时，会触发此事件。
注册：`EventHandGrabObject.AddListener(ongrabobject);`
移除：`EventHandGrabObject.RemoveListener(ongrabobject);`
## EventHandGrabObjectKey
该事件提供了当抓取指定物体时，会触发此事件。
注册：`EventHandGrabObjectKey.AddListener(gameObject,onGrab);`
释放：`EventHandGrabObjectKey.RemoveListener(gameObject,onGrab);`
## EventHandReleaseObject
该事件提供了当物体释放时，会触发此事件。
注册：`EventHandReleaseObject.AddListener(onreleaseobject);`
移除：`EventHandReleaseObject.RemoveListener(onreleaseobject);`

## EventHandReleaseObjectKey
该事件提供了当物体释放指定物体时，会触发此事件。
注册：`EventHandReleaseObjectKey.AddListener(gameObject, OnRelease);`
移除：`EventHandReleaseObjectKey.RemoveListener(gameObject, OnRelease);`

## EventHandRayTarget
该事件提供了当射线照射到物体时，会触发此事件。
注册：`EventHandRayTarget.AddListener(onraytarget);`
移除：`EventHandRayTarget.RemoveListener(onraytarget);`
## EventHandRayTargetEnter
该事件提供了当射线照射到指定物体，第一次照射时，会触发此事件。
注册：`EventHandRayTargetEnter.AddListener(gameObject, OnTargetEnter);`
释放：`EventHandRayTargetEnter.RemoveListener(gameObject, OnTargetEnter);`
## EventHandRayTargetExit
该事件提供了当射线第一次从照射到的物体，离开时，会触发此事件。
注册：`EventHandRayTargetExit.AddListener(gameObject, OnTargetExit);`
释放：`EventHandRayTargetExit.RemoveListener(gameObject, OnTargetExit);`
## EventHandUIRayEnter
该事件提供了当照射到指定UI时，第一次照射会触发此事件，表示鼠标照射到此UI，会触发此事件。
注册：`EventHandUIRayEnter.AddListener(gameObject, onuienter);`
移除：`EventHandUIRayEnter.RemoveListener(gameObject, onuienter);`
## EventHandUIRayExit
该事件提供了当离开照射到的指定UI时，会触发此事件，它与EventHandUIRayEnter配合使用，表示UI的移入与移出。
注册：`EventHandUIRayExit.AddListener(gameObject, onuiexit);`
移除：`EventHandUIRayExit.RemoveListener(gameObject, onuiexit);`

# Events扩展方法
基于Events静态一些事件，对GameObject进行了扩展方法处理，更加方便使用。
## AddGrabObject()
注册**抓取指定物体**事件，与[EventHandGrabObjectKey](#eventhandgrabobjectkey)类的`AddListener()`功能一致，该扩展方法内部调用的就是此事件相关方法。
方法体：`AddGrabObject(this GameObject key, Action<int> action, ExecutionPriority priority = ExecutionPriority.Mid)`
```cs
gameObject.AddGrabObject(onGrab);
```

## RemoveGrabObject()
注册**抓取指定物体**时，与[EventHandGrabObjectKey](#eventhandgrabobjectkey)类的`RemoveListener()`功能一致，将注册事件移除掉，该扩展方法内部调用的就是此事件相关方法。
方法体：`RemoveGrabObject(this GameObject key, Action<int> action)`
```cs
gameObject.RemoveGrabObject(onGrab);
```

## RemoveGrabObjectAll()
注册**抓取指定物体**时，与[EventHandGrabObjectKey](#eventhandgrabobjectkey)类的`RemoveListener()`功能一致，只不过它移除全部，该扩展方法内部调用的就是此事件相关方法。
方法体：`RemoveGrabObjectAll(this GameObject key)`
```cs
gameObject.RemoveGrabObjectAll();
```

## AddReleaseObject()
注册**释放指定物体**时，与[EventHandReleaseObjectKey](#eventhandreleaseobjectkey)类的`AddListener()`功能一致，该扩展方法内部调用的就是此事件相关方法。
方法体：`AddReleaseObject(this GameObject key, Action<int> action, ExecutionPriority priority = ExecutionPriority.Mid)`
```cs
gameObject.AddReleaseObject(OnRelease);
```
## RemoveReleaseObject()
注册**释放指定物体**时，与[EventHandReleaseObjectKey](#eventhandreleaseobjectkey)类的`RemoveListener()`功能一致，将注册事件移除掉，该扩展方法内部调用的就是此事件相关方法。
方法体：`RemoveReleaseObject(this GameObject key, Action<int> action)`
```cs
gameObject.RemoveReleaseObject(OnRelease);
```

## RemoveReleaseObjectAll()
注册**释放指定物体**时，与[EventHandReleaseObjectKey](#eventhandreleaseobjectkey)类的`RemoveListener()`功能一致，只不过它移除全部，该扩展方法内部调用的就是此事件相关方法。
方法体：`RemoveReleaseObjectAll(this GameObject key)`
```cs
gameObject.RemoveReleaseObjectAll();
```

## AddRayTargetEnter()
注册“**射线第一次照射指定物体**”，[EventHandRayTargetEnter](#eventhandraytargetenter)与类的`AddListener()`功能一致，该扩展方法内部调用的就是此事件相关方法。
方法体：`AddRayTargetEnter(this GameObject key, Action<int> action, ExecutionPriority priority = ExecutionPriority.Mid)`

```cs
gameObject.AddRayTargetEnter(OnTargetEnter);
```

## RemoveRayTargetEnter()
注册“**射线第一次照射指定物体**”，[EventHandRayTargetEnter](#eventhandraytargetenter)与类的`RemoveListener()`功能一致，该扩展方法内部调用的就是此事件相关方法。
方法体1：`RemoveRayTargetEnter(this GameObject key, Action<int> action)`
方法体2：`RemoveRayTargetEnter(this GameObject key)`

```cs
gameObject.RemoveRayTargetEnter(OnTargetEnter);
gameObject.RemoveRayTargetEnter();
```

## AddRayTargetExit()
注册“**射线离开照射指定物体**”，[EventHandRayTargetExit](#eventhandraytargetexit)与类的`AddListener()`功能一致，该扩展方法内部调用的就是此事件相关方法。
方法体：`AddRayTargetExit(this GameObject key, Action<int> action, ExecutionPriority priority = ExecutionPriority.Mid)`

```cs
AddRayTargetExit(OnTargetExit);
```

## RemoveRayTargetExit()
注册“**射线离开照射指定物体**”，[EventHandRayTargetExit](#eventhandraytargetexit)与类的`RemoveListener()`功能一致，该扩展方法内部调用的就是此事件相关方法。
方法体1：`RemoveRayTargetExit(this GameObject key, Action<int> action)`
方法体2：`RemoveRayTargetExit(this GameObject key)`

```cs
gameObject.RemoveRayTargetExit();
gameObject.RemoveRayTargetExit(OnTargetExit);
```



