現状ではWaveが1つしかありません。これを5つまで増やし、更にスコアを実装します。  
Wave is only one at present. Wave type increase 5 and implement score.  


![](images/game/12/finish_1.png)



12.1　Make Wave
----------------------------------------

Waveをさらに4つ増やします。[第07回](./07.html)で作成したWaveプレハブを複製したものを改良していきます。  
Waveのエネミーの配置は同じにしなくても問題ありません。例として4つのWaveを紹介します。  
Wave increase 4 further. Improve copied Wave have made in [part 07](./07.html). 
If enemy arrangement of Wave don't make it same, it's no problem. 
Introduce 4 Wave an example.  

Download [Wave.unitypackage](project/Wave.unitypackage)  

### Wave 2

弾を打たない、HPが4の大量のエネミー  
Can't shot, HP 4 and a large quantity.  

![](images/game/12/wave_2.png)  


### Wave 3

弾を撃つ、HP10のエネミー  
Can shot and HP 10  

![](images/game/12/wave_3.png)  


### Wave 4

左右から登場する弾を撃つ、HP10のエネミー  
Appearance right and left, can shot and HP 10.  

![](images/game/12/wave_4.png)  


### Wave 5

大きさが3倍で、弾を一度に大量に撃つ、HP100のエネミー  
Scale is three times, can a large quantity bullet and HP 100.  

![](images/game/12/wave_5.png)  

作成できたら**Emitter**ゲームオブジェクトをクリックし、インスペクターのWavesへドラッグ＆ドロップしてWaveを追加します。  
When have made, click **Emitter** GameObject and Drag & Drop Waves of Inspector in order to add Wave.  

![](images/game/12/drag_emitter.png)  


ゲームを再生してみましょう。Wave -> Wave 2 -> Wave 3 -> Wave 4 -> Wave 5 -> Wave ... と延々とループしているはずです。 
少し難しいと感じたら自分で難易度を調整してみましょう。 
エネミーのHPや向きや移動スピード、ShotPositionゲームオブジェクトの増減で調整可能です。  
Play the game. Enemy must be looped Wave -> Wave 2 -> Wave 3 -> Wave 4 -> Wave 5 -> Wave ... 
If you feel difficulty, adjust degree of difficulty by myself. 
Enemy HP, direction and move speed is able to adjust by GameObject in Enemy or ShotPosition.  

12.2　Implement score
------------------------------------------

最後の要素として「スコア」を実装します。 
今回はゲーム中に獲得した現在のスコアと、今までのハイスコアを実装します。  
Implement score as last element. 
Implement the present score get during a game and the best score.  

### Display score

スコアを画面に表示するためにGUITextを配置します。 
**空のゲームオブジェクト**を作成し、名前を**Score GUI**としましょう。 
Transformの**Positionは X 0 Y 0 Z 0**にしてください。  
Set "GUIText" in order to display score. 
Make **empty GameObject** and named **Score GUI**. 
Transform Position input **X 0 Y 0 Z 0**.

![](images/game/12/create_score_gameobject.png)  

もう一つ**空のゲームオブジェクト**を作成し、インスペクターの**Add Component**ボタンを押して**GUI Text**を追加してください。 
"GUI..."という風に名前を入力してフィルターすることも出来ます。 
これで、GUI Textコンポーネントが付いたゲームオブジェクトが作成されます。  
Make one more **empty GameObject** and push **Add Component** button in Inspector, add **GUI Text**. 
To filter by input the name like "GUI...". 
Make GameObject with GUI Text component as a result.  

![](images/game/12/create_guitext.png)  


同じものをもう１つ作成し、**Score GUI**の子要素とします。 
そして、名前を**Score**と**HighScore**にしましょう。  
Make one more the same GameObject and child in **Score GUI**. 
Named **Score** and **HighScore**.  

![](images/game/12/rename.png)  

**Score**と**HighScore**の設定を行います。 
**TransformのPosition**、**GUITextのText**、**Anchor**、**Font**、**Font Size**を図12.1と図12.2を見ながら設定しましょう。  
Set **Score** and **HighScore**. 
Input Transform **Position**, GUIText **Text**, **Anchor**, **Font**, **Font Size** with seeing figure 12.1, 12.2.  

![](images/game/12/score.png)  
fig12.1:  

![](images/game/12/highscore.png)  
fig12.2:  

正しく設定を行うと図12.3のようにゲームビューの右上と右下に**0**と表示が行われます。  
When setting is right, display **0** the upper right and the lower right of a game view.   

![](images/game/12/correct_view.png)  
fig12.3:  

### Make spript

**Score.cs**を**Scripts**フォルダ配下に作成してください。  
Make **Score.cs** file in **Scripts** directory.  

![](images/game/12/create_score_script.png)  

今回、スコアの保存は`PlayerPrefs`クラスを使用して保存します。
In order to preserve score, use `PlayPrefs` class.  

### PlayerPrefs

