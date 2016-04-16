Last time, a player could move.
Next, a player enable to shoot bullet continuous.



### Parenting



![](images/game/03/solo.png)
<br/>fig3.1:



A word as "parenting" is relation  between the GameObjects.
Usually GameObject line figure 3.1. This GameObjects is independence.


![](images/game/03/parent_child_relationship.png)
<br/>fig3.2:



<br/>**GameObject 1 is parent** and **GameObject 2 is child** in figure 3.2.
GameObject 2 which child is given influence from GameObject 1 which parent.
For example, when parent moves or turns, child moves or turns, too.



3.1　Make Player bullet
----------------------------------------------------

`Bullet_0` sprite that player bullet Drag and Drop for Scene View.


![](images/game/03/drag_player_bullet.png)
<br/>図3.3:



Named **Bullet**.


![](images/game/03/player_bullet_name.png)
<br/>fig3.4:



3.2　Move Bullet of Player
--------------------------------------------------

Make bullet which when playing back game, flying to the screen upper part itself.



![](images/game/03/player_bullet_move.png)
<br/>図3.5:



### Make playerBullet to become parent

Make **empty GameObject**, named **PlayerBullet**.


### Make empty GameObject

Empty GameObject can makes [Game Object] -\> [Create Empty].
Empty GameObject means **attaching only Transform component**.




![](images/game/03/create_empty.png)
<br/>fig3.6:



Attach [Rigidbody2D] on **PlayerBullet**, **Gravity Scale** input **0**.


![PlayerBulletゲームオブジェクトのインスペクター](images/game/03/rb2_gravity_zero.png)
<br/>fig3.7: Inspector, GameObject of PlayerBullet




Position of PlayerBullet make center  in player.

>In order to make it easy to adjust position of Player and PlayerBullet, Player and PlayerBullet position move (0, 0, 0).


![](images/game/03/playerbullet_position.png)
<br/>fig3.8:



Duplicate Bullet. Right click on GameObject of Bullet in Hierarchy window, click "Duplicate".


![](images/game/03/bullet_duplicate.png)



Each Bullet place as below. 
</br>Left Bullet: **X -0.14 Y 0 Z 0**, Right Bullet: **X 0.14 Y 0 Z 0**


![](images/game/03/bullet_positions.png)



And Drag and Drop 2 Bullet make child of PlayerBullet.


![](images/game/03/drag-bullets_1.png)





![](images/game/03/drag-bullets_2.png)



Finally, PlayerBullet preserve as Prefab file.


![Prefabsフォルダを作成してください](images/game/03/create_prefab.png)
<br/>図3.9: Make folder named Prefabs.



### Move Bullet

Next, make Bullet.cs file into Scripts folder. As Player move, bullet moving use rigidbody2D.velocity.
This time, the velocity vector should be changed only one time. Therefore the velocity vector is substituted in the **Start** method.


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
<br/>fig3.10:



As a test playing back the game.
Flying to the screen upper part itself at the same time?


![](images/game/03/bullet_play.png)
<br/>fig3.11:



Push **Apply**. Update Prefab of PlayerBullet.


![](images/game/03/prefab_apply.png)
<br/>fig3.12:



3.3  Shoot bullet from player
------------------------------------------------------

Using Prefab is made **PlayerBullet**, GameObject is made from the script side and shoot bullet.
before that time, Delete **PlayerBullet** of the Scene. Hierarchy window, click the right button on GameObject of PlayerBullet and select Delete.


![](images/game/03/playerbullet_delete.png)
<br/>fig3.13:



Start method call as **coroutine**, bullet shoot per o.o5 second.


### **Coroutine**

When you call a function, it runs to completion before returning. This effectively means that any action taking place in a function must happen within a single frame update; a function call can’t be used to contain a procedural animation or a sequence of events over time. As an example, consider the task of gradually reducing an object’s alpha (opacity) value until it becomes completely invisible.
Please refer document [Coroutines](http://docs.unity3d.com/ja/current/Manual/Coroutines.html) for more information.





Player.cs

```cs
using UnityEngine;
using System.Collections;

public class Player : MonoBehaviour
{
	// move speed
	public float speed = 5;
	
	// Prefab ofPlayerBullet
	public GameObject bullet;
	
	// Start method call as coroutine
	IEnumerator Start ()
	{
		while (true) {
			// Bullet make at the same location and angle as a player
			Instantiate (bullet, transform.position, transform.rotation);
			// Wait0.05 second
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



A variable is declared as stated `public GameObject bullet;`, place is shown on Inspector by storing GameObject.
Prefab of **PlayerBullet** store this place.


![](images/game/03/drag_prefab.png)
<br/>fig3.14:



As a test, play back game. bullet is launched?


![](images/game/03/end.png)
<br/>fig3.15:



3.4　Sequence rendering of Sprite
----------------------------------------------

弾が発射されるようになりましたが、ここで気になる点があります。弾がプレイヤーの上に表示されてしまっています。これでは発射口からたまが出ていることにならず違和感を覚えます。
A bullet to be launched, but There is a feeling strange part. A bullet is above player. At this rate, a bullet doesn't seem to shot from the firing ports.




![弾がプレイヤーの上に表示されている状態](images/game/03/bad_layer_order.png)
<br/>図3.16: A bullet is above player.





![弾がプレイヤーの下に表示されている状態](images/game/03/good_layer_order.png)
<br/>図3.17: A bullet is under player.





### **Sorting Layer**

スプライトの描画順を変更するには**Sorting Layer**を使用します。
`Edit -> Project Settings -> Tags and Layers`を選択してください。
Change sequence of rendering, use **Sorting Layer**.
`Edit -> Project Settings -> Tags and Layers`


![](images/game/03/tags_and_layers.png)



「**+**」ボタンを押してレイヤーを追加します。レイヤー名が**Bullet**と**Player**の2つを作成します。
**必ず順序は上からDefault、Bullet、Playerにしてください。この順序が描画順になります。**
Push **"+"** button and add layer. Make 2 Layer,  named **Bullet** and **Player**.
**Layer sequence must be Default, Bullet, Player. This sequence is rendering sequence.


![](images/game/03/add_sorting_layer.png)



次に、先ほど追加したSorting Layerを適用します。
PlayerBulletブレハブの中のBulletを2つ選択し、インスペクターにあるSorting
LayerをDefaultからBulletへ変更します。
Added Sorting Layer just now is applied.
Select 2 Bullet in Prefabs of PlayerBullet, Sorting Layer change Default to Bullet in Inspector.


![](images/game/03/set_sorting_layers_1.png)



Playerゲームオブジェクトを選択し、インスペクターにあるSorting
LayerをDefaultからPlayerへ変更します。
Select GameObject of Player, Sorting Layer change Default to Player in Inspector.


![](images/game/03/set_sorting_layers_2.png)



ゲームを再生してみましょう。弾がプレイヤーの下に描画されるようになったはずです。
最後に、PlayerのPrefabを更新しましょう。
As a test play back the game. A bullet is under player.
Finally, push **Apply**. Update Prefab of Player.

### Finish part 01


This part is finished. If you get stuck, Download below project file and next part.

[Download file that project file in this part](project/game_03_ShootingGame.zip)
