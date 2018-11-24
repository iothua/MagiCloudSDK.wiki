---
enable html: true
tags:
  - Handler
---
# Handlers

Handlers文件夹中的提供了事件参数的**结构信息**类，其中包括int、float、GmaeObject、Ray、以及事件优先级参数，用于存储事件的相关信息。

@toc

## FloatHandler
存储float参数的结构类。[ExecutionPriority](executionpriority#executionpriority)是事件的优先级枚举。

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
存储Game参数和Int参数的结构类。[ExecutionPriority](executionpriority#executionpriority)是事件的优先级枚举。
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
存储int和float两个参数的结构类。[ExecutionPriority](executionpriority#executionpriority)是事件的优先级枚举。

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
存储int参数的结构类。[ExecutionPriority](executionpriority#executionpriority)是事件的优先级枚举。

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
无参数的结构类。[ExecutionPriority](executionpriority#executionpriority)是事件的优先级枚举。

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
存储RaycastHit参数的结构类。[ExecutionPriority](executionpriority#executionpriority)是事件的优先级枚举。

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
存储Ray参数的结构类。[ExecutionPriority](executionpriority#executionpriority)是事件的优先级枚举。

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
存储两个Ray参数的结构类。[ExecutionPriority](executionpriority#executionpriority)是事件的优先级枚举。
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
存储Vector3参数的结构类。[ExecutionPriority](executionpriority#executionpriority)是事件的优先级枚举。

```cs
 public ExecutionPriority Priority { get; private set; }
public Action<Vector3> Action { get; private set; }

public Vector3Handler(ExecutionPriority priority, Action<Vector3> action)
{
    this.Priority = priority;
    this.Action = action;
}
```