このクラスはゲームで保存しておきたいデータを保存するためのクラスです。 
例えばゲームの進行度やサウンドのボリューム、ハイスコア、ランキング、などはPlayerPrefsでデータを保持することで実現できます。 
細かな制限もあるので、詳しくはドキュメントの[PlayerPrefs](http://docs.unity3d.com/ja/current/ScriptReference/PlayerPrefs.html)を御覧ください。 
`PlayPrefs` class is the class to preserve the data I'd like to preserve by a game. 
For example, game progress and volume of sound, high score, ranking, etc is able to implement by keeping data. 
Please refer document [PlayerPrefs](http://docs.unity3d.com/ScriptReference/PlayerPrefs.html) for more information.  

Score.cs

```cs
using UnityEngine;

public class Score : MonoBehaviour
{
    // Display score GUIText
    public GUIText scoreGUIText;

    // Display High score GUIText
    public GUIText highScoreGUIText;

    // Score
    private int score;

    // High score
    private int highScore;

    // Key in order to preserve PlayerPrefs
    private string highScoreKey = "highScore";

    void Start ()
    {
        Initialize ();
    }

    void Update ()
    {
        // If Score larger than High score
        if (highScore < score) {
            highScore = score;
        }

        // Display Score and High score
        scoreGUIText.text = score.ToString ();
        highScoreGUIText.text = "HighScore : " + highScore.ToString ();
    }

    // Restore Score before playing the game.
    private void Initialize ()
    {
        // Restore Score to 0
        score = 0;

        // Acquire High Score. If don't preserve, acquire 0.
        highScore = PlayerPrefs.GetInt (highScoreKey, 0);
    }

    // Add point
    public void AddPoint (int point)
    {
        score = score + point;
    }

    // Preserve High score
    public void Save ()
    {
        // Preserve High score
        PlayerPrefs.SetInt (highScoreKey, highScore);
        PlayerPrefs.Save ();

        // Restore before playing the game.
        Initialize ();
    }
}
```


作成した**Score.cs**を**Score GUI**ゲームオブジェクトにドラッグ＆ドロップしてください。  
Make **Score.cs** and Drag & Drop **Score GUI** GameObject.  


![](images/game/12/drag_score_script.png)  


インスペクターの**Score GUIText**と**High Score GUIText**に
**Score**ゲームオブジェクトと**HighScore**ゲームオブジェクトを
それぞれドラッグ＆ドロップします。  
Drag & Drop **Score** GameObject and **HighScore** GameObject in **Score GUIText** and **High Score GUIText** on Inspector.


![](images/game/12/drag_score_and_highscore.png)  


これでスコアを表示する準備が出来ました。 次はスコアのポイントを追加していく処理を実装していきます。  
This work, prepare for displaying score. 
Processing a point of the score is being added will be implemented next.  

### When Enemy is defeated, Player gain point.  

エネミーを倒したらポイントを追加していきます。 そのために**Enemy.cs**にポイントを保持する変数を加えましょう。 
そして、OnTriggerEnter2Dメソッド内で爆発する時にスコアにポイントを追加する処理を追加します。  
When Enemy is defeated, Player gain point. The variable which hold a point is added in **Enemy.cs**. 
And when exploding by OnTriggerEnter2D method, add the processing which adds a point to the score.  


Enemy.cs

```cs
using UnityEngine;
using System.Collections;

public class Enemy : MonoBehaviour
{
	// Hit Point
	public int hp = 1;
	
	// Score Point
	public int point = 100;
	
	// Spaceship Component
	Spaceship spaceship;
	
	IEnumerator Start ()
	{
		
		// Acquire Spaceship Component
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
		
		// Acquire PlayerBullet Transform
		Transform playerBulletTransform = c.transform.parent;
		
		// Acquire Bullet Component
		Bullet bullet =  playerBulletTransform.GetComponent<Bullet>();
		
		// Reduce Hit Point
		hp = hp - bullet.power;
		
		// Delete Bullet
		Destroy(c.gameObject);
		
		// If HP is not more than 0, 
		if(hp <= 0 )
		{
			// Acquire score component and add point.
			FindObjectOfType<Score>().AddPoint(point);
			
			// Explosion
			spaceship.Explosion ();
			
			// Delete Enemy
			Destroy (gameObject);
			
		}else{
			
			spaceship.GetAnimator().SetTrigger("Damage");
			
		}
	}
}
```


それぞれのWaveプレハブ内にあるEnemyでポイントを調整します。HPが高いほど高得点にしたり、難易度によって得点を変化させてみましょう。  
Adjust a point of Enemy in the each Wave Prefabs. 
Changes the score by degree of difficulty. For example, when HP is high, gain expensive point.  


![](images/game/12/point_100.png)  


![](images/game/12/point_200.png)  


![](images/game/12/point_2000.png)  


ゲームを再生してみましょう。敵を倒すとスコアにポイントが加算され、ハイスコアを更新すれば右下のハイスコアがリアルタイムで更新されていきます。  
Play the game. When destroy Enemy, add a point and if break the high score, update high score in the lower right on real time.  


![](images/game/12/finish_2.png)  


### Preserve the high score.

最後にゲームオーバーの時にハイスコアを保存するようにします。 
Manager.csのGameOverメソッドに追記します。
In the last, preserve the high score in game over. 
Add a postscript GameOver method ind Manager.cs.  


Manager.cs

```cs
using UnityEngine;

public class Manager : MonoBehaviour
{
    // Player Prefabs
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
        // Preserve high score.
        FindObjectOfType<Score>().Save();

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



Making the 2d-shooting-game is finished.

### Finish part 12 

This part is finished. If you get stuck, Download below project file.

[Download file that project file in this part](project/game_12_ShootingGame.zip)