# 距离交互

距离交互是两个仪器之间进行交互，距离交互提供了两种交互。
* DistanceIntecation
DistanceIntecation距离交互是基于FeatureObjectControll类进行交互的，当带有FeatureObjectControll的两个物体进行交互时，会触发一系列距离事件。
* IntecationEquipment
EquipmentIntecation距离交互则是基于EquipmentBase类进行交互的。当两个带有EquipmentBase类的两个物体进行交互时，会触发距离检测和EquipmentBase的一系列事件。

* * *
不管是DistanceIntecation和IntecationEquipment参数配置是一致的，只不过IntecationEquipment多了一个Equipment属性，用于绑定该距离检测点所属那个仪器。
在距离交互中，有三个距离交互状态需要注意，分别是Receive、Send、All。

* send与Receive状态两者之间进行交互。
只有当抓取Send状态的物体时，才会与同TagID的距离状态为Receive的仪器进行交互。
![](https://github.com/iothua/MFrameworkCore/blob/develop/WikiPng/distanceInteraction_receive.jpg)

![](https://github.com/iothua/MFrameworkCore/blob/develop/WikiPng/distanceInteraction_send.jpg)
配置距离交互的相关属性，在这里同时可注册相关的事件。

* All状态只会与All状态交互，但是它不区分谁抓取，抓取两个物体中的任何一个，只要是在同一个TagID中，都会进行交互。
![](https://github.com/iothua/MFrameworkCore/blob/develop/WikiPng/distance_all.jpg)

