前章ではタイトルを付け、ゲームの「開始」と「終了」を明確にしました。 
次は、ゲームを面白くする要素として「HP（ヒットポイント）」と「弾の攻撃力」そして「エネミーがダメージを受けた時のアニメーション」「プレイヤーの無敵アニメーション」を実装します。  
Last time, game "Start" and "End" definite by attaching title. 
This part, implement "Hit Point" "Bullet Power" "Animation of Enemy damaged" "Animation of Player invisible" that the element which plays a game fun.  


11.1 Implement HP(hit point) and Power
-------------------------------------------------------------------------


まずは**Enemy.cs**にヒットポイントを実装します。  
First, implement Enemy HP in **Enemy.cs**  

Enemy.cs

```cs
using UnityEngine;
using System.Collections;

public class Enemy : MonoBehaviour
{
	// Hit point
	public int hp = 1;
	
	// Spaceship componemt
	Spaceship spaceship;
	
	IEnumerator Start ()
	{
		
		// Get spaceshipcomponent
		spaceship = GetComponent<Spaceship> ();
		
		// Enemy move to the minus direction of a Y axis of a local coordinate.
		Move (transform.up * -1);
		
		// If canShot is false, coroutine finish.
		if (spaceship.canShot == false) {
			yield break;
		}
		
		while (true) {
			
			// Get all child elements
			for (int i = 0; i < transform.childCount; i++) {
				
				Transform shotPosition = transform.GetChild (i);
				
				// Bullet shoot ShotPosition as a location and angle.
				spaceship.Shot (shotPosition);
			}
			
			// Wait for input shotDelay
			yield return new WaitForSeconds (spaceship.shotDelay);
		}
	}
	
	// Move Emeny
	public void Move (Vector2 direction)
	{
		GetComponent<Rigidbody2D>().velocity = direction * spaceship.speed;
	}
	
	void OnTriggerEnter2D (Collider2D c)
	{
		// Get layer name
		string layerName = LayerMask.LayerToName (c.gameObject.layer);
		
		// When layer name isn't Bullet (Player), do nothing.
		if (layerName != "Bullet (Player)") return;
		
		// Delete Bullet
		Destroy(c.gameObject);
		
		// Explosion
		spaceship.Explosion ();
		
		// Delete Enemy
		Destroy (gameObject);
	}
}
```


次に**Bullet.cs**に攻撃力を実装します。  
Implement Bullet Power in **Bullet.cs**.  


Bullet.cs

```cs
using UnityEngine;

public class Bullet : MonoBehaviour
{
	// Bullet speed
	public int speed = 10;
	
	// From generate GameObject to delete it
	public float lifeTime = 1;
	
	// Power
	public int power = 1;
	
	void Start ()
	{
		// Move to the minus direction of a Y axis of a local coordinate.
		GetComponent<Rigidbody2D>().velocity = transform.up.normalized * speed;
		
		// Delete input lifeTime second
		Destroy (gameObject, lifeTime);
	}
}
```


### When HP become 0, Enemy is Exploded.

**Enemy.cs**のOnTriggerEnter2Dメソッド内にヒットポイントを減らしていく処理を実装していきます。 
今回はたまの攻撃力の数値でヒットポイントを減らしていきます。  
Implement processing that HP reduce in the OnTriggerEnter2D method of the **Enemy.cs**. 
So HP is reduced by Bullet power numerical value.  


Enemy.cs

```cs
using UnityEngine;
using System.Collections;

public class Enemy : MonoBehaviour
{
	// Hit point
	public int hp = 1;
	
	// Spaceship component
	Spaceship spaceship;
	
	IEnumerator Start ()
	{
		
		// Get Spaceship component
		spaceship = GetComponent<Spaceship> ();
		
		// Enemy move to the minus direction of a Y axis of a local coordinate.
		Move (transform.up * -1);
		
		// If canShot is false, coroutine finish.
		if (spaceship.canShot == false) {
			yield break;
		}
		
		while (true) {
			
			// Get all child elements
			for (int i = 0; i < transform.childCount; i++) {
				
				Transform shotPosition = transform.GetChild (i);
				
				// Bullet shoot ShotPosition as a location and angle.
				spaceship.Shot (shotPosition);
			}
			
			// Wait for input shotDelay
			yield return new WaitForSeconds (spaceship.shotDelay);
		}
	}
	
	// Move Enemy
	public void Move (Vector2 direction)
	{
		GetComponent<Rigidbody2D>().velocity = direction * spaceship.speed;
	}
	
	void OnTriggerEnter2D (Collider2D c)
	{
		// Get layer name
		string layerName = LayerMask.LayerToName (c.gameObject.layer);
		
		// When layer name isn't Bullet (Player), do nothing.
		if (layerName != "Bullet (Player)") return;
		
		// Get PlayerBullet Transform
		Transform playerBulletTransform = c.transform.parent;
		
		// Get Bullet component
		Bullet bullet =  playerBulletTransform.GetComponent<Bullet>();
		
		// Reduce HP
		hp = hp - bullet.power;
		
		// Delete bullet
		Destroy(c.gameObject);
		
		// If HP not more than 0
		if(hp <= 0 )
		{
			// Explode
			spaceship.Explosion ();
			
			// Delete Enemy
			Destroy (gameObject);
		}
	}
}
```


