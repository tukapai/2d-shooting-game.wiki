前章では音を付けました。 
この章では小さなことですが、実装や修正した方が良い部分を説明していきます。  
Last time, attach music. 
This part, but a small matter, I explain to have better to implement and modify some part.  

9.1　Attach Player's movement restriction
------------------------------------------------------

今のままではプレイヤーは画面外へ移動できてしまいます。 
これを画面内のみ移動できるようにしましょう。 
今回は移動の制限にカメラのビューポートとMathf.Clampを使用します。  
By the state now, Player can move out of screen. 
So Player will can move only in the screen. 
Movement restriction use for View Port of a camera and Mathf.clamp.  


### **View Port**

カメラが映る範囲のことを指します。ビューポートでは正規化された値を使用するので範囲は0から1の間となります。 
普段は画面いっぱいに表示されるので値は **X 0 Y 0 Width 1 Height 1**となります。  
Range of coming out is View Port. Because View Port use normalization numerical value, View Port range is between 0〜1. 
Usually View Port is displayed fully screen, numerical value is **X 0 Y 0 Width 1 Height 1**.  


![](images/game/09/view_port.png)  


Please refer document [Camera](http://docs.unity3d.com/Manual/class-Camera.html) for more information.  


これから実装するプレイヤーの移動制限は**ゲームの画面サイズが600x450**でなければうまく動作しません。もう一度正しく設定されているか確認しましょう。  
Now implement Player's movement restriction, **Game screen size need 600x450**, otherwise game isn't run well. 
Game size confirm whether it's set right again.  


![](images/game/09/selected_screen_size.png)  


### Modify range of DestroyArea


DestroyAreaの範囲を背景やカメラの表示範囲と同じにします。 
**Box Collider 2D**の**Sizeを X 8 Y 6**にします。  
The range of DestroyArea make same as displaying range of the background and the camera. 
**Size input X 8 Y 6** in **Box Collider 2D**.  


![背景とカメラのと同じ範囲](images/game/09/change_destroy_area.png)  
fig9.1: Make same as displaying range of the background and the camera.  


### Change way to move Player  

ここでプレイヤーの移動方法を変更します。 
プレイヤーの移動制限を行うのにMathf.Clampを使用します。 
これは**transform.position**の位置情報を使用して制限を行うものです。 
ですが自動で位置情報を更新する物理挙動（今回はrigidbody2D.velocity）とMathf.Clampでの移動制限を行うと、不都合なことが起こります。 
それは、物理挙動によって移動した後に移動制限をかけなければいけないということです。 
つまり**一度移動範囲外に出た後、範囲内に強制的に移動する**事になります。 
その状態を確認してみましょう。 
**Player.cs**に移動制限のコードを追加します(Clampメソッド)。  
Change way to move. 
Use Mathf.Clamp in order to restrict moving. 
Mathf.Clamp restrict to use position information of **transform.position**. 
But if you restrict to move by Mathf.Clamp and physical behavior（rigidbody2D.velocity） that upgrades position information automatically, an problem happens. 
This problem is after move by physical behavior, Player have to be restricted to move. 
In short, **after once move out of range, move in the range forcibly**. 
Add code restrict to move(Clamp method) in **Player.cs**.  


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
		// Acquire Spaceship component
		spaceship = GetComponent<Spaceship> ();
		
		while (true) {
			
			// Make bullet at the same Player as a location and angle.
			spaceship.Shot (transform);
			
			// Sound shot SE
			GetComponent<AudioSource>().Play();
			
			// Wait for input shotDelay second
			yield return new WaitForSeconds (spaceship.shotDelay);
		}
	}
	
	void Update ()
	{
		// Move right and left
		float x = Input.GetAxisRaw ("Horizontal");
		
		// Move up and down
		float y = Input.GetAxisRaw ("Vertical");
		
		// Seek moving angle
		Vector2 direction = new Vector2 (x, y).normalized;
		
		// Move
		spaceship.Move (direction);
		
		// Restrict moving
		Clamp();
	}
	
	void Clamp ()
	{
		// Acquire world coordinate in the bottom left of the screen from Viewport
		Vector2 min = Camera.main.ViewportToWorldPoint(new Vector2(0, 0));
		
		// Acquire world coordinate in the bottom left of the screen from Viewport
		Vector2 max = Camera.main.ViewportToWorldPoint(new Vector2(1, 1));
		
		// Acquire Player coordinate
		Vector2 pos = transform.position;
		
		// Restrict so that the location of the player fit in the screen.
		pos.x = Mathf.Clamp (pos.x, min.x, max.x);
		pos.y = Mathf.Clamp (pos.y, min.y, max.y);
		
		// The numerical value with the restriction make the location of the player.
		transform.position = pos;
	}
	
	// Invoke when hit in a moment
	void OnTriggerEnter2D (Collider2D c)
	{
		// Acquire layer name
		string layerName = LayerMask.LayerToName(c.gameObject.layer);
		
		// If layer name is "Bullet (Enemy)", delete bullet
		if( layerName == "Bullet (Enemy)")
		{
			// Delete bullet
			Destroy(c.gameObject);
		}
		
		// If layer name is "Bullet (Enemy)" or "Enemy", explode Player
		if( layerName == "Bullet (Enemy)" || layerName == "Enemy")
		{
			// Explode
			spaceship.Explosion();
			
			// Delete Player
			Destroy (gameObject);
		}
	}
}
```



この状態で、ゲームを再生して画面端に移動してみてください。プレイヤーが削除されるはずです。 
図9.2は画面端（-4,-3）に移動した時の画像です。 
本来であればプレイヤーのコライダーはDestroyAreaのコライダー内に含まれているので**OnTriggerExit2D**は呼ばれないはずですが、呼ばれてしまいます。 これは、**DeastoryAreaのコライダー外に移動してしまっている**事になります。  
In this state, play the game. May be delete Player. 
The figure 9.2 is Player moving to the end of the screen. 
Player collider contains DestroyArea Collider, **OnTriggerExit2D** should not be invoked, this case is invoked. 
This problem is caused by **Player move out of DestroyArea Collider**.  

![](images/game/09/player_and_destroyarea.png)  
fig9.2:  


そこで、プレイヤーの移動は**rigidbody2D.velocity**を使用せず、**transform.position**のみで行うようにします。  
So Player moving don't use **rigidbody2D.calocity**, and using only **transform.position**.  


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
		// Acquire Spaceship component
		spaceship = GetComponent<Spaceship> ();
		
		while (true) {
			
			// Make bullet at the same Player as a location and angle.
			spaceship.Shot (transform);
			
			// Sound shot SE
			GetComponent<AudioSource>().Play();
			
			// Wait for input shotDelay second
			yield return new WaitForSeconds (spaceship.shotDelay);
		}
	}
	
	void Update ()
	{
		// Move right and left
		float x = Input.GetAxisRaw ("Horizontal");
		
		// Move up and down
		float y = Input.GetAxisRaw ("Vertical");
		
		// Seek moving angle
		Vector2 direction = new Vector2 (x, y).normalized;
		
		// Restrict moving
		Move (direction);
		
	}
	
	// Move Spaceship
	void Move (Vector2 direction)
	{
		// Acquire world coordinate in the bottom left of the screen from Viewport
		Vector2 min = Camera.main.ViewportToWorldPoint(new Vector2(0, 0));
		
		// Acquire world coordinate in the bottom left of the screen from Viewport
		Vector2 max = Camera.main.ViewportToWorldPoint(new Vector2(1, 1));
		
		// Acquire Player coordinate
		Vector2 pos = transform.position;
		
		// Add moving quantity
		pos += direction  * spaceship.speed * Time.deltaTime;
		
		// Restrict so that the location of the player fit in the screen.
		pos.x = Mathf.Clamp (pos.x, min.x, max.x);
		pos.y = Mathf.Clamp (pos.y, min.y, max.y);
		
		// The numerical value with the restriction make the location of the player.
		transform.position = pos;
	}
	
	// Invoke when hit in a moment
	void OnTriggerEnter2D (Collider2D c)
	{
		// Acquire layer name
		string layerName = LayerMask.LayerToName(c.gameObject.layer);
		
		// If layer name is "Bullet (Enemy)", delete bullet
		if( layerName == "Bullet (Enemy)")
		{
			// Delete bullet
			Destroy(c.gameObject);
		}
		
		// If layer name is "Bullet (Enemy)" or "Enemy", explode Player
		if( layerName == "Bullet (Enemy)" || layerName == "Enemy")
		{
			// Explode
			spaceship.Explosion();
			
			// Delete Player
			Destroy (gameObject);
		}
	}
}
```



