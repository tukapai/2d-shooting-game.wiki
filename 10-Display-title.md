![](images/game/10/title_1.png)  


ゲームを開始する前にタイトル画面を表示します。  
Before beginning the game, display a title screen.  

10.1　Display title
--------------------------------------------

空のゲームオブジェクトを作成し、名前を**Title**とします。Titleゲームオブジェクトの**位置はX 0 Y 0 Z 0**とします。  
Make empty GameObject and named **Title**. 
Title GameObject position input **X 0 Y 0 Z 0**.  

次に、もう一つ空のゲームオブジェクトを作成し、名前を**Shooting Game**として、Titleの子要素とします。
名前を変更したら、メニューの`Component -> Rendering -> GUI Text`を選択し、GUIテキストを作成します。
Make one more empty GameObject and named **Shooting Game**, make child elements in **Title**. 
Named changing, in menu bar select `Component -> Rendering -> GUI Text` and make GUI text.  


![](images/game/10/menu_gui_text.png)  


Titleの子要素とした**Shooting Game**のパラメータを設定していきます。
**Shooting Game**の**位置はX 0.5 Y 0.65 Z 0**とします。
**Textを「Shooting Game」**、**Anchorを「uppercenter」**、`Fonts`フォルダの**SAM\_5C\_27TRG\_**を**Font**へ格納、**FontSizeを「60」**とします。
Set parameter on making child elements **Shooting Game**. 
**Shooting Game** position input **X 0.5 Y 0.65 Z 0**. 
Text input **"shooting Game**, Anchor input **"uppercenter"**, 
store **SAM\_5C\_27TRG\_** in **Font**, FontSize input **60**.  


![](images/game/10/set_shooting_game.png)  

![](images/game/10/title_shooting_game_only.png)  
fig10.1: Is it shown to a scene this figure?  


次に**Shooting Game**ゲームオブジェクトをDuplicateして、名前を**Press X**とします。
**Shooting Game**ゲームオブジェクトと変更する部分は**位置のYを0.45**、**Textを「Press X」**になります。  
Duplicate **Shooting Game** GameObject and named **Press X**. 
Change position **Y 0.45** and Text **Press X**.  


![](images/game/10/set_press_x.png)  

![](images/game/10/title_2.png)  
fig10.2: Is it shown to a scene this figure?  


10.2　Make manager class "Title -> Game Start -> Player Destroy -> Title" loop.
------------------------------------------------------------------------------------------------------------------

タイトル表示中はプレイヤーやWaveの作成を行わないようにします。  
When display title, don't make Player and Wave.  


### Delete Player GameObject

まずはPlayerの**位置を X 0 Y -2.5 Z 0**にしてプレハブを更新して、Playerゲームオブジェクトを削除してください。  
Input player position **X 0 Y -2.5 Z 0** and update Prefabs, Delete Player GameObject.  

![](images/game/10/player_position.png)  


### Make Manager

空のゲームオブジェクトを作成し、名前を**Manager**とします。
次に**Manager.cs**を`Scripts`フォルダの中に作成します。
Make empty GameObject and named **Manager**. 
Next, make **Manager.cs** in `Scripts` directory.  


Manager.cs

```cs
using UnityEngine;

public class Manager : MonoBehaviour
{
    // Player Prefab
    public GameObject player;

    // Title
    private GameObject title;

    void Start ()
    {
        // Reference Title GameObject and acquire.
        title = GameObject.Find ("Title");
    }

    void Update ()
    {
        // When isn't during the game, if press X key, return true.
        if (IsPlaying () == false && Input.GetKeyDown (KeyCode.X)) {
            GameStart ();
        }
    }

    void GameStart ()
    {
        // When start the game, hidden title and appear the player.
        title.SetActive (false);
        Instantiate (player, player.transform.position, player.transform.rotation);
    }

    public void GameOver ()
    {
        // When the game is over, display title.
        title.SetActive (true);
    }

    public bool IsPlaying ()
    {
        // Judge whether or not during the game, title is display or non-display.
        return title.activeSelf == false;
    }
}
```

### If cause NullReferenceException ?

スクリプトの実行順によっては Manager.cs で参照するはずの title を取得する前に Emitter.cs などで title にアクセスしようとしてしまいます。
この時に NullReferenceException が発生してしまうかもしれません。
この解決方法としてスクリプトの実行順を管理する「Script Execution Order」を利用します。  

メニューの **Edit -> Project Settings -> Script Execution Order** を選択することで MonoManager がインスペクターに表示されます。
元々スクリプトの実行順は保証されているわけではなく、ユーザーは実行順を把握することは出来ません。
その状態が「Default Time」と表記されている部分です。  

MonoManagerでは「Default Time」から特定のスクリプトを抜き出して実行タイミングを指定することが出来ます。  

「＋」ボタンを押して Manager を選択してみましょう。  

![](images/game/10/monomanager_setup1.png)

