
This lesson create game scene background.

![](images/game/06/background_1.png)




``` {.emlist}
 1:  Background is made by three picture. 
 2:  Scroll[move] background.
 3:  each ones scroll deffent speed.
```



6.1　Show background picture
-------------------------------------------------

In order to scroll background, **paste texture in Quad**.

Create empty GameObject and name **Backgrounds**.


![](images/game/06/create_backgrounds.png)



6.2　Make Front
---------------------------------------

Next create Quad from `GameObject -> 3D Object -> Quad`.

And add Backgrounds as child elements name **Front**
**Backgrounds** and **Front** position is Transform**X 0 Y 0 Z
0**.



![](images/game/06/create_backgrounds_front.png)



Change Scale Front. **Scale is X 8 Y 6 Z 1**.



![](images/game/06/change_front_scale.png)

**Background-Front** drag and drop to Quad in `Materials directory`.



![](images/game/06/drag_front_material.png)



<br/>display full size background like fig 6.1?


![](images/game/06/changed_front_scale.png)
<br/>fig6.1:





### If don't display full size

Probably you may forget the setting of the main camera.
seeing picture confilm **Projection** and **Size**


![](images/game/06/main_camera.png)





6.3　Make Middle and Back
----------------------------------------------

duplicate **Front** and create **Middle** and **Back**





![](images/game/06/duplicate_front.png)





![](images/game/06/created_middle_and_back.png)





Change each materials Middle and Back.

Drag and drop materials to each hierarchy. 



![](images/game/06/drag_middle_and_back_material.png)



6.4　Adjust position
-----------------------------------------------

Change Front **Z position 0.1**, Middle **Z position 0.2**、Back **Z position 0.3**





![](images/game/06/front_position.png)





![](images/game/06/middle_position.png)





![](images/game/06/back_position.png)




It came to be displayed definitely.



![](images/game/06/background_2.png)



6.5　scroll background
--------------------------------------------------

Create **Background.cs** in Scripts directory.



Background.cs

```cs
using UnityEngine;

public class Background : MonoBehaviour
{
	// Scroll speed
	public float speed = 0.1f;
	
	void Update ()
	{
		// Value of Y change from 0 to 1 by time. return to 0 if it becomes 1 and repeat.
		float y = Mathf.Repeat (Time.time * speed, 1);
		
		// Create offset that shift value of Y
		Vector2 offset = new Vector2 (0, y);
		
		// Set up offset to materials
		GetComponent<Renderer>().sharedMaterial.SetTextureOffset ("_MainTex", offset);
	}
}
```



Attach **Background.cs** to each part Front, Middle, Back.



![](images/game/06/attach_background.png)


Check texture manu **Wrap Mode** is **Repeat**.

This function can scroll texture.



![](images/game/06/check_repeat.png)


Play game scene. Is a background scroll?

Change each texture scroll speed.

Front Speed **0.1**, Middle Speed **0.08**、Back Speed **0.02**





![Front](images/game/06/front_speed.png)
<br/>fig 6.2: Front





![Middle](images/game/06/middle_speed.png)
<br/>fig 6.3: Middle





![Back](images/game/06/back_speed.png)
<br/>fig 6.4: Back



Play game scene, each texture should be scrolled at different speed .



### Offset couldn't changed by sprite

There is reason why a background made by sprite.
Using by texture as sprite, offset could not change.


![うまくいかないという警告が出る](images/game/06/sprite_offset.png)
<br/>fig 6.5: Warning when it is not well





### Finish part of 6

This part is finished. If you get stuck, Download below project file and  go next part.

[Download project file](project/game_06_ShootingGame.zip)