ゲームを再生してみてください。プレイヤーが画面外へ移動しなくなり、**OnTriggerExit2D**が呼ばれなくなります。  
Play the game. Player doesn't move to screen outside any more and doesn't invoke **OnTriggerExit2D**.  


###This way is detect Collision Detection between DestroyArea and Player.  


今回Transformの位置を直接変更する移動方法に変更しました。 
このことでDestroyAreaとPlayerの間では当たり判定は発生しなくなります。 
これはRigidbody2Dの物理挙動によって移動を行わなくなったためです。  
This time change way to move that Transform to change direct. 
So don't generate Collision Detection between DestroyArea and Player. 
A reason is that don't move by Rigitbody2D of physical behavior.  


9.2　Modify Spaceship.cs and Enemy.cs
--------------------------------------------------------


Player.csとEnemy.cs共通の処理を記述しているSpaceship.csにMoveメソッドがありますが、Player.csで使用しなくなったので修正を行います。  
It is Move method that describe common processing to Player.cs and Enemy.cs, modify because don't be used by Player.cs.   


Spaceship.cs

```cs
using UnityEngine;

[RequireComponent(typeof(Rigidbody2D))]
public class Spaceship : MonoBehaviour
{
    // Move speed
    public float speed;

    // Delay shoot bullet
    public float shotDelay;

    // Bullet Prefab
    public GameObject bullet;

    // Whether shoot or don't shoot
    public bool canShot;
    public bool canShot;

    // Explosion Prefab
    public GameObject explosion;

    // Make Explosion
    public void Explosion ()
    {
        Instantiate (explosion, transform.position, transform.rotation);
    }

    // Make Bullet
    public void Shot (Transform origin)
    {
        Instantiate (bullet, origin.position, origin.rotation);
    }
}
```





