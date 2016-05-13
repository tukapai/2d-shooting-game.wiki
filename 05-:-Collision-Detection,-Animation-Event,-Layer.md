Shooting game judge hitting, **"If hit a bullet, player is put out."** 
Component of judging function named Collider use in Unity.  

### Collider

Collider is relate with physical behavior of Rigidbody. 
Rigidbody move **Collision Detection**, Collider is enable to judge hitting. 
Please refer document [Physics Components](http://docs.unity3d.com/Manual/UsingComponents.html) for more information.  


5.1　Attach Collision Detection in Player
----------------------------------------------------------
Attach Player to **Box Collider 2D**. 
**Size** input **X 0.06 Y0.06**, it's correspond with 4 Dots.  


![](images/game/05/attached_box_collider2d.png)  
fig5.1:  

### Put into a Trigger

Put into a Trigger. Check the box **Is Trigger** in **Box Collider 2D**.  


![](images/game/05/is_trigger_player.png)  
fig5.2:  


### **Trigger**

Usually, Collider repel each other. 
But put into a Trigger that no need to repel. 
In order to put into a Trigger, check the box **Is Trigger** in Collider. 
If so Collider is to slip through each other. 
Trigger is caused some kind of event.


5.2　Attach Collision Detection on Enemy
--------------------------------------------------------

Attach **Polygon Collider 2D** on Enemy. But Collider size is mismatch.   


![](images/game/05/default_polygon_collider2D.png)  
fig5.3:  

### Polygon Collider 2D generates the shape of the collider based on mesh.

In default, Collider generates based on mesh. 
The shape of the mesh is able to edit to some extent by Texture Import Settings.  


![Texture TypeをAdvancedにしてMeshTypeやExtrude Edgesを編集する](images/game/05/sprite_mesh.png)  
fig5.4: Texture Type change Advanced and edit MeshType, Extrude Edges.  


Edit the shape of the Collider. Collider is able to edit by pushing shift key.   


### Edit Polygon Collider 2D

Collider is able to edit in component Polygon Collider 2D by pushing "Edit Collider" button.  

![Polygon Collider 2Dコンポーネントの「Edit Collider」ボタン](images/game/05/edit_collider_button.png)  
fig5.5: "Edit Collider" button in component Polygon Collider 2D  


#### How to edit

When a mouse pointer is brought close to a green line of a collider, green ■ appear. 
By clicking green ■, ■ is able to move the peak in the part. 
When new peak make on green line, cursor is brought close to a green line and appear ■, so drug ■. 
If delete ■, clicked while pressing a command key.  

![](images/game/05/edit_polygon_colider2D.png)  
fig5.6:  


![](images/game/05/custom_polygon_collider2D_1.png)  
fig5.7:  


### Change Trigger

Make Enemy to Trigger. Check **Is Trigger** in **Polygon Collider 2D**.  


![](images/game/05/enemy_is_trigger.png)  
fig5.8:  


5.3　Attach Collider Detection the Bullet
--------------------------------------------------

### Attach Collider

Attach **Polygon Collider 2D** in Bullet each other in PlayerBullet and **Circle Collider 2D** in EnemyBullet.
Make **Radius input 0.14** and make it the same size as Circle Collider 2D.


![](images/game/05/collider-bullets.png)  
fig5.9:  


Take time and effort to make Collider with the same shape. 
`Copy Component -> Paste Component Values`.  

### Copy Component

When click on component character or click gear icon, appear menu like fig5.11. 
This menu is in order to control Component.  


![](images/game/05/copy_component.png)  
fig5.10:  


![同じ内容のコンポーネントを追加する](images/game/05/paste_component_as_new.png)  
fig5.11: Add the same contents Component  


![コンポーネントの値を同じにする](images/game/05/paste_component_values.png)  
fig5.12: Make the same numerical value  


### Make Trigger

Collider makes Trigger. Collider that Bullet each other in PlayerBullet and EnemyBullet is checked **Is Trigger**.


![](images/game/05/is_trigger_polygon.png)  
fig5.13:  


![](images/game/05/is_trigger_circle.png)  
fig5.14:  


When setting is done, **Apply** prefab and delete bullet on Scene each other.  

5.4　Detect Collision Detection in script
--------------------------------------------------------------
For acquire Collision Detection trigger in script, need to use **"OnTriggerEnter2D" "OnTriggerStay2D" "OnTriggerExit2D"**.  


### "OnTriggerEnter2D""OnTriggerStay2D""OnTriggerExit2D」"

Method of acquire Collision Detection trigger is 3 kinds. 
Use these appropriately according to the condition. 
Please refer document [MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html) for more information.  

This time, Player is implemented by the specification as "hit something and explode".  


Spaceship.cs

```cs
using UnityEngine;

[RequireComponent(typeof(Rigidbody2D))]
public class Spaceship : MonoBehaviour
{
	// Move speed.
	public float speed;
	
	// Shoot delay.
	public float shotDelay;
	
	// Bullet Prefab.
	public GameObject bullet;
	
	// Whether shoot or on't shoot.
	public bool canShot;
	
	// explosion Prefab.
	public GameObject explosion;
	
	// Make explosion.
	public void Explosion ()
	{
		Instantiate (explosion, transform.position, transform.rotation);
	}
	
	// Make bullet.
	public void Shot (Transform origin)
	{
		Instantiate (bullet, origin.position, origin.rotation);
	}
	
	// Move spaceship.
	public void Move (Vector2 direction)
	{
		GetComponent<Rigidbody2D>().velocity = direction * speed;
	}
}
```


In inspector, Explosion store Prefab of Spaceship each of Player and Enemy.  


![](images/game/05/spaceship_explosion.png)  
fig5.15:  


Add code in order to detect Collision Detection of Player.  


Player.cs

```cs
using UnityEngine;
using System.Collections;

public class Player : MonoBehaviour
{
    // Spaceship component
    Spaceship spaceship;

    IEnumerator Start ()
    {
        // Acquire Spaceship component.
        spaceship = GetComponent<Spaceship> ();

        while (true) {

            // Bullet made at the same player as a location and angle.
            spaceship.Shot (transform);

            // Wait for input shotDelay.
            yield return new WaitForSeconds (spaceship.shotDelay);
        }
    }

    void Update ()
    {
        // Move right and left.
        float x = Input.GetAxisRaw ("Horizontal");

        // Move up to down.
        float y = Input.GetAxisRaw ("Vertical");

        //Seek direction moving.
        Vector2 direction = new Vector2 (x, y).normalized;

        // Move Spaceship.
        spaceship.Move (direction);
    }

    // Invoke when hit in a moment.
    void OnTriggerEnter2D (Collider2D c)
    {
        // Delete bullet.
        Destroy(c.gameObject);

        // Explosion.
        spaceship.Explosion();

        // Delete Player.
        Destroy (gameObject);
    }
}
```

Play the game in this condition.  


![](images/game/05/explode_forever.png)  


5.5　Control of explosion  
--------------------------------------

### setting loop of animation

Select Animation file of **Explode**, remove check of **"Loop Time"** in Inspector. 
By doing this, explosion animation play only once.  


![](images/game/05/loop_time.png)  


5.6　After ExplodeDelete GameObject
--------------------------------------------------------------
Even if Animation is to be out of loop, GameObject stay behind. 
So animation finished, delete GameObject to use function `Destroy` in script. 
Make file **Explosion.cs** and attach Prefab in Explosion.  


![](images/game/05/attach_explosion_script.png)  


Explosion.cs

```cs
using UnityEngine;

public class Explosion : MonoBehaviour
{
    void OnAnimationFinish ()
    {
        Destroy (gameObject);
    }
}
```


### Animation Event

After animation is ended, invoke **OnAnimationFinish method** in **Explosion.cs**. 
Select `Window -> Animation` and display Animation view.  


![](images/game/05/menu_animation.png)  


When Animation view tag drag, enable to move to another tab.  


![](images/game/05/drag_animation_tab.png)  


So Explosion Prefab drag to Scene, make GameObject.  


![](images/game/05/drag_explosion_prefab.png)  


Confirm information on Explode is displayed to Animation view **while selecting Explosion GameObject**.  


![](images/game/05/select_explosion_gameobject.png)  


Add AnimationEvent while referring fig 5.17.  


![](images/game/05/add_animation_event.png)  
fig5.16:  

 
After Event add, delete **Explosion GameObject**. 
Play the game and confirm **Explosion GameObject** delete after explosion.  


5.7　The area where a bullet and an enemy are deleted is made.
----------------------------------------------------------------

If it's the condition now, launched bullet and enemy move to outside of a screen endlessly. 
So make the area where a bullet and an enemy are deleted. 
Make **Empty GameObject** and named **DestroyArea**.  
Attach **Box Collider 2D** and Check **Is Trigger**. 
**Size input X 9 Y 7**.

![](images/game/05/create_destroyarea.png)  
fig5.17:  


When Bullet hit DestroyArea, **if bullet go out of DestroyArea**, DestroyArea makes that bullet will be deleted. 
Make **DestroyArea.cs**, attach DestroyArea.  

DestroyArea.cs

```cs
using UnityEngine;

public class DestroyArea : MonoBehaviour
{
    void OnTriggerExit2D (Collider2D c)
    {
        Destroy (c.gameObject);
    }
}
```


![](images/game/05/attach_destroyarea_script.png)  


Play the game and confirm.  


![](images/game/05/bad_play_destroyarea.png)  
fig5.18:  


At the same time play, Player is exploded and DestroyArea is deleted.  


### Why Player is exploded?


Cause is simply. **OnTriggerEnter2D** method is described **Player.cs** is invoked. 
Therefore DestroyArea is deleted. 
If GameObject is in Collider, **OnTriggerEnter2D** must be invoked.  


**Layer** is used as one of the ways to solve this problem.  

### Control Collision Detection in Layer

Attach Collider in GameObject in order to detect Collision Detection, but Collision Detection may not always generate any each Colliders. I have to hold restriction for Collision Detection as follows in this shooting game at least.


``` {.emlist}
 1: Don't hit PlayerBullet and Player
 2: Don't hit EnemyBullet and Enemy
 3: Don't hit PlayerBullet and EnemyBullet
 4: Don't hit PlayerBullets
 5: Don't hit EnemyBullets
 6: Don't hit Enemys each other
 7: Don't hit Players each other
```


When doing the restriction above‐mentioned, the easiest way is **to control Collision Detection by a layer**.  

#### Setting Layer

In order to use Layer, register Layer. 
`Edit → Project Settings → Tags and Layers`.  


![](images/game/05/tag_and_layers.png)  
fig5.19:  


### Layer

Layer is the often used function to set up some restriction. 
There are various uses in Collision Detection and rendering of camera and light of camera. 
Please refer document [Layers](http://docs.unity3d.com/Manual/Layers.html) for more information.  

This time, 6 Layer is prepared.  


``` {.emlist}
 1:  Player
 2:  Enemy
 3:  Bullet (Player)
 4:  Bullet (Enemy)
 5:  DestroyArea
```


![](images/game/05/layer_list.png)  
fig5.20:  


#### Control Collision Detection by the Layer

Control Collision Detection by the Layer registered a short while ago.
**Edit -> Project Settings -> Physics 2D**.


![](images/game/05/physics2D.png)  
fig5.21:  


**Layer Collision Matrix** is used in order to whether detect Collision Detection or not detect. 
All check default. 
Check remove like fig5.23.  


![チェクを外すとそのレイヤー同士は当たり判定がなくなる](images/game/05/layer_collision_matrix.png)  
fig5.22: Remove heck, Collision Detection between the layer is invalid.  


Set a layer as each of GameObject and Prefab like the following figure.  


![](images/game/05/layer_destroyarea.png)  


### Child also apply it together. 

When change the setting of parent element, Child element can also apply it together. 
Display dialog like fig5.24.  


![子要素のレイヤーをまとめて変更するかのダイアログ](images/game/05/apply_all.png)  
fig5.23: The dialogue of whether the layer of a child element is changed together  


![](images/game/05/layer_enemy.png)


![](images/game/05/layer_enemy_bullet.png)


![](images/game/05/layer_player.png)


![](images/game/05/layer_player_bullet.png)


### Control layer by script

Control of some degree **Layer Collision Matrix** became possible by Collision Detection.
But **Collision Detection ignore only specific case** occur this time.
I explain in `Why Player is exploded?`.

#### When Player hit DestroyArea, want to invoke OnTriggerExit2D, and not OnTriggerEnter2D.  

There is a way to deal with a script as one of ways. 
Layer information is able to get from **gameObject**. 
It's a figure that it can be gotten, so the layer name set in **Tags and Layers** in Project Settings from the numerical value is gotten. 
Here I want you to take care, Player have 2 Collision Detection Enemy and EnemyBullet.  


Player.cs

```cs
using UnityEngine;
using System.Collections;

public class Player : MonoBehaviour
{
    // Spaceship component
    Spaceship spaceship;

    IEnumerator Start ()
    {
        // Acquire Spaceship component.
        spaceship = GetComponent<Spaceship> ();

        while (true) {

            // Bullet make at the same location and angle as a player.
            spaceship.Shot (transform);

            // Wait for input shotDelay.
            yield return new WaitForSeconds (spaceship.shotDelay);
        }
    }

    void Update ()
    {
        // Move right and left.
        float x = Input.GetAxisRaw ("Horizontal");

        // Move up to down.
        float y = Input.GetAxisRaw ("Vertical");

        // Seek direction moving.
        Vector2 direction = new Vector2 (x, y).normalized;

        // Move Spaceship.
        spaceship.Move (direction);
    }

    // Invoke when hit in a moment.
    void OnTriggerEnter2D (Collider2D c)
    {
        // Invoke Layer name.
        string layerName = LayerMask.LayerToName(c.gameObject.layer);

        // If layer name is Bullet (Enemy), delete bullet.
        if( layerName == "Bullet (Enemy)")
        {
            // Delete bullet.
            Destroy(c.gameObject);
        }

        // If layer name is Bullet (Enemy) or Enemy, explode Player.
        if( layerName == "Bullet (Enemy)" || layerName == "Enemy")
        {
            // Explosion.
            spaceship.Explosion();

            // Delete Player.
            Destroy (gameObject);
        }
    }
}
```


Setting finish, play the game. Player isn't deleted.  


![](images/game/05/good_play_destroyarea.png)  
fig5.24:  


### Enemy Collision Detection

Enemy explode **when hit PlayerBullet**, Enemy delete at the same time. 
Addition of a cord, like a Player, DestroyArea is considered,  
Explosion animation make by Explosion Prefab `spaceship.Explosion()` invoke and explosion animation make from Explosion Prefab. 
At last, Enemy delete by Destroy.  


Enemy.cs

```cs
using UnityEngine;
using System.Collections;

public class Enemy : MonoBehaviour
{
    // Spaceship component.
    Spaceship spaceship;

    IEnumerator Start ()
    {

        // Acquire Spaceship component.
        spaceship = GetComponent<Spaceship> ();

        // Enemy move to the minus direction of a Y axis of a local coordinate.
        spaceship.Move (transform.up * -1);

        // If canShot is false, coroutine finish.
        if (spaceship.canShot == false) {
            yield break;
        }

        while (true) {

            // Acquire all child elements.
            for (int i = 0; i < transform.childCount; i++) {

                Transform shotPosition = transform.GetChild(i);

                // Bullet shoot ShotPosition as a location and angle.
                spaceship.Shot (shotPosition);
            }

            // Wait for input shotDelay.
            yield return new WaitForSeconds (spaceship.shotDelay);
        }
    }

    void OnTriggerEnter2D (Collider2D c)
    {
        // Acquire layer name.
        string layerName = LayerMask.LayerToName(c.gameObject.layer);

        // When layer name isn't Bullet (Player), do nothing.
        if( layerName != "Bullet (Player)") return;

        // Delete bullet.
        Destroy(c.gameObject);

        // Explosion.
        spaceship.Explosion();

        // Delete enemy.
        Destroy(gameObject);
    }
}
```


Play the game. Is it go well?


![プレイヤーがエネミーの弾に当たった状態](images/game/05/end_1.png)    
fig5.25: It's condition that EnemyBullet hit Player.  


![エネミーがプレイヤーの弾に当たった状態](images/game/05/end_2.png)  
fig5.26: It's condition that Player hit EnemyBullet.  


5.8　Eliminate PlayerBullet GameObject
----------------------------------------------------------------

Bullet GameObject delete but a parent of PlayerBullet GameObject don't delete.
If bullet keep firing, PlayerBullet keeps staying as trash. So PlayerBullet have to delete.
Any way to delete PlayerBullet, but PlayerBullet isn't GameObject that influence other.
So deal with this problem the easiest way, **delete n seconds after**.

Bullet.cs

```cs
using UnityEngine;

public class Bullet : MonoBehaviour
{
	// Bullet move speed.
	public int speed = 10;
	
	// Time from GameObject generate to delete.
	public float lifeTime = 5;
	
	void Start ()
	{
		// Enemy move to the minus direction of a Y axis of a local coordinate.
		GetComponent<Rigidbody2D>().velocity = transform.up.normalized * speed;
		
		// GameObject delete after lifeTime second.
		Destroy (gameObject, lifeTime);
	}
}
```


PlayerBullet delete after 1 second and EnemyBullet delete after 5 second.  


![](images/game/05/bullet_lifetime_playerbullet.png)  


![](images/game/05/bullet_lifetime_enemybullet.png)  


### Finish part05

This part is finished. If you get stuck, Download below project file and next part.

[Download file that project file in this part](project/game_05_ShootingGame.zip)