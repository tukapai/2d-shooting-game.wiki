
Next lesson is create enemy character!

Create enemy is a similar model “Player”.



4.1　Reused script
------------------------------------------------

??//The script which I implemented by a foregoing chapter has some usable parts in the enemies.
Therefore I take out a common part, and let's look as component ** according to **.



// 1.前章までに実装したスクリプトには敵でも使用できる部分がいくつかあります。
そこで共通部分を取り出し、**別のコンポーネント**としてみましょう。

### Create Spaceship.cs

Create **Spaceship.cs** in Scripts directory 
**Spaceship.cs** is written common part Player and Enemy.


Spaceship.cs

```cs
using UnityEngine;

// must have Rigidbody2D component 
[RequireComponent(typeof(Rigidbody2D))]
public class Spaceship : MonoBehaviour
{
	// move speed
	public float speed;
	
	// shot delay
	public float shotDelay;
	
	// bullet Prefab
	public GameObject bullet;
	
	
	// create bullet
	public void Shot (Transform origin)
	{
		Instantiate (bullet, origin.position, origin.rotation);
	}
	
	// move player
	public void Move (Vector2 direction)
	{
		GetComponent<Rigidbody2D>().velocity = direction * speed;
	}
}
```





### RequireComponent


??You can appoint "a component required by all means". I can never delete the component which was appointed if essential unless a component gaining the RequireComponent attribute is deleted.??


2. 「必ず必須なコンポーネント」を指定することが出来ます。必須と指定されたコンポーネントはRequireComponent属性の付いているコンポーネントが削除されない限り、決して削除することが出来ません。
earn more[RequireComponent](http://docs.unity3d.com/ja/current/ScriptReference/RequireComponent.html)



Next fix **Player.cs** about common section.
In Start Method, get Spaceship component use `GetComponent`.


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
        // Get Spaceship component
        spaceship = GetComponent<Spaceship> ();

        while (true) {

            // Create bullet same player’s position and direction
            spaceship.Shot (transform);

            // Wait shot delay/sec
            yield return new WaitForSeconds (spaceship.shotDelay);
        }
    }

    void Update ()
    {
        // Right, left
        float x = Input.GetAxisRaw ("Horizontal");

        // Up, down
        float y = Input.GetAxisRaw ("Vertical");

        // Request move direction 
        Vector2 direction = new Vector2 (x, y).normalized;

        //  Move
        spaceship.Move (direction);
    }
}
```

Attach Spaceship.cs to GameObject Player, set up inspector **Speed 5**、**Shot
Delay 0.05**、**Bullet = PlayerBullet**



![](images/game/04/player_inspector.png)
<br/>fig 4.1:


Click play button and check same moving or not.

4.2　 Show enemy
----------------------------------------

Drag and Drop “Enemy” Prefab to scene view 


![](images/game/04/drag_enemy_prefab.png)
<br/>fig 4.2:



4.3　Write Enemy’s script
----------------------------------------------------

First, attach “Spaceship.cs” to GameObject”Enemy”


![](images/game/04/attach_spaceship_script.png)
<br/>fig 4.3:



### Enemy move

Create **Enemy.cs** in Script directory and write Enemy move screen down



Enemy.cs

```cs
using UnityEngine;
using System.Collections;

public class Enemy : MonoBehaviour
{
    // Spaceship component
    Spaceship spaceship;

    void Start ()
    {

        // Get Spaceship component
        spaceship = GetComponent<Spaceship> ();

        // Moving in the negative direction of Y -axis of the local coordinates
        spaceship.Move (transform.up * -1);
    }
}
```





### transform.up

This lesson Enemy move direction use local position.
Usually, local position calculate world position, but we can use **transform.up** that access local position easier than one.




![](images/game/04/vector3.png)





![](images/game/04/transform.png)





learn more[Transform](http://docs.unity3d.com/ja/current/ScriptReference/Transform.html)


Click add Componet and add Enemy script.

Script Spaceship change **speed 0.5**  



![](images/game/04/enemy_spacehip_spped.png)
<br/>fig 4.4:

Play game scene, Enemy move down?

### Create bullet


Drag and Drop `Bullet_1` sprite to scene view.


![](images/game/04/drag_enemy_bullet.png)
<br/>fig 4.5:



Name **EnemyBullet**, and attach**Bullet.cs**, **Rigidbody2D**
Bullet **Speed = 2**, Rigidbody2D **Gravity Scale = 0**



![](images/game/04/enemy_bulet_param.png)
<br/>fig 4.6:



Save as Prefab and change Spaceship component “Bullet = EnemyBullet”
in Spaceship component **Bullet** change **Enemy Bullet**


![](images/game/04/enemy_bullet_prefab.png)
<br/>fig 4.7:



### bullet fire

The discharge of the bullet performs the implementation that is slightly different from Player.


弾の発射はプレイヤーとは少し異なる実装を行います。
敵は**「複数の異なる位置や角度で弾を撃つことが出来る」**ようにします。

#### Create ShotPosition

As enemy children, create three empty GameObject and name **ShotPosition**



![3つのShotPositionゲームオブジェクトは同じ位置](images/game/04/shotpositions.png)
<br/>fig 4.8: Three GameObject **ShotPosition** is same position.


3.それぞれの角度を20度ずつ傾けますが、**ここで進行方向を考慮しましょう。何もしなければ今回の進行方向は上側になります。**
敵の弾は下方向に進まなければいけないので**Z軸を180度**にして進行方向を下側にした上で20度ずつ傾けるようにします。



表4.1: Change Transform Rotation

GameObject name |X|Y|Z
:---|:---|:---|:---
ShotPosition（vol1）|0|0|160
ShotPosition（vol2）|0|0|180
ShotPosition（vol3）|0|0|200



![各ShotPositionを傾けた場合に弾が進む方向](images/game/04/shot_positions.png)
<br/>fig 4.9: Direction in which the bullet goes in the case of tilting each ShotPosition.



#### Shot bullet from ShotPosition

Try to get the ShotPosition that you just created in the script side . Change the Start method to coroutines , shoot a bullet in the while statement, as a player .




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
        // Get Spaceship component
        spaceship = GetComponent<Spaceship> ();

        // Moving in the negative direction of the Y -axis of the local coordinates
        spaceship.Move (transform.up * -1);

        while (true) {

            // Get all children
            for (int i = 0; i < transform.childCount; i++) {

                Transform shotPosition = transform.GetChild(i);

                // Shot bullet same position and direction ShotPosition
                spaceship.Shot (shotPosition);
            }

            //  Wait shotDelay/sec
            yield return new WaitForSeconds (spaceship.shotDelay);
        }
    }
}
```



Change GameObject Enemy to **Shot Delay = 0.3**
さてここでゲームを再生してみましょう。



![](images/game/04/shoot_enemy.png)
<br/>fig 4.10:



###  Create Enemy(can’t shot)

すべての敵が弾を撃っても良いのですが、今回は弾を撃たない敵も作成します。

#### add var Spaceship.csに変数

弾を撃つか撃たないかの状態を`canShot`というbool型の変数で保持するようにします。



```cs
using UnityEngine;

[RequireComponent(typeof(Rigidbody2D))]
public class Spaceship : MonoBehaviour
{
	// Move speed
	public float speed;
	
	// Shot interval
	public float shotDelay;
	
	// Bullet Prefab
	public GameObject bullet;
	
	// Can shot or not
	public bool canShot;
	
	// Create bullet
	public void Shot (Transform origin)
	{
		Instantiate (bullet, origin.position, origin.rotation);
	}
	
	// Move player
	public void Move (Vector2 direction)
	{
		GetComponent<Rigidbody2D>().velocity = direction * speed;
	}
}
```



#### Fix Enemy.cs

弾を撃つ処理としてStartメソッドをコルーチンとして実行していますが弾を撃つ必要がない時は`yield break;`を使用してコルーチンを終了させます。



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
        // Get Spaceship component
        spaceship = GetComponent<Spaceship> ();

        // Moving in the negative direction of Y -axis of the local coordinates
        spaceship.Move (transform.up * -1);

        // If canShot false, end co-routine
        if (spaceship.canShot == false) {
            yield break;
        }

        while (true) {

            // Get all children
            for (int i = 0; i < transform.childCount; i++) {

                Transform shotPosition = transform.GetChild(i);

                // Shot bullet same position and direction ShotPosition
                spaceship.Shot (shotPosition);
            }

            // Wait shotDelay/sec
            yield return new WaitForSeconds (spaceship.shotDelay);
        }
    }
}
```


When true in script or check in inspector Enemy can shot bullet.



![](images/game/04/can_shot_inspector.png)
<br/>fig 4.11:

If you done it, you can create Enemy can’t shot!



![](images/game/04/cant_shot.png)
<br/>fig 4.12:


finally, save scene and prefab!

### Finish part 4 

This part is finished. If you get stuck, Download below project file and  go next part.

[Download project file](project/game_04_ShootingGame.zip)

https://trello.com/calendar/56330f6cf863080352c63546/5719e2a5dc43f1780927c3c2/713e86844e2c230080c282d3d91496f6.ics