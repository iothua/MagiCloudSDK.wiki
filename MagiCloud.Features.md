# 框架功能集成
框架继承了实验开发中常用的功能，比如虚影、高亮、空间限制、物体旋转、物体抓取、物体标签、限制移动等等功能，这些功能都汇聚到FeaturesObjectController脚本中，只需要添加此脚本，即可进行相应的功能配置。

# 功能控制端FeaturesObjectController
![](https://github.com/iothua/MFrameworkCore/blob/develop/WikiPng/featureObjectController.jpg)

# 仪器端EquipmentBase
在Home中对框架的简介中，介绍过，该框架适合实验类项目。也就是大部分的交互提示是距离检测、碰撞、射线等等。Equipment是所有仪器的基类。它与[功能控制端FeaturesObjectController](#功能控制端featuresobjectcontroller)关联。
用于外部基于距离检测以及EquipmentBase扩展出更多的仪器。它主要提供了以下方法：
## IsEnable属性
说明：是否激活仪器
## ModelNode属性
说明：仪器下的模型节点
## EffectNode属性
说明：仪器下的特效节点
## FeaturesObject属性
说明：该仪器的[功能控制端FeaturesObjectController](#功能控制端featuresobjectcontroller)对象。
## Collider属性
说明：仪器碰撞体对象
## OnInitializeEquipment()方法
说明：仪器数据初始化，一般在Start()调用。
## OnInitializeEquipment_Editor()
说明：仪器数据初始化，一般在代码创建仪器模型时，Editor下调用
## OnDistanceNotRelease()方法
说明：当抓取到的物体，没有跟任何物体进行交互时，释放操作时会触发此方法，前提是它仪器绑定了距离检测点。
## IsCanInteraction()
说明：判断两个仪器之间是否可以进行交互。
## OnDistanceEnter()
说明：当抓取的物体第一次考虑另一个仪器并且允许交互时会执行此方法。
## OnDistanceStay()
说明：当抓取的物体一直在另一个仪器的交互范围内时，该方法会一直执行。
## OnDistanceExit()
说明：当抓取的物体离开另一个可交互的仪器时，则会执行此方法。

## OnDistanceRelease()
说明：当抓取的物体在另一个仪器的范围内释放时，会执行此事件。

**注意：以上的OnDistanceEnter、OnDistanceStay、OnDistanceExit、OnDistanceRelease都要满足一个前提条件，就是该仪器下添加了距离检测点（EquipmentIntecation），只有添加了此脚本两者物体进行交互时，才会触发这些方法。**