すると、Managerの実行タイミングを表すフィールドが追加されるので、そのフィールドを摘んで「Default Time」の上に移動させます。

![](images/game/10/monomanager_setup2.png)

これで全スクリプトで一番最初に実行されるのは Manager.cs となりました。

### マネージャーにPlayerプレハブの設定



![](images/game/10/set_player_prefab.png)



10.3　他のスクリプトからマネージャーを呼び出す
----------------------------------------------------------------------

Player.csを修正します。



Player.cs

```cs
using UnityEngine;
using System.Collections;

public class Player : MonoBehaviour
{
	// Spaceshipコンポーネント
	Spaceship spaceship;
	
	IEnumerator Start ()
	{
		// Spaceshipコンポーネントを取得
		spaceship = GetComponent<Spaceship> ();
		
		while (true) {
			
			// 弾をプレイヤーと同じ位置/角度で作成
			spaceship.Shot (transform);
			
			// ショット音を鳴らす
			GetComponent<AudioSource>().Play();
			
			// shotDelay秒待つ
			yield return new WaitForSeconds (spaceship.shotDelay);
		}
	}
	
	void Update ()
	{
		// 右・左
		float x = Input.GetAxisRaw ("Horizontal");
		
		// 上・下
		float y = Input.GetAxisRaw ("Vertical");
		
		// 移動する向きを求める
		Vector2 direction = new Vector2 (x, y).normalized;
		
		// 移動の制限
		Move (direction);
		
	}
	
	// 機体の移動
	void Move (Vector2 direction)
	{
		// 画面左下のワールド座標をビューポートから取得
		Vector2 min = Camera.main.ViewportToWorldPoint(new Vector2(0, 0));
		
		// 画面右上のワールド座標をビューポートから取得
		Vector2 max = Camera.main.ViewportToWorldPoint(new Vector2(1, 1));
		
		// プレイヤーの座標を取得
		Vector2 pos = transform.position;
		
		// 移動量を加える
		pos += direction  * spaceship.speed * Time.deltaTime;
		
		// プレイヤーの位置が画面内に収まるように制限をかける
		pos.x = Mathf.Clamp (pos.x, min.x, max.x);
		pos.y = Mathf.Clamp (pos.y, min.y, max.y);
		
		// 制限をかけた値をプレイヤーの位置とする
		transform.position = pos;
	}
	
	// ぶつかった瞬間に呼び出される
	void OnTriggerEnter2D (Collider2D c)
	{
		// レイヤー名を取得
		string layerName = LayerMask.LayerToName(c.gameObject.layer);
		
		// レイヤー名がBullet (Enemy)の時は弾を削除
		if( layerName == "Bullet (Enemy)")
		{
			// 弾の削除
			Destroy(c.gameObject);
		}
		
		// レイヤー名がBullet (Enemy)またはEnemyの場合は爆発
		if( layerName == "Bullet (Enemy)" || layerName == "Enemy")
		{
			// Managerコンポーネントをシーン内から探して取得し、GameOverメソッドを呼び出す
			FindObjectOfType<Manager>().GameOver();
			
			// 爆発する
			spaceship.Explosion();
			
			// プレイヤーを削除
			Destroy (gameObject);
		}
	}
}
```



Emitter.csを修正します。



Emitter.cs

```cs
using UnityEngine;
using System.Collections;

public class Emitter : MonoBehaviour
{
    // Waveプレハブを格納する
    public GameObject[] waves;

    // 現在のWave
    private int currentWave;

    // Managerコンポーネント
    private Manager manager;

    IEnumerator Start ()
    {

        // Waveが存在しなければコルーチンを終了する
        if (waves.Length == 0) {
            yield break;
        }

        // Managerコンポーネントをシーン内から探して取得する
        manager = FindObjectOfType<Manager>();

        while (true) {

            // タイトル表示中は待機
            while(manager.IsPlaying() == false) {
                yield return new WaitForEndOfFrame ();
            }

            // Waveを作成する
            GameObject g = (GameObject)Instantiate (waves [currentWave], transform.position, Quaternion.identity);

            // WaveをEmitterの子要素にする
            g.transform.parent = transform;

            // Waveの子要素のEnemyが全て削除されるまで待機する
            while (g.transform.childCount != 0) {
                yield return new WaitForEndOfFrame ();
            }

            // Waveの削除
            Destroy (g);

            // 格納されているWaveを全て実行したらcurrentWaveを0にする（最初から -> ループ）
            if (waves.Length <= ++currentWave) {
                currentWave = 0;
            }

        }
    }
}
```



さて、ゲームを再生してみてください。タイトル表示中はプレイヤーも敵も出てませんか？Xキーを押すとゲームが開始されますか？

### 第10回終わり

今回はここで終了です。つまずいてしまった方はプロジェクトファイルをダウンロードして新たな気持ちで次の回へ進みましょう。

[今回のプロジェクトファイルをダウンロード](project/game_10_ShootingGame.zip)