**Waveプレハブ**のEnemyを3つ選択し、HPの値を**10**にします。  
Select 3 Enemy in **Wave Prefab**, HP numerical value input **10**.  


![](images/game/11/enemy_hitpoint.png)  


ゲームを再生してみましょう。プレイヤーの弾に何発か当たらないとエネミーは爆発しなくなります。  
Play the game. If not so Enemy hit Player bullet some time, Enemy don't explode.  


11.2  Animation of damaged
------------------------------------------------------


![](images/game/11/damage_enemy.png)  


エネミーがダメージを受けたときに、わかりやすく機体の色を赤色にします。  
When Enemy damaged, Enemy airframe become red.  


### Make layer - Animator


![新しいレイヤーを作成し、ダメージを受けた時の表現を実装する（完成図）](images/game/11/animator_layer.png)  
fig11.1: Make new layer and implement damaged animation(as-built drawing)


エネミーには既に**Normal**という「スプライトを切り替えていく」アニメーションがあります。 
今回はそのNormalアニメーションに、色を変化させるアニメーションを「上書き」する形でダメージを表現します。  
Enemy already have animation of "switch sprite" named **Normal**.
This time, damaged animation that change color overwrite on Normal animation.  


#### Add layer


レイヤーを追加します。 追加した後は、**NameをDamage Layer**、**Weightを1**にしてください。  
Add layer. After add, Name is **Damage Layer**, **Weight input 1**.  


![レイヤーの追加](images/game/11/add_animator_layer.png)  
fig11.2: Add layer


![レイヤー名とウェイトの変更](images/game/11/rename_layername_and_change_weight.png)  
fig11.3: Change layer name and weight  


図11.3にBlendingという項目があり、これが**Override**で**Weightが1**であれば「他のレイヤーで同じ色のアニメーションをしている場合でも、Damage
Layerの色のアニメーションを使用する」事になります。  
"Blending" item in figure11.3, when **Override** and **Weight is 1**, "If the animation with the same color is carried out by another layers, use Damage Layer color animation".  


#### Make Damage animation


**Enemy**フォルダ上で右クリックし、`Create -> Animation`を選択してアニメーションのアセットを作成します。名前は**Damage**としてください。  
Right-click **Enemy** directory and select `Create -> Animation`, make asset animation. Named **Damage**.  


![フォルダを右クリックしてメニューを選択するとフォルダ下に作成される](images/game/11/create_damage_animation.png)  
fig11.4: Right-click and select menu, make under directory  


作成したらアニメーターに登録するためにDamageアニメーションをアニメーターの**Damage Layer**上にドラッグ＆ドロップします。  
Make asset, Animator of Damage animation drag and drop on **Damage Layer** in order to register Animator.  


![](images/game/11/drag_damage_animation.png)  


次はアニメーションを作成していきます。一度**Enemyのプレハブ**をシーン上へドラッグ＆ドロップしてください。  
Next, make animation. **Enemy Prefab** drag and drop on Scene once.  


![](images/game/11/drop_enemy.png)  


**Enemy**ゲームオブジェクトを選択しながら、**Window -> Animation**を選択し、Animationウィンドウを開きます。 
開いたらNormalアニメーションが選択されているので、Damageアニメーションへ変更します。  
Selecting **Enemy** GameObject, select **Window -> Animation**, open Animation window.  
When opening animation, already selected Normal animation, change Damage animation.  


![](images/game/11/select_damage_animation.png)  


アニメーションを行うプロパティを登録します。 
`Add Curve`ボタンで**Sprite Renderer -> Color**を追加してください。  
Register property execute animation. 
Select `Add Curve` button and add **Sprite Renderer -> Color**.  


![](images/game/11/add_sprite_color_curve.png)  


するとデフォルトでKeyが2箇所、設定されているので右側のKeyを削除します。
Keyを右クリックして**Delete Keys**を選択してください。
Key already setting 2 items default and right side key delete.  
Right-click key and select **Delete Keys**.  


![](images/game/11/delete_key.png)  


更に２つの操作を行います。 
まずは、0フレーム目にあるKeyを5フレーム目に移動させます。 
一番上のKeyをドラッグして5フレームまで移動させてください。 
フレーム数の確認は左上で確認することが出来ます。 
次に色の情報を変更します。 
**Color.rを1**、**Color.gを0**、**Color.bを0.6**、**Color.aを1**にしてください。  
Besides 2 operate. 
First, Key position 0 frame move to 5 frame. 
Upper key most drag 5 frame. 
Enable to confirm frame number at the upper left. 
Next, change color information. 
**Color.r is 1**, **Color.g is 0**, **Color.b is 0.6**, **Color.a is 1**.


![](images/game/11/move_key_and_change_color_property.png)  


インスペクターのプレビューでエネミーが赤色になっているはずです。  
Enemy color become red in preview in inspector.  


![](images/game/11/pprite_preview.png)  


#### Make trigger


ダメージを受けた時のみエネミーを赤色にするため、**トリガー**という機能を使います。 
まずアニメーター上で**空のステート**を作成します。 
アニメーターウィンドウ上で右クリックをして、`Create State -> Empty`を選択してください。  
In order to change color red when damaged, use function **Trigger**.  
First, Make **Empty State** on Animator. 
Right-click on Animator window and select `Create State -> Empty`.  


![](images/game/11/create_state_empty.png)  


名前を**Dummy**とします。ステートの名前を変更するにはインスペクター上で行います。 
ステートをクリックしてインスペクターを表示させましょう。  
Name **Dummy**. Change State name on Inspector. 
Click State and display on Inspector.  


![](images/game/11/rename_dummy_state.png)  


次にDummyをデフォルトステートとします。 Dummyステート上で右クリックして`Set As Default`を選択してください。  
デフォルトステートはゲーム再生直後に再生されるステートのことを指します。 
こうすることによって、ゲーム再生時、Damage LayerではDummyステートが再生され、**何もアニメーションを行わない**状態になります。  
Next, Dummy change default state. Right-click on state and select `Set Ad Default`.  
Default State is that just playing game. 
Setting default, Dummy State is played in game playing on Damage Layer and **the condition that nothing execute** condition.  


![](images/game/11/set_as_default.png)  


次は何も行わない状態からトリガーによって**Damageアニメーションを再生 -> 何も行わない状態 -> Damageアニメーション...**と繰り返し状態の遷移を行うようにします。Dummy上で右クリックし、**Make Transition**を選択します。  
Next, from the state that nothing execute to the such as repeat state transition. 
**Play Damage animation → the state that nothing execute → Play Damage animation...** 
Right-click on Dummy, select **Make Transition**.  


![](images/game/11/make_transition.png)  


カーソルに矢印が追従するのでDamageステート上でクリックします。 
そうするとDummyステートからDamageステートへ**何らかの条件で遷移する**事ができるようになります。  
Arrow follow cursor, click on Damage state. 
Then enable to **transition by something requirement** from Dummy State to Damage state.  


![](images/game/11/assign_transition_1.png)  


同じようにDamageステートからDummyステートへのTransitionも作成しましょう。  
Same as above, make transition by Right-click on Damage, select **Make Transition** and click Dummy State.  


![](images/game/11/assign_transition_2.png)  


次にトリガーを作成します。 
アニメーターウィンドウの左上にあるParametersタブを押してParametersに切り替え、＋ボタンを押して**Trigger**を選択してください。
Make trigger. 
Push Parameters tab on upper left Animator window and switch Parameters, push "+" button and select **Trigger**.  


![](images/game/11/create_trigger.png)  


名前を**Damage**とします。  
Named **Damage**.  


![](images/game/11/rename_damage_trigger.png)  


DummyステートからDamageステートへのTransitionをクリックし、表示されたインスペクターのConditionsを＋を押して追加し、名前をDamageへと変更します。 
さらに、Has Exit Timeのチェックを外しておきましょう。 
DamageステートからDummyステートへのTransitionはそのままにしておきましょう。  
Click Transition from Dummy State to Damage State, add condition by push "+" in condition of inspector. Named "Damage".
Besides check remove "Has Exit Time". 
Transition from Damage State to Dummy State leave something as it is.  


![ConditionsをDamageへ](images/game/11/set_damage_trigger.png)  
fig11.5: From Conditions to Damage  


![そのまま変更なし](images/game/11/damage_dummy_transition.png)  
fig11.6: No change  


### Set Trigger from script


ダメージを受けた時に「トリガーをセット」してダメージアニメーションを再生させます。 
まずは**Spaceship.cs**にAnimatorコンポーネントを取得するメソッドを追加します。  
When Damaged, "set Trigger" and play Damage animation. 
First, method that acquire animation component add to **Spaceship.cs**.  


Spaceship.cs

```cs
using UnityEngine;

[RequireComponent(typeof(Rigidbody2D), typeof(Animator))]
public class Spaceship : MonoBehaviour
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

    // Animator component
    private Animator animator;

    void Start ()
    {
        // Get Animator component
        animator = GetComponent<Animator> ();
    }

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

    // Get Animator component
    public Animator GetAnimator()
    {
        return animator;
    }
}
```



OnTriggerEnter2Dメソッド内にある、エネミーのHPをチェックしている部分を「HPが0以上であればDamageトリガーをセットする」ようにします。  
In OnTriggerEnter2D, a part of check Enemy's HP make "if HP more than 0, set Damage Trigger".  


Enemy.cs

```cs
using UnityEngine;
using System.Collections;

public class Enemy : MonoBehaviour
{
	// Hit Point
	public int hp = 1;
	
	// Spaceship component
	Spaceship spaceship;
	
	IEnumerator Start ()
	{
		
		// Get Spaceship component
		spaceship = GetComponent<Spaceship> ();
		
		// Enemy move to the minus direction of a Y axis of a local coordinate.
		Move (transform.up * -1);
		
		// If canShot is false, coroutine finish.
		if (spaceship.canShot == false) {
			yield break;
		}
		
		while (true) {
			
			// Get all child elements
			for (int i = 0; i < transform.childCount; i++) {
				
				Transform shotPosition = transform.GetChild (i);
				
				// Bullet shoot ShotPosition as a location and angle.
				spaceship.Shot (shotPosition);
			}
			
			// Wait for input shotDelay
			yield return new WaitForSeconds (spaceship.shotDelay);
		}
	}
	
	// Spaceship move
	public void Move (Vector2 direction)
	{
		GetComponent<Rigidbody2D>().velocity = direction * spaceship.speed;
	}
	
	void OnTriggerEnter2D (Collider2D c)
	{
		// Get layer name
		string layerName = LayerMask.LayerToName (c.gameObject.layer);
		
		// When layer name isn't Bullet (Player), do nothing.
		if (layerName != "Bullet (Player)") return;
		
		// Get PayerBullet Transform
		Transform playerBulletTransform = c.transform.parent;
		
		// Get Bullet component
		Bullet bullet =  playerBulletTransform.GetComponent<Bullet>();
		
		// Reduce Hit Point
		hp = hp - bullet.power;
		
		// Delete Bullet
		Destroy(c.gameObject);
		
		// HP not more than 0
		if(hp <= 0 )
		{
			// Explode
			spaceship.Explosion ();
			
			// Delete Enemy
			Destroy (gameObject);
			
		}else{
			
			spaceship.GetAnimator().SetTrigger("Damage");
			
		}
	}
}
```


最後にEnemyゲームオブジェクトを削除して、ゲームを再生してみましょう。 
弾が当たった時にエネミーが赤色になりました。ですが徐々に赤色になり、徐々に元の色に戻るアニメーション（フェード）になっています。  
もう一度、アニメーターのTransitionのインスペクターを確認しましょう。 
図11.7と図11.8のようにDummyステートからDamageステートへのTransitionのFadeのつまみを限りなく近づけてみましょう。  
At last, Delete GameObject and play the game. 
When bullet hit enemy, become red. But gradually become red, gradually back to the original animation(fade). 
Once more, confirm Animation Inspector in Animator. 
Fade a 2 switch of transition from Dummy State to Damage State close to the limit like figure 11.7 and 11.8.  


![](images/game/11/before_crossfade_1.png)  
fig11.7:  


![](images/game/11/after_crossfade_1.png)  
fig11.8:  


DamageステートからDummyステートへのTransitionも同じ設定を行います。 
ただし、**Exit Timeを1**へ設定してください。  
As a same set up Transition from Damage State to Dummy State. 
But, set up **Exit time input 1**.  


![](images/game/11/before_crossfade_2.png)  
fig11.9:  


![](images/game/11/after_crossfade_2.png)  
fig11.10:  


ゲームを再生してみてください。ダメージを受けた時、瞬間的に赤色になるはずです。  
Play the game. When damaged, color become red in a moment.  


11.3  The Player invincible hour
--------------------------------------------------

ゲーム開始時にプレイヤーを点滅させ、無敵の状態を実装します。 
実装方法はエネミーのダメージアニメーションの実装と同じです。  
Implement Player is flashed and invincible state, when game start. 
Way of implement is a same as Damage animation of Enemy.  


### Add Layer


Playerアニメーターコントローラーを**ダブルクリック**してAnimatorウィンドウを開きます。  
**Double-click** Player Animator Controller and open Animation window.  


![](images/game/11/player_animator.png)  


**Invincible Layer**を追加します。 **Weightを1**にするのを忘れないで下さい。  
Add **InVincible Layer**. **Weight input 1**.  


![](images/game/11/add_invincible_layer.png)


### Make Animation


Playerプレハブをシーン上へドラッグ＆ドロップしてください。  
Drag and Drop Player Prefab on Scene.  


![](images/game/11/drop_player.png)  


次にアニメーションのアセットを作成します。**Player**フォルダを選択し右クリックをして、`Create -> Animation`を選択しください。  
Next, make asset Animation. Right-click **Player** directory and select `Create -> Animation`.  


![](images/game/11/create_animation_player.png)  


作成されたアニメーションのアセット名は**Invincible**とします。  
Animation asset named **Invincible**.  


![](images/game/11/create_invincible_animation.png)  


**Invincible**アニメーションの**Loop Time**にチェックを入れてください。  
Check input **Loop Time** in **Invincible** animation.  


![](images/game/11/check_invincible_loop.png)  


**Invincible Layer**に**Invincible**アニメーションをドラッグ＆ドロップし、**Invincible**ステートを作成します。  
Drag and drop from **Invincible** to **Invincible Layer**, make **Invincible** state.  


![](images/game/11/drop_invincible_animation.png)  


`Create State -> Empty`で**Dummy**ステートを作成し、**Invincible**ステートから**Dummy**ステートへのTransitionを作成します。 
Transitionの**Exit Timeは3**にしてください。これは3回**Invincible**アニメーションをループさせる処理になります。  
Make **Dummy** State by `Create State -> Empty`, make transition by Right-click on **Invincible** State, select **Make Transition** and click **Dummy** State. 
In Transition, **Exit Time input 3** in order to loop 3 times **Invincible** Animation.  


![](images/game/11/create_dummy_and_transition.png)  


次にアニメーションを作成していきます。 
**Player**ゲームオブジェクトを選択しながらAnimationウィンドウを開き、**Invincible**アニメーションを選択してください。  
Make animation. While select **Player** GameObject, select **Window -> Animation**, open Animation window. 
When opening animation, already selected Normal animation, change **Invincible** animation.  


![](images/game/11/select_invincible_animation.png)  


`Add Curve`ボタンで**Sprite Renderer -> Enabled**と**Box Collider 2D -> Enabled**の２つを追加してください。
Select `Add Curve` button and add **Sprite Renderer -> Enable**, **Box 2D -> Enable**.    


![](images/game/11/add_sprite_renderer_enable_player.png)  
fig11.11:  


![](images/game/11/add_boxcolider2d_enable_player.png)  
fig11.12:  


0フレーム目はオフに、60フレーム目はオンにします。ただし、**Box Collider 2Dのキーは削除**してください。 
**Invincible**アニメーション再生中にコライダーを無効化し、当たり判定を発生させないことで無敵を実現させます。  
0 frame is off, 60 frame is on but **delete Box Collider 2D key**. 
Collider make invalid during play the game and don't make generate Collider Detection, implement Invincible.


![](images/game/11/invincible_0_frame.png)  
fig11.13:  


![](images/game/11/invincible_60_frame.png)  
fig11.14:  


これを交互に60フレームまで「オフ、オン、オフ、オン...」というようにキーを打ち込んでください。この作業を楽にする方法として、キーのコピー＆ペーストがあります。キーを選択し`⌘(Ctrl)+C`でコピーしたら**0:10**の文字があるところをマウスでクリックし`⌘(Ctrl)+V`でペーストしてください。
the value alternates between 1 and 2
Feed "Sprite Renderer.Enabled" key until 60 flame alternates between off and on.  
Select key, copy `⌘(Ctrl)+C` where click **0:10**, paste `⌘(Ctrl)+V`. 

![](images/game/11/invincible_0_60_frame.png)  


最後に**Player**ゲームオブジェクトを削除して、ゲームを再生してみてください。ゲームを開始すると点滅の無敵状態が３秒間続きます。  
At the end delete **Player GameObject** and play the game. 
Start game, flash Player and invincible continue for 3 seconds.  

### Finish part 11


This part is finished. If you get stuck, Download below project file and next part.

[Download file that project file in this part](project/game_11_ShootingGame.zip)