Enemy.cs

```cs
using UnityEngine;
using System.Collections;

public class Enemy : MonoBehaviour
{
	// Spaceship component
	Spaceship spaceship;
	
	IEnumerator Start ()
	{
		
		// Acquire spaceship component
		spaceship = GetComponent<Spaceship> ();
		
		// Enemy move to the minus direction of a Y axis of a local coordinate.
		Move (transform.up * -1);
		
		// If canShot is false, coroutine finish.
		if (spaceship.canShot == false) {
			yield break;
		}
		
		while (true) {
			
			// Acquire all child elements
			for (int i = 0; i < transform.childCount; i++) {
				
				Transform shotPosition = transform.GetChild (i);
				
				// Bullet shoot ShotPosition as a location and angle.
				spaceship.Shot (shotPosition);
			}
			
			// Wait for input shotDelay
			yield return new WaitForSeconds (spaceship.shotDelay);
		}
	}
	
	// Move Spaceship
	public void Move (Vector2 direction)
	{
		GetComponent<Rigidbody2D>().velocity = direction * spaceship.speed;
	}
	
	void OnTriggerEnter2D (Collider2D c)
	{
		// Acquire layer name
		string layerName = LayerMask.LayerToName (c.gameObject.layer);
		
		// When layer name isn't Bullet (Player), do nothing.
		if (layerName != "Bullet (Player)") return;
		
		// Delete Bullet
		Destroy(c.gameObject);
		
		// Explode
		spaceship.Explosion ();
		
		// Delete Enemy
		Destroy (gameObject);
	}
}
```


### If you are programmer, implement this.

Spaceship.csを抽象クラスとして扱うのが適切な方法かもしれません。 
ですが、プログラマー以外の混乱を避けるため今回のチュートリアルはその方法では実装しません。  
Spaceship.cs may deal with abstract class is the best way. 
But if you aren't programmer, you must be confusion. 
Because following way don't use in this tutorial.  


Spaceship.cs

```cs
using UnityEngine;

[RequireComponent(typeof(Rigidbody2D))]
public abstract class Spaceship : MonoBehaviour
{
    // Move speed
    public float speed;

    // Delay shoot Bullet
    public float shotDelay;

    // Bullet Prefab
    public GameObject bullet;

    // Whether shoot or don't shoot
    public bool canShot;

    // Explosion Prefab
    public GameObject explosion;

    // Make explosion
    public void Explosion ()
    {
        Instantiate (explosion, transform.position, transform.rotation);
    }

    // Make Bullet
    public void Shot (Transform origin)
    {
        Instantiate (bullet, origin.position, origin.rotation);
    }

    protected abstract void Move (Vector2 direction);
}
```





### Finish part09

This part is finished. If you get stuck, Download below project file and next part.  

[Download file that project file in this part](project/game_09_ShootingGame.zip)  