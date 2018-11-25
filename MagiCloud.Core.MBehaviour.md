# MBehaviour时间周期
在项目开发中，有很多时候会遇到一些情况Unity的OnEnable执行在Awake前面，导致脚本之间的数据关联存储一些异常处理。当然可以通过unity的脚本来设置执行顺序，但是有的时候并不是脚本执行顺序就可以解决的，它涉及到框架的数据传输、事件等需要执行在使用者的前面。所以这让我有自己去开发一套时间周期的想法，MBehaviour脚本就出现了，它不继承Monobehaviour，只是一个普通的人，将这个类存储到集合中，由一个控制端MBehaviourController统一去管理维护。

# MBehaviourController
MBehaviourController是针对MBehaviour脚本的管理，该类继承自Monobehaviour，主要是在这调用所有的MBehaviour方法，并且对MBehaviour进行一些处理。
## AddBehaviour()
方法体：`public  static  void  AddBehaviour(MBehaviour  behaviour)`
用途：添加MBehaviour对象到MBehaviourController控制端中。

## RemoveBehaviour()
方法体：`public  static  void  RemoveBehaviour(MBehaviour  behaviour)`
用途：从MBehaviourController控制端中移除指定MBehaviour对象。
# MBehaviour
## MBehaviour构造函数
方法体：public  MBehaviour(ExecutionPriority  priority  =  ExecutionPriority.Mid, float  executionOrder  =  0, bool  isActive  =  true)
参数：
* 参数1：ExecutionPriority  priority 执行优先级
* 参数2：float  executionOrder  时间优先级，主要是针对同一优先级下，根据时间的大小去判定执行，值越小越先执行。
* 参数3：bool isActive 是否激活，就类似MonoBehaviour物体初始状态是否隐藏。

用途：实例话MBehaviour对象。
## IsEnable属性
方法体：
用途：设置IsEnable属性，即可执行MBehaviour下的OnEnable与OnDistable，执行的方式和方法的调用情况，与MonoBehavior基本一致。 

注意：MonoBehavior与MBehaviour可配合使用，MBehaviour主要是针对框架内部的数据初始化处理以及外部使用框架者的数据处理，从而可以合理进行。
# MBehaviourExpansion
MBehaviourExpansion提供了对MBehaviour静态方法，保证让使用者可以非常方便的注册和执行相关方法。
## MBehaviour的相关方法注册
类似MonoBehavior中的Awake、OnEnable、OnStart、OnUpdate、OnDisable、OnDestroy。并且执行顺序也是严格按照MonoBehavior来进行的。
* OnAwake()
* OnEnable()
* OnStart()
* OnDisable()
* OnDestroy()
* OnUpdate

## MBehaviour相关方法执行
* OnExcuteDestroy

# MBehaviour使用
注册相关方法

```cs
        behaviour = new MBehaviour(executionPriority, executionOrder, enabled);
        
        behaviour.OnAwake(() =>
        {
            Debug.Log("Awake:" + gameObject);
        });
        
        behaviour.OnEnable(() =>
        {
            Debug.Log("Enable   " + gameObject);
        });

        behaviour.OnDisable(() =>
        {
            Debug.Log("OnDisable    " + gameObject);
        });

        behaviour.OnUpdate(() =>
        {
            Debug.Log("OnUpdate " + gameObject);
        });

        behaviour.OnDestroy(() =>
        {
            Debug.Log("OnDestroy");
        });

        MBehaviourController.AddBehaviour(behaviour);
```

在使用中，只需要外部设置behaviour的IsEnable属性以及MonoBehaviour执行OnDestory()方法时，需要进行相关的代码调用。
如果在MBehaviour未注册OnEnable和OnDisable方法，则不需要在MonoBehaviour中的OnEnable与OnDisable设置behaviour的IsEnable属性，之所以设置它也是为了保证与MonoBehaviour相呼应。

```cs
private void OnEnable()
    {
        behaviour.IsEnable = true;
    }

    private void OnDisable()
    {
        behaviour.IsEnable = false;
    }

    private void OnDestroy()
    {
        behaviour.OnExcuteDestroy();
        MBehaviourController.RemoveBehaviour(behaviour);
    }
```


