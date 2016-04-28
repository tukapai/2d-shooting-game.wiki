シューティングでは**「弾に当たったらアウト」**というように、当たり判定が存在します。 
Unityでは当たり判定にCollider（コライダー）という判定機能を持つコンポーネントを使用します。  
Shooting game judge hitting, **"If hit a bullet, player is put out."** 
Component of judging function named Collider use in Unity.  

### Collider

Collider（コライダー）はRigidbodyの物理挙動と強く関係しています。 
Rigidbodyは**物理法則に従って動かす**ものですがColliderは**衝突（当たり）判定**を可能にするものになります。 
詳しくは、[Physics Components](http://docs.unity3d.com/ja/current/Components/comp-DynamicsGroup.html)を御覧ください。  
Collider is relate with physical behavior of Rigidbody. 
Rigidbody move **Collision Detection**, Collider is enable to judge hitting. 
Please refer document [Physics Components](http://docs.unity3d.com/Manual/UsingComponents.html) for more information.  


5.1　Give Collision Detection in Player
----------------------------------------------------------

Playerに**Box Collider 2D**をアタッチします。 
**Size**は**X 0.06 Y 0.06**で、（おおよそ）4ドットの大きさの当たり判定にします。  
Attach Player to **Box Collider 2D**. 
**Size** input **X 0.06 Y0.06**, it's correspond with 4 Dots.  


![](images/game/05/attached_box_collider2d.png)  
fig5.1:  

### Put into a Trigger

Playerをトリガーにします。**Box Collider 2D**の**Is Trigger**にチェックを付けてください。  
Put into a Trigger. Check the box **Is Trigger** in **Box Collider 2D**.  


![](images/game/05/is_trigger_player.png)  
fig5.2:  


### **Trigger**

通常、コライダー同士はぶつかり反発します。 
ですが反発の必要としないものに関してはトリガーにします。 
トリガーにするにはコライダーの**Is Trigger**にチェックを入れるだけです。 
そうするとコライダー同士はすり抜けます。 
トリガーは名前の通り何らかの別のイベントを起こすトリガーのために使用してください。 
Usually, Collider repel each other. 
But put into a Trigger that no need to repel. 
In order to put into a Trigger, check the box **Is Trigger** in Collider. 
If so Collider is to slip through each other. 
Trigger is caused some kind of event.


5.2　Give Collision Detection on Enemy
--------------------------------------------------------

Enemyに**Polygon Collider 2D**をアタッチします。 
ですが、コライダーの大きさがエネミーの大きさに会わず不自然なものとなってしまいます。  
Attach **Polygon Collider 2D** on Enemy.  But Collider size is mismatch.   


![](images/game/05/default_polygon_collider2D.png)  
fig5.3:  

### Polygon Collider 2D generates the shape of the collider based on mesh.
Polygon Collider 2Dはメッシュを基準としてコライダーの形状を生成する  

デフォルトではメッシュを基準としてコライダーが生成されます。メッシュの形状はTexture Import Settingsである程度編集可能です。  
In default, Collider generates based on mesh. 
The shape of the mesh is able to edit to some extent by Texture Import Settings.  


![Texture TypeをAdvancedにしてMeshTypeやExtrude Edgesを編集する](images/game/05/sprite_mesh.png)  
fig5.4: Texture Type change Advanced and edit MeshType, Extrude Edges.  


そこでコライダーの形状を編集してみましょう。編集はshiftを押しながら編集することが可能です。  
Edit the shape of the Collider. Collider is able to edit by pushing shift key.   


### Edit Polygon Collider 2D

コライダーの編集はPolygon Collider 2Dコンポーネントの「Edit Collider」ボタンを押すことで有効になります。  
Collider is able to edit in component Polygon Collider 2D by pushing "Edit Collider" button.  

![Polygon Collider 2Dコンポーネントの「Edit Collider」ボタン](images/game/05/edit_collider_button.png)  
fig5.5: "Edit Collider" button in component Polygon Collider 2D  



#### How to edit

マウスをコライダーの緑色の線に近づけると緑色の■が表示されるので、これをクリックするとその部分を頂点として動かすことが可能です。 
新しい頂点を作りたい場合は、ハイライトされている緑の辺にカーソルを近づけると新しい■が表示されるので、これをドラッグすればOKです。 
■を削除したい場合は、Ctrl(Cmd)を押しながらカーソルを■に近づけると赤く表示されるので、その状態でクリックすれば削除出来ます。  
When a mouse pointer is brought close to a green line of a collider, green ■ appear. 
By clicking green ■, ■ is able to move the peak in the part. 
When new peak make on green line, cursor is brought close to a green line and appear ■, so drug ■. 
If delete ■, clicked while pressing a command key.  

![](images/game/05/edit_polygon_colider2D.png)  
fig5.6:  


![](images/game/05/custom_polygon_collider2D_1.png)  
fig5.7:  


### Change Trigger

Enemyをトリガーにします。**Polygon Collider 2D**の**Is Trigger**にチェックを付けてください。  
Make Enemy to Trigger. Check **Is Trigger** in **Polygon Collider 2D**.  


![](images/game/05/enemy_is_trigger.png)  
fig5.8:  


5.3　Give Collider Detection the Bullet
--------------------------------------------------

### Attach Collider

PlayerBulletの2つのBulletには**Polygon Collider 2D**を、EnemyBulletには**Circle Collider 2D**をアタッチします。 
Circle Collider 2Dの**Radiusを0.14**にしてスプライトと同じ大きさにしましょう。  
Attach **Polygon Collider 2D** in Bullet each other in PlayerBullet and **Circle Collider 2D** in EnemyBullet.
Make **Radius input 0.14** and make it the same size as Circle Collider 2D.


![](images/game/05/collider-bullets.png)  
\fig5.9:  



同じ形状のコライダーを作成するのは手間がかかるので片方ができたら**Copy Component**でコピーして**Paste Component Values**を使うようにしましょう。  
Take time and effort to make Collider with the same shape. 
`Copy Component -> Paste Component Values`.  

### Copy Component

fig5.11のようにコンポーネントの文字上で右クリック、または歯車をクリックするとメニューが表示されます。 
このメニューはコンポーネントを操作するためのものです。  
When click on component character or click gear icon, appear menu like fig5.11. 
This menu is in order to control Component.  


![](images/game/05/copy_component.png)  
fig5.10:  


![同じ内容のコンポーネントを追加する](images/game/05/paste_component_as_new.png)  
fig5.11: Add the same contents Component  


![コンポーネントの値を同じにする](images/game/05/paste_component_values.png)  
fig5.12: Make the same numerical value  


### Make Trigger

コライダーをトリガーにします。PlayerBulletの2つのBulletとEnemyBulletのコライダーの**Is Trigger**にチェックを入れてください。
Collider makes Trigger. Collider that Bullet each other in PlayerBullet and EnemyBullet is checked **Is Trigger**.


![](images/game/05/is_trigger_polygon.png)  
fig5.13:  


![](images/game/05/is_trigger_circle.png)  
fig5.14:  


ここまで出来たらPrefabを更新してそれぞれの弾をシーン上から削除しましょう。  
When setting is done, **Apply** prefab and delete bullet on Scene each other.  

5.4　Detect Collision Detection in script
スクリプトから当たり判定を検出する
--------------------------------------------------------------

スクリプトからトリガーの当たり判定を取得するには**「OnTriggerEnter2D」「OnTriggerStay2D」「OnTriggerExit2D」**の3つを使用します。  
For acquire Collision Detection trigger in script, need to use **"OnTriggerEnter2D" "OnTriggerStay2D" "OnTriggerExit2D"**.  


### "OnTriggerEnter2D""OnTriggerStay2D""OnTriggerExit2D」"

トリガーの当たり判定を取得するメソッドは「OnTriggerEnter2D」「OnTriggerStay2D」「OnTriggerExit2D」の３種類あります。 
これらは条件に合わせて使い分けるようにしてください。 
詳しくは[MonoBehaviour](http://docs.unity3d.com/ja/current/ScriptReference/MonoBehaviour.html)を御覧ください。  
Method of acquire Collision Detection trigger is 3 kinds. 
Use these appropriately according to the condition. 
Please refer document [MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html) for more information.  


今回は「プレイヤーは何かに当たったら爆発する」という仕様のもと実装していきます。 
まず、**Spaceship.cs**にExplosionゲームオブジェクトを作成するためのコードを記述します。  
This time, Player is implemented by the specification as "hit something and explode".  


Spaceship.cs

```cs
using UnityEngine;

[RequireComponent(typeof(Rigidbody2D))]
public class Spaceship : MonoBehaviour
{
	// move speed
	public float speed;
	
	// shoot delay
	public float shotDelay;
	
	// Prefab of bullet
	public GameObject bullet;
	
	// whether shoot or on't shoot
	public bool canShot;
	
	// Prefab of explosion
	public GameObject explosion;
	
	// Make explosion
	public void Explosion ()
	{
		Instantiate (explosion, transform.position, transform.rotation);
	}
	
	// Make bullet
	public void Shot (Transform origin)
	{
		Instantiate (bullet, origin.position, origin.rotation);
	}
	
	// Move spaceship
	public void Move (Vector2 direction)
	{
		GetComponent<Rigidbody2D>().velocity = direction * speed;
	}
}
```



PlayerとEnemyのそれぞれ、インスペクター上でSpaceshipにExplosionのPrefabを格納してください。  
In inspector, Explosion store Prefab of Spaceship each of Player and Enemy.  


![](images/game/05/spaceship_explosion.png)  
fig5.15:  


Playerの当たり判定を検出するために、コードを追加します。  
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
        // Get Spaceship component
        spaceship = GetComponent<Spaceship> ();

        while (true) {

            // Bullet made at the same player as a location and angle.
            spaceship.Shot (transform);

            // Wait for input shotDelay
            yield return new WaitForSeconds (spaceship.shotDelay);
        }
    }

    void Update ()
    {
        // Move right and left
        float x = Input.GetAxisRaw ("Horizontal");

        // Move up to down
        float y = Input.GetAxisRaw ("Vertical");

        //Seek direction moving
        Vector2 direction = new Vector2 (x, y).normalized;

        // Move
        spaceship.Move (direction);
    }

    // ぶつかった瞬間に呼び出される invoke when hit in a moment
    void OnTriggerEnter2D (Collider2D c)
    {
        // Delete bullet
        Destroy(c.gameObject);

        // Explode
        spaceship.Explosion();

        // Delete Player
        Destroy (gameObject);
    }
}
```


この状態でゲームを再生してみましょう。 
エネミーの弾に当たると爆発はしますが爆発が延々と続くはずです。  
Play the game in this condition.  


![](images/game/05/explode_forever.png)  


5.5　Control of explosion  
--------------------------------------

### setting loop of animation

**Explode**のアニメーションファイルを選択し、インスペクター上に表示される**「Loop Time」**のチェックを外してください。 
こうすることで爆発のアニメーションは1回のみ再生されます。  
Select Animation file of **Explode**, remove check of **"Loop Time"** in Inspector. 
By doing this, explosion animation play only once.  


![](images/game/05/loop_time.png)  


5.6　After ExplodeDelete GameObject
--------------------------------------------------------------

爆発のアニメーションがループしなくなったとしても、爆発のゲームオブジェクトは残り続けます。 
そこでアニメーションが終わった後、スクリプトの`Destroy`関数を使用してゲームオブジェクトを削除します。 
**Explosion.cs**ファイルを作成し、ExplosionのPrefabにアタッチしてください。  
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

アニメーションが終わった後、**Explosion.cs**の**OnAnimationFinishメソッド**を呼び出すようにします。 
`Window -> Animation`を選択して、Animationビューを表示させます。  
After animation is ended, invoke **OnAnimationFinish method** in **Explosion.cs**. 
Select `Window -> Animation` and display Animation view.  


![](images/game/05/menu_animation.png)  


表示されたAnimationビューのタブ部分をドラッグすると他のタブ部分へ移動することが出来ます。  
When Animation view tag drag, enable to move to another tab.  


![](images/game/05/drag_animation_tab.png)  


次に、Explosionプレハブをシーンへドラッグして、ゲームオブジェクトを作成します。  
So Explosion Prefab drag to Scene, make GameObject.  


![](images/game/05/drag_explosion_prefab.png)  


**Explosionのゲームオブジェクトを選択したままで**AnimationビューにExplodeの情報が表示されていることを確認して下さい。  
Confirm information on Explode is displayed to Animation view **while selecting Explosion GameObject**.  


![](images/game/05/select_explosion_gameobject.png)  


AnimationEventを追加します。図5.17を見ながらイベントの追加を行ってください。  
Add AnimationEvent while referring fig 5.17.  


![](images/game/05/add_animation_event.png)  
fig5.16:  


イベントの追加が終わったら**Explosionのゲームオブジェクト**を削除します。 
ゲームを再生して、爆発後、Explosionが削除されていることを確認して下さい。  
After Event add, delete **Explosion GameObject**. 
Play the game and confirm **Explosion GameObject** delete after explosion.  


5.7　The area where a bullet and an enemy are deleted is made.
----------------------------------------------------------------

今のままだと発射した弾やエネミーは延々と画面の外へ移動してしまいます。 
そこで、弾やエネミーが削除される範囲を作成しましょう。 
**空のGameObject**を作成し、名前を**DestroyArea**としました。さらに**Box Collider 2D**をアタッチします。 
**Is Trigger**にチェックを入れ、**Sizeは X 9 Y 7** とします。  
If it's the condition now, launched bullet and enemy move to outside of a screen endlessly. 
So make the area where a bullet and an enemy are deleted. 
Make **Empty GameObject** and named **DestroyArea**.  
Attach **Box Collider 2D** and Check **Is Trigger**. 
**Size input X 9 Y 7**.

![](images/game/05/create_destroyarea.png)  
fig5.17:  


このDestroyAreaに弾が当たり、**DestroyArea外に出てしまったら**削除されるようにします。 
**DestroyArea.cs**を作成し、DestroyAreaにアタッチします。  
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


再生して確認してみましょう。  
Play and confirm.  


![](images/game/05/bad_play_destroyarea.png)  
fig5.18:  


再生と同時にプレイヤーが爆発しているはずです。それと同時にDestroyAreaが削除されています。  
At the same time play, Player is exploded and DestroyArea is deleted.  


### Why Player is exploded?


原因は単純で、**Player.cs**に記述している**OnTriggerEnter2D**メソッドが呼ばれてしまっているためです。 
このためDestroyAreaも削除されてしまっています。 
少し難しい話になりますが、最初からゲームオブジェクトがコライダー内にあるとしても**OnTriggerEnter2D**は必ず呼ばれます。  
Cause is simply. **OnTriggerEnter2D** method is described **Player.cs** is invoked. 
Therefore DestroyArea is deleted. 
If GameObject is in Collider, **OnTriggerEnter2D** must be invoked.  

この問題を解決する方法の１つとして、**レイヤー**を使います。 
**Layer** is used as one of the ways to solve this problem.  

### レイヤーで当たり判定の制御Control Collision Detection in Layer

当たり判定を行うためにコライダーをゲームオブジェクトにアタッチしますが、必ずしも全てのコライダー同士で当たり判定が発生するとは限りません。少なくとも今回のシューティングゲームでは以下のように当たり判定に制限を設けなければいけません。
Attach Collider in GameObject in order to detect Collision Detection, but Collision Detection may not always generate any each Colliders. I have to hold restriction for Collision Detection as follows in this shooting game at least.


``` {.emlist}
 1: Don't hit PlayerBullet and Player       プレイヤーの弾とプレイヤーは当たらない
 2: Don't hit EnemyBullet and Enemy         エネミーの弾とエネミーは当たらない
 3: Don't hit PlayerBullet and EnemyBullet  プレイヤーの弾とエネミーの弾は当たらない
 4: Don't hit PlayerBullets                 プレイヤーの弾同士は当たらない
 5: Don't hit EnemyBullets                  エネミーの弾同士は当たらない
 6: Don't hit Enemys each other             エネミー同士は当たらない
 7: Don't hit Players each other            プレイヤー同士は当たらない
```


これらの制限を行う上で最も簡単なのが**レイヤーで当たり判定を制御することです。**  
When doing the restriction above‐mentioned, the easiest way is **to control Collision Detection by a layer**.  

#### レイヤーの設定Setting Layer

レイヤーを使うために、レイヤーの登録を行います。 
`Edit → Project Settings → Tags and Layers`を選択してください。  
In order to use Layer, register Layer. 
`Edit → Project Settings → Tags and Layers`  


![](images/game/05/tag_and_layers.png)  
fig5.19:  


### Layer

レイヤーは一部の制限を設けるために使用することが多い機能です。 
今回のような当たり判定やカメラの描画、ライトの光など様々な用途があります。 
詳しくは[Layers](http://docs.unity3d.com/ja/current/Components/Layers.html)を御覧ください。  
Layer is the often used function to set up some restriction. 
There are various uses in Collision Detection and rendering of camera and light of camera. 
Please refer document [Layers](http://docs.unity3d.com/Manual/Layers.html) for more information.  

今回はレイヤーを6つ用意します。  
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
レイヤーで当たり判定の制御


先程登録したレイヤーで当たり判定の制御を行います。
**Edit -> Project Settings -> Physics 2D**を選択してください。  
Control Collision Detection by the Layer registered a short while ago.
**Edit -> Project Settings -> Physics 2D**.


![](images/game/05/physics2D.png)  
fig5.21:  


**Layer Collision Matrix**を使い、レイヤー同士の当たり判定を行うかどうかの設定をします。 
デフォルトでは全てにチェックが付いています。 
これを図5.23のようにチェックを外してください。  
**Layer Collision Matrix** is used in order to whether detect Collision Detection or not detect. 
All check default. 
Check remove like fig5.23.  


![チェクを外すとそのレイヤー同士は当たり判定がなくなる](images/game/05/layer_collision_matrix.png)  
fig5.22: Remove heck, Collision Detection between the layer is invalid.  
チェクを外すとそのレイヤー同士は当たり判定がなくなる  


以下の画像のようにそれぞれのGameObject、Prefabにレイヤーを設定しましょう。  
Set a layer as each of GameObject and Prefab like the following figure.  


![](images/game/05/layer_destroyarea.png)  


### Child also apply it together. 

親の設定を変更した時、子要素もまとめて適用できることがあります。 
その時は図5.24のようなダイアログが表示されます。  
When change the setting of parent element, Child element can also apply it together. 
Display dialog like fig5.24.  


![子要素のレイヤーをまとめて変更するかのダイアログ](images/game/05/apply_all.png)  
fig5.23: The dialogue of whether the layer of a child element is changed together  
子要素のレイヤーをまとめて変更するかのダイアログ  


![](images/game/05/layer_enemy.png)


![](images/game/05/layer_enemy_bullet.png)


![](images/game/05/layer_player.png)


![](images/game/05/layer_player_bullet.png)


### Control layer by script
スクリプトでレイヤー制御


**Layer Collision Matrix**によって、ある程度の当たり判定の制御は行うことが可能になりました。 
ですが今回は、**特定の場合だけ当たり判定を無視したい**という状況が発生します。 
`プレイヤーが爆発してしまっている理由`で話したような時です。  
Control of some degree **Layer Collision Matrix** became possible by Collision Detection.
But **Collision Detection ignore only specific case** occur this time.
I explain in `Why Player is exploded?`.

#### DestroyAreaに当たった時、OnTriggerExit2Dは呼び出したいけどOnTriggerEnter2Dは呼び出したくない！
When Player hit DestroyArea, want to invoke OnTriggerExit2D, and not OnTriggerEnter2D.  

今回はその方法の１つとして、スクリプトで対処する方法をご紹介します。 
レイヤー情報を**gameObject**から取得することが可能です。 
取得できるのは数値なので、数値からProjectSettingsの**Tags and Layers**で設定したレイヤー名を取得します。 
ここで気をつけて欲しいのはプレイヤーはエネミーとエネミーの弾２つに当たり判定があるということです。  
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
        // Get Spaceship component
        spaceship = GetComponent<Spaceship> ();

        while (true) {

            // Bullet make at the same location and angle as a player
            spaceship.Shot (transform);

            // Wait for input shotDelay
            yield return new WaitForSeconds (spaceship.shotDelay);
        }
    }

    void Update ()
    {
        // Move right and left
        float x = Input.GetAxisRaw ("Horizontal");

        // Move up to down
        float y = Input.GetAxisRaw ("Vertical");

        // Seek direction moving
        Vector2 direction = new Vector2 (x, y).normalized;

        // Move
        spaceship.Move (direction);
    }

    // Invoke when hit in a moment
    void OnTriggerEnter2D (Collider2D c)
    {
        // Get Layer name
        string layerName = LayerMask.LayerToName(c.gameObject.layer);

        // If layer name is Bullet (Enemy), delete bullet
        if( layerName == "Bullet (Enemy)")
        {
            // Delete bullet
            Destroy(c.gameObject);
        }

        // If layer name is Bullet (Enemy) or Enemy, explode Player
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



設定を終えたらゲームを再生します。プレイヤーが削除されなくなりました。  
Setting finish, play the game. Player isn't deleted.  


![](images/game/05/good_play_destroyarea.png)  
fig5.24:  


### Enemy Collision Detection

エネミーを**プレイヤーの弾に当たったら爆発**させ、同時にエネミーを削除します。 
コードの追加はプレイヤーと同じくDestroyAreaを考慮し、`spaceship.Explosion()`を呼び出してExplosionのプレハブから爆発アニメーションを作成します。
そして最後にDestroyでエネミーを削除します。  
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
    // Spaceship component
    Spaceship spaceship;

    IEnumerator Start ()
    {

        // Get Spaceship component
        spaceship = GetComponent<Spaceship> ();

        // Enemy move to the minus direction of a Y axis of a local coordinate.
        spaceship.Move (transform.up * -1);

        // If canShot is false, coroutine finish.
        if (spaceship.canShot == false) {
            yield break;
        }

        while (true) {

            // Get all child elements
            for (int i = 0; i < transform.childCount; i++) {

                Transform shotPosition = transform.GetChild(i);

                // Bullet shoot ShotPosition as a location and angle.
                spaceship.Shot (shotPosition);
            }

            // Wait for input shotDelay
            yield return new WaitForSeconds (spaceship.shotDelay);
        }
    }

    void OnTriggerEnter2D (Collider2D c)
    {
        // Get layer name
        string layerName = LayerMask.LayerToName(c.gameObject.layer);

        // When layer name isn't Bullet (Player), do nothing.
        if( layerName != "Bullet (Player)") return;

        // Delete bullet
        Destroy(c.gameObject);

        // Explosion
        spaceship.Explosion();

        // Delete enemy
        Destroy(gameObject);
    }
}
```


ゲームを再生して確認してみましょう。 うまくいきましたか？
Play the game. Is it go well?


![プレイヤーがエネミーの弾に当たった状態](images/game/05/end_1.png)    
fig5.25: It's condition that EnemyBullet hit Player.  
プレイヤーがエネミーの弾に当たった状態  


![エネミーがプレイヤーの弾に当たった状態](images/game/05/end_2.png)  
fig5.26: It's condition that Player hit EnemyBullet.  
エネミーがプレイヤーの弾に当たった状態  


5.8　Eliminate PlayerBullet GameObject
----------------------------------------------------------------

Bulletゲームオブジェクトの削除が行われますが親となるPlayerBulletが削除されていません。 
このまま弾を撃ち続けるとPlayerBulletがゴミとして残り続けてしまうため削除しなければいけません。 
PlayerBulletの削除する方法はいくつか考えられますが、PlayerBulletは特に他に影響を与えるゲームオブジェクトではありません。 
従って、最も簡単な**n秒後に削除**という方法で対処します。  
Bullet GameObject delete but a parent of PlayerBullet GameObject don't delete.
If bullet keep firing, PlayerBullet keeps staying as trash. So PlayerBullet have to delete.
Any way to delete PlayerBullet, but PlayerBullet isn't GameObject that influence other.
So deal with this problem the easiest way, **delete n seconds after**.

Bullet.cs

```cs
using UnityEngine;

public class Bullet : MonoBehaviour
{
	// Bullet move speed
	public int speed = 10;
	
	// Time from GameObject generate to eliminate
	public float lifeTime = 5;
	
	void Start ()
	{
		// Enemy move to the minus direction of a Y axis of a local coordinate.
		GetComponent<Rigidbody2D>().velocity = transform.up.normalized * speed;
		
		// GameObject eliminate after lifeTime second
		Destroy (gameObject, lifeTime);
	}
}
```


PlayerBulletは1秒後に、EnemyBulletは5秒後に削除するようにしましょう。  
PlayerBullet delete after 1 second and EnemyBullet delete after 5 second.  


![](images/game/05/bullet_lifetime_playerbullet.png)  


![](images/game/05/bullet_lifetime_enemybullet.png)  


### Finish part05

This part is finished. If you get stuck, Download below project file and next part.

[Download file that project file in this part](project/game_05_ShootingGame.zip)