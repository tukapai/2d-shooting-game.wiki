前章ではプレイヤーが移動するところまで出来ました。 次はプレイヤーが自動で弾を連射するようにします。  
Last time, a player could move. Next, a player enable to shoot bullet continuous.  

### Parenting



![](images/game/03/solo.png)  
fig3.1:  

Unityでは、「親子関係」という言葉を使います。これはゲームオブジェクト同士の関係性を表しています。
普段、ゲームオブジェクトは図3.1のように縦に並びます。これは同じ位置にゲームオブジェクトが存在することになり、それぞれは独立しています。  
A word as "parenting" is relation between the GameObjects.
Usually GameObject line like figure 3.1. These GameObjects is independence.  


![](images/game/03/parent_child_relationship.png)  
fig3.2:  


図3.2はGameObject 1が親、GameObject 2が子として関係を持ちます。これは子であるGameObject 2が、親のGameObject 1の影響を受けることになります。例えば親が移動・回転を行えば子も同じように移動・回転を行います。  
**GameObject 1 is parent** and **GameObject 2 is child** in figure 3.2.
GameObject 2 which child is given influence from GameObject 1 which parent.
For example, when parent moves or turns, child moves or turns, too.  


3.1　Make Player bullet
----------------------------------------------------

プレイヤーの弾となるBullet_0スプライトをシーンビューへドラッグ＆ドロップします。  
`Bullet_0` sprite that player bullet Drag and Drop for Scene View.  


![](images/game/03/drag_player_bullet.png)  
fig3.3:  

Named **Bullet**.  


![](images/game/03/player_bullet_name.png)  
fig3.4:  


3.2　Move Bullet of Player
--------------------------------------------------
ゲームを再生したら勝手に上に飛んで行く弾を作成しましょう。  
Make bullet which when play game, fly to the screen upper part itself.  


![](images/game/03/player_bullet_move.png)  
3.5:  


### Make playerBullet to become parent

空のゲームオブジェクトを作成します。作成した空のゲームオブジェクトの名前をPlayerBulletとしてください。  
Make **empty GameObject**, named **PlayerBullet**.  


### Make empty GameObject

空のGameObjectはメニューの[Game Object] -> [Create Empty]から作成できます。
空のGameObjectはTransformコンポーネントのみがアタッチされている状態のことを指します。  
Empty GameObject can makes [Game Object] -> [Create Empty].
Empty GameObject means **attaching only Transform component**.  


![](images/game/03/create_empty.png)  
fig3.6:  

PlayerBulletに「Rigidbody2D」をアタッチし、Gravity Scaleを0にします。  
Attach "Rigidbody2D" on **PlayerBullet**, **Gravity Scale input 0**.  


![PlayerBulletゲームオブジェクトのインスペクター](images/game/03/rb2_gravity_zero.png)  
fig3.7: Inspector, GameObject of PlayerBullet  

Player Bulletの位置はプレイヤーの中心位置にしましょう。  
Position of PlayerBullet make center in player.  

>中心位置はPlayerとPlayerBulletを(0,0,0)の位置に移動することで調整しやすくなります。  
>In order to make it easy to adjust position of Player and PlayerBullet, Player and PlayerBullet position move (0, 0, 0).  


![](images/game/03/playerbullet_position.png)  
fig3.8:  

Bulletを複製します。ヒエラルキーウィンドウにあるBulletゲームオブジェクトの上で右クリックをして「Duplicate」を選択します。  
Duplicate Bullet. Right-click on GameObject of Bullet in Hierarchy window, click "Duplicate".  


![](images/game/03/bullet_duplicate.png)  

それぞれのBulletを以下のように配置します。
左のBullet: X -0.14 Y 0 Z 0 右のBullet: X 0.14 Y 0 Z 0
Each Bullet place as below.  
Left Bullet: **X -0.14 Y 0 Z 0**, Right Bullet: **X 0.14 Y 0 Z 0**.  


![](images/game/03/bullet_positions.png)  

そして２つのBulletをPlayerBulletの子要素となるようにドラッグ＆ドロップしましょう。  
And Drag and Drop 2 Bullet in order to make child of PlayerBullet.  


![](images/game/03/drag-bullets_1.png)  


![](images/game/03/drag-bullets_2.png)

最後に、PlayerBulletをPrefab化しましょう。
Finally, PlayerBullet preserve as Prefab file.


![Prefabsフォルダを作成してください](images/game/03/create_prefab.png)  
fig3.9: Make folder named Prefabs.  


### Move Bullet

次にBullet.csファイルをScriptsフォルダの中に作成します。
プレイヤーの移動と同じようにrigidbody2D.velocityを使って弾を移動させます。
今回は速度ベクトルは1度のみ変更すれば良いのでStartメソッド内で速度ベクトルの代入を行いましょう。  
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


Bullet.csをPlayerBulletにアタッチします。Bulletではないので注意してください。  
**PlayerBullet** attach to Bullet.cs. Don't **Bullet**.  


![](images/game/03/bullet_attach.png)  
fig3.10:  


この段階でゲームを再生してみましょう。 再生と同時に弾が上に飛んでいきましたか？  
As a test play the game. 
Flying to the screen upper part itself at the same time?  


![](images/game/03/bullet_play.png)  
fig3.11:  

PlayerBulletのPrefabの更新を行いましょう。Applyを必ず押してください。  
Push **Apply**. Update Prefab of PlayerBullet.  


![](images/game/03/prefab_apply.png)  
fig3.12:  



3.3  Shoot bullet from player
------------------------------------------------------

作成したPlayerBulletのPrefabを使ってスクリプト側からゲームオブジェクトを作成し、弾を発射します。
その前に、シーン上にあるPlayerBulletを削除しましょう。
ヒエラルキーウィンドウにあるPlayerBulletゲームオブジェクトの上で右クリックをして「Delete」を選択します。  
Using Prefab is made **PlayerBullet**, GameObject is made from the script side and shoot bullet. 
Before that time, delete **PlayerBullet** of the Scene. 
Hierarchy window, right-click on GameObject of PlayerBullet and select Delete.  


![](images/game/03/playerbullet_delete.png)  
fig3.13:  

Startメソッドをコルーチンとして呼び出し、0.05秒ごとに弾を撃つようにしてみましょう。
Start method call as **coroutine**, bullet shoot per o.o5 second.


### **Coroutine**

時間のかかる処理や、何かを待機するような処理をUpdateメソッド内で行うと、その処理が終わるまでゲームの進行がストップしてしまいます。 
このような処理は数秒待機したり、特定の処理が終わるまで待機することが可能なコルーチンを利用します。 
詳しくはドキュメントのCoroutinesを御覧ください。  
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


public GameObject bullet;というようにpublicで変数を宣言すると、インスペクター上にゲームオブジェクトを格納するための場所が表示されます。  
ここにPlayerBulletのPrefabを格納しましょう。  
A variable is declared as stated `public GameObject bullet;`, shown storing GameObject in Inspector. 
Store **PlayerBullet** Prefab this place.  


![](images/game/03/drag_prefab.png)  
fig3.14:  

さて、ゲームを再生してみましょう。弾が発射されていますか？  
As a test, play the game. bullet is launched?  


![](images/game/03/end.png)  
fig3.15:  



3.4　Sequence rendering of Sprite
----------------------------------------------

弾が発射されるようになりましたが、ここで気になる点があります。弾がプレイヤーの上に表示されてしまっています。これでは発射口からたまが出ていることにならず違和感を覚えます。
A bullet to be launched, but there is a feeling strange part. A bullet is above player. At this rate, a bullet doesn't seem to shot from the firing ports.




![弾がプレイヤーの上に表示されている状態](images/game/03/bad_layer_order.png)  
fig3.16: A bullet is above player.





![弾がプレイヤーの下に表示されている状態](images/game/03/good_layer_order.png)  
fig3.17: A bullet is under player.





### **Sorting Layer**

スプライトの描画順を変更するには**Sorting Layer**を使用します。
`Edit -> Project Settings -> Tags and Layers`を選択してください。
When change sequence of rendering, use **Sorting Layer**.
`Edit -> Project Settings -> Tags and Layers`


![](images/game/03/tags_and_layers.png)  


「**+**」ボタンを押してレイヤーを追加します。レイヤー名が**Bullet**と**Player**の2つを作成します。 
**必ず順序は上からDefault、Bullet、Playerにしてください。この順序が描画順になります。**  
Push **"+"** button and add layer. Make 2 Layer, named **Bullet** and **Player**. 
**Layer order of Default, Bullet and Player. This order is rendering sequence.  


![](images/game/03/add_sorting_layer.png)  


次に、先ほど追加したSorting Layerを適用します。 
PlayerBulletブレハブの中のBulletを2つ選択し、インスペクターにあるSorting LayerをDefaultからBulletへ変更します。
Added Sorting Layer just now is applied.
Select 2 Bullet in Prefabs of PlayerBullet, Sorting Layer change Default to Bullet in Inspector.  


![](images/game/03/set_sorting_layers_1.png)  


Playerゲームオブジェクトを選択し、インスペクターにあるSorting
LayerをDefaultからPlayerへ変更します。
Select GameObject of Player, Sorting Layer change Default to Player in Inspector.


![](images/game/03/set_sorting_layers_2.png)  


ゲームを再生してみましょう。弾がプレイヤーの下に描画されるようになったはずです。
最後に、PlayerのPrefabを更新しましょう。
As a test play the game. A bullet is under player.
Finally, push **Apply**. Update Player Prefab.

### Finish part 01


This part is finished. If you get stuck, Download below project file and next part.

[Download file that project file in this part](project/game_03_ShootingGame.zip)