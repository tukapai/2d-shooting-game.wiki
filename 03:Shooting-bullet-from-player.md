Last time, a player could move. Next, a player enable to shoot bullet continuous.  

### Parenting

![](images/game/03/solo.png)  
fig3.1:  

A word as "parenting" is relation between the GameObjects. 
Usually GameObject line like figure 3.1. These GameObjects is independence.  

![](images/game/03/parent_child_relationship.png)  
fig3.2:  
  
**GameObject 1 is parent** and **GameObject 2 is child** in figure 3.2. 
GameObject 2 which child is given influence from GameObject 1 which parent. 
For example, when parent moves or turns, child moves or turns, too.  


3.1　Make Player bullet
----------------------------------------------------

`Bullet_0` sprite that player bullet Drag and Drop for Scene View.  


![](images/game/03/drag_player_bullet.png)  
fig3.3:  

Named **Bullet**.  

![](images/game/03/player_bullet_name.png)  
fig3.4:  

3.2　Move Bullet of Player
--------------------------------------------------
Make bullet which when play game, fly to the screen upper part itself.  


![](images/game/03/player_bullet_move.png)  
3.5:  


### Make playerBullet to become parent

Make **empty GameObject**, named **PlayerBullet**.  


### Make empty GameObject
  
Empty GameObject can makes [Game Object] -> [Create Empty]. 
Empty GameObject means **attaching only Transform component**.  


![](images/game/03/create_empty.png)  
fig3.6:  

Attach "Rigidbody2D" on **PlayerBullet**, **Gravity Scale input 0**.  


![PlayerBulletゲームオブジェクトのインスペクター](images/game/03/rb2_gravity_zero.png)  
fig3.7: Inspector, GameObject of PlayerBullet  

Position of PlayerBullet make center in player.  

>In order to make it easy to adjust position of Player and PlayerBullet, Player and PlayerBullet position move (0, 0, 0).  


![](images/game/03/playerbullet_position.png)  
fig3.8:  

Duplicate Bullet. Right-click on GameObject of Bullet in Hierarchy window, click "Duplicate".  

![](images/game/03/bullet_duplicate.png)  


Each Bullet place as below. 
Left Bullet: **X -0.14 Y 0 Z 0**, Right Bullet: **X 0.14 Y 0 Z 0**.  


![](images/game/03/bullet_positions.png)  

And Drag and Drop 2 Bullet in order to make child of PlayerBullet.  


![](images/game/03/drag-bullets_1.png)  


![](images/game/03/drag-bullets_2.png)

Finally, PlayerBullet preserve as Prefab file.


![Prefabsフォルダを作成してください](images/game/03/create_prefab.png)  
fig3.9: Make folder named Prefabs.  


### Move Bullet

Next, make Bullet.cs file into Scripts directory. As Player move, bullet moving use "rigidbody2D.velocity". 
This time, the velocity vector should be changed only one time. 
Therefore the velocity vector is substituted in the **Start** method.


Bullet.cs

```cs
using UnityEngine;

public class Bullet : MonoBehaviour
{
    public int speed = 10;

    void Start ()
    {
		GetComponent<Rigidbody2D>().velocity = transform.up.normalized * speed;
    }
}
```


**PlayerBullet** attach to Bullet.cs. Don't **Bullet**.  


![](images/game/03/bullet_attach.png)  
fig3.10:  


As a test play the game. 
Flying to the screen upper part itself at the same time?  


![](images/game/03/bullet_play.png)  
fig3.11:  

Push **Apply**. Update Prefab of PlayerBullet.  

![](images/game/03/prefab_apply.png)  
fig3.12:  


3.3  Shoot bullet from player
------------------------------------------------------

Using Prefab is made **PlayerBullet**, GameObject is made from the script side and shoot bullet. 
Before that time, delete **PlayerBullet** of the Scene. 
Hierarchy window, right-click on GameObject of PlayerBullet and select Delete.  


![](images/game/03/playerbullet_delete.png)  
fig3.13:  

Start method call as **coroutine**, bullet shoot per o.o5 second.  


### **Coroutine**
When process to take time something and process to wait for something in Update method, the game progress is stopped until processing is finished. 
Such processing uses a **coroutine** possible to stand by until specific processing ends and stands by for several seconds. 
Please refer document [Coroutines](http://docs.unity3d.com/Manual/Coroutines.html) for more information.  


Player.cs

```cs
using UnityEngine;
using System.Collections;

public class Player : MonoBehaviour
{
	// move speed
	public float speed = 5;
	
	// PlayerBullet Prefab
	public GameObject bullet;
	
	// Start method call as coroutine
	IEnumerator Start ()
	{
		while (true) {
			// Bullet make at the same location and angle as a player
			Instantiate (bullet, transform.position, transform.rotation);
			// Wait 0.05 second
			yield return new WaitForSeconds (0.05f);
		}
	}
	
	void Update ()
	{
		// Move right and left
		float x = Input.GetAxisRaw ("Horizontal");
		
		// Move up and down
		float y = Input.GetAxisRaw ("Vertical");
		
		// Seek angle of move
		Vector2 direction = new Vector2 (x, y).normalized;
		
		// substitute move angle and speed
		GetComponent<Rigidbody2D>().velocity = direction * speed;
	}
}
```


A variable is declared as stated `public GameObject bullet;`, shown storing GameObject in Inspector. 
Store **PlayerBullet** Prefab this place.  


![](images/game/03/drag_prefab.png)  
fig3.14:  

As a test, play the game. bullet is launched?  


![](images/game/03/end.png)  
fig3.15:  



3.4　Sequence rendering of Sprite
----------------------------------------------
A bullet to be launched, but there is a feeling strange part. A bullet is above player. At this rate, a bullet doesn't seem to shot from the firing ports.


![弾がプレイヤーの上に表示されている状態](images/game/03/bad_layer_order.png)  
fig3.16: A bullet is above player.


![弾がプレイヤーの下に表示されている状態](images/game/03/good_layer_order.png)  
fig3.17: A bullet is under player.

### **Sorting Layer**

When change sequence of rendering, use **Sorting Layer**.
`Edit -> Project Settings -> Tags and Layers`


![](images/game/03/tags_and_layers.png)  

Push **"+"** button and add layer. Make 2 Layer, named **Bullet** and **Player**. 
**Layer order of Default, Bullet and Player. This order is rendering sequence.  


![](images/game/03/add_sorting_layer.png)  

Added Sorting Layer just now is applied.
Select 2 Bullet in Prefabs of PlayerBullet, Sorting Layer change Default to Bullet in Inspector.  


![](images/game/03/set_sorting_layers_1.png)  


Select GameObject of Player, Sorting Layer change Default to Player in Inspector.


![](images/game/03/set_sorting_layers_2.png)  


As a test play the game. A bullet is under player.
Finally, push **Apply**. Update Player Prefab.

### Finish part 03


This part is finished. If you get stuck, Download below project file and next part.

[Download file that project file in this part](project/game_03_ShootingGame.zip)