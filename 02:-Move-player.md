
2.1　Before you read
--------------------------------------------------



### Rigidbody2D Class

The Rigidbody2D class essentially provides the same functionality in 2D that the Rigidbody class provides in 3D.

learn more [Rigidbody2D](http://docs.unity3d.com/ja/current/ScriptReference/Rigidbody2D.html)



### Input Class

Input Class manage input method Keyboard, JoyStick Controller and so on.

In mobile device, this Class can access  acceleration sensor, gyro sensor.

Learn more [Input](http://docs.unity3d.com/ja/current/ScriptReference/Input.html)



### How to Attach?


#### Attach Player.cs

1. Drag and drop GameObject in hierarchy

![](images/game/02/script_attach_hierarchy.png)
<br/>fig 2.1:


2\.  Drag and drop in Inspector

![](images/game/02/script_attach_inspector.png)
<br/>fig 2.2:



3\.  Click [Add Component] button 

![](images/game/02/script_attach_add_component.png)
<br/>fig 2.3:


2.2　Make GameObject from Prefab
--------------------------------------------------------------

Make GameObject form prefab


![](images/game/02/drag_prefab.png)
<br/>fig 2.4:



2.3　Ready for Player
--------------------------------------------------

Attach GameObject **Rigidbody2D** to Player.

This tutorial does not use Gravy effect. So **Gravity Scale** is **0** in inspector (fig 2.5)


![Playerゲームオブジェクトのインスペクター](images/game/02/rb2_gravity_zero.png)
<br/>図2.5:   GameObject(Player) inspector


If **Apply Root Motion** is checked in **Animator**, do check is off.


![](images/game/02/anim_root_motion.png)
<br/>fig 2.6:



###  Why don’t check Apply Root Motion? 

“Apply Root Motion” is used 3D model animation controlled. 

but this function use for 2D model, player does not work.



2.4　Attach script to Player
------------------------------------------------------------

###  Make script file


Select `Assets -> Create -> C# Script` and  save name **Player**.


![](images/game/02/create_script.png)
<br/>fig 2.7:



 Save area is fig.  format\_number **Scripts**


![](images/game/02/create_player_cs.png)



###  Write script


Double click file Player.cs and write in **Monodevelop**.


![](images/game/02/monodevelop.png)


 Move action use cursor keys, and script method `Input.GetAxisRaw(string axisName)`



### Input.GetAxisRaw

Returns the value of the virtual axis identified by axisName with no smoothing filtering applied.

The value will be in the range -1...1 for keyboard and joystick input. 

Since input is not smoothed, keyboard input will always be either -1, 0 or 1. 

This is useful if you want to do all smoothing of keyboard input processing yourself.


**rigidbody2D.velocity** use cursor key or joystick input for Player’s move, direction, velocity. 



### Velocity vector?

Velocity vector show direction and velocity.

Others,  more information How to use vector in Unity, open Unity document [VectorCookbook](http://docs.unity3d.com/ja/current/Manual/VectorCookbook.html)


implement code is below.



Player.cs

```cs
using UnityEngine;
using System.Collections;

public class Player : MonoBehaviour
{
    // move speed
    public float speed = 5;

    void Update ()
    {
		// left, right
		float x = Input.GetAxisRaw ("Horizontal");
		
		// up, down
		float y = Input.GetAxisRaw ("Vertical");
		
		// move direction
		Vector2 direction = new Vector2 (x, y).normalized;
		
		// move direction and velocity
		GetComponent<Rigidbody2D>().velocity = direction * speed;
    }
}
```



###  Attach `Player.cs` to Player


Drag and drop script to GameObject Player.


![](images/game/02/script_attach_scene.png)
<br/>fig 2.8:



### Adjust **Main Camera**


Before play Game scene, you have to adjust Main Camera.

Projection change **Orthographic**,Size **3**.



![Main
Cameraのインスペクター](images/game/02/main_camera.png)
<br/>fig 2.9:  Inspector Main Camera

If you finish adjust camera, play game scene and push any cursor key.

Did player move correct?



### Save scene

Save scene in this lesson as**Scene** file

create `Scenes` directly and select `「File → Save Scene」`, Scene maned **Stage**



![](images/game/02/save_scene_menu.png)
<br/>fig 2.10:



![](images/game/02/saved_scene.png)
<br/>fig 2.11:



### Finish  this lesson 

This part is finished. If you get stuck, Download below project file and  go next part.

[Download project file](project/game_02_ShootingGame.zip)
