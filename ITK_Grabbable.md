**ITK_Grabbable** is an interface that tells a blueprint that it can be grabbed. Characters with the grab component can grab and throw grabbables. Generally speaking, the players are the ones that can grab objects. By giving a blueprint the ITK_Grabbable interface, it can be used by actors that have the grab and throw components. Additionally, we need to make sure the collision preset is correct:

![](https://i.imgur.com/nKxJUlw.png)

**Grabbables have the following properties**

**Grab**

     Grabbables can be grabbed. an object that is grabbed is attached to the actor that grabs it, and will be carried by 
     said actor through the use of arrow components. NOTE: this is not done through the grabbable itself, but rather 
     through the GrabComponent of the actor that grabs the grabbable.

**Throw**

     Grabbables can be thrown. When a grabbable is being held by an actor that has grabbed it. that actor can throw that 
     grabbable. When thrown, the grabbable is detached from its holder and has a physics impulse applied to them. NOTE: 
     this is not done through the grabbable itself, but rather through the ThrowComponent of the actor that throws the 
     grabbable.

**Catch**

     This is done through blueprint. Grabbables can be catched through the use of a blueprint that tells it whether that 
     grabbable is mid air. if so, players that are not currently holding anything, will be capable of grabbing an object 
     that is mid air.

Example in blueprint:

![](https://i.imgur.com/62PKbtb.png)

**Use Blueprint Effect**

     this is a custom blueprint event. this has to be called through the object that grabs it, after it has been grabbed. 
     here you can define your own functionalities. For now, it is being used to set a boolean to true that tells the 
     grabbable that it is not touching the floor.

Calling the blueprint effect through BP_PlayerBase, after grabbing:

![](https://i.imgur.com/kh3fi8Y.png)

What the blueprint effect should do:

![](https://i.imgur.com/gDqJLFW.png)