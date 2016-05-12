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

スクリプトの実行順によっては、 
Manager.cs で参照するはずの title を取得する前に 
Emitter.cs などで title にアクセスしようとしてしまいます。
この時に NullReferenceException が発生してしまうかもしれません。
この解決方法としてスクリプトの実行順を管理する「Script Execution Order」を利用します。  
Depending on the order of the script, before acquire title which should refer in Manager.cs, Emitter.cs try to access title.
This time, NullReferenceException is executed. 
This problem is solved to use "Script Execution Order" in order to manager order of the script.

メニューの **Edit -> Project Settings -> Script Execution Order** を選択することで MonoManager がインスペクターに表示されます。
元々スクリプトの実行順は保証されているわけではなく、ユーザーは実行順を把握することは出来ません。
その状態が「Default Time」と表記されている部分です。  
When select **Edit -> Project Settings -> Script Execution Order** in menu bar, display MonoManager in Inspector. 
The user can't grasp the execution order of the script. 
It states is "Default Time".  

MonoManagerでは「Default Time」から特定のスクリプトを抜き出して実行タイミングを指定することが出来ます。  
Enable to pick a specific script from "Default Time" and designate at the timing of execution in MonoManager.  

「＋」ボタンを押して Manager を選択してみましょう。  
Press "+" button and select "Manager".  

![](images/game/10/monomanager_setup1.png)  

すると、Managerの実行タイミングを表すフィールドが追加されるので、そのフィールドを摘んで「Default Time」の上に移動させます。  
Add field that the field which shows at the timing of execution of Manager, so drag&drop this field and move "Default Time".  

![](images/game/10/monomanager_setup2.png)  

これで全スクリプトで一番最初に実行されるのは Manager.cs となりました。  　　
It was Manager.cs to be execute first most by all scripts.  

### Set Player Prefab in Manager


![](images/game/10/set_player_prefab.png)  


10.3　Invoke Manager in other script.
----------------------------------------------------------------------

Fix Player.cs  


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
		
		// Move right and left
		float y = Input.GetAxisRaw ("Vertical");
		
		// Seek moving angle
		Vector2 direction = new Vector2 (x, y).normalized;
		
		// Restrict moving
		Move (direction);
		
	}
	
	// Move Player
	void Move (Vector2 direction)
	{
		// Acquire world coordinate in the bottom left of the screen from Viewport
		Vector2 min = Camera.main.ViewportToWorldPoint(new Vector2(0, 0));
		
		// Acquire world coordinate in the bottom left of the screen from Viewport
		Vector2 max = Camera.main.ViewportToWorldPoint(new Vector2(1, 1));
		
		// Acquire Player coordinate
		Vector2 pos = transform.position;
		
		// Add amount of movement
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
		
		// If layer name is "Bullet (Enemy)", delete bullet.
		if( layerName == "Bullet (Enemy)")
		{
			// Delete bullet
			Destroy(c.gameObject);
		}
		
		// If layer name is "Bullet (Enemy)" or "Enemy", explode Player.
		if( layerName == "Bullet (Enemy)" || layerName == "Enemy")
		{
			// Reference Manager component in Scene and acquire, invoke GameOver method.
			FindObjectOfType<Manager>().GameOver();
			
			// Explode
			spaceship.Explosion();
			
			// Delete Player
			Destroy (gameObject);
		}
	}
}
```



Fix Emitter.cs.



Emitter.cs

```cs
using UnityEngine;
using System.Collections;

public class Emitter : MonoBehaviour
{
    // Store Wave Prefab
    public GameObject[] waves;

    // Current Wave
    private int currentWave;

    // Manager component
    private Manager manager;

    IEnumerator Start ()
    {

        // If Wave don't exist, coroutine finish.
        if (waves.Length == 0) {
            yield break;
        }

        // Seek Manager component in the Scene and acquire.
        manager = FindObjectOfType<Manager>();

        while (true) {

            // During title displaying stands by.
            while(manager.IsPlaying() == false) {
                yield return new WaitForEndOfFrame ();
            }

            // Make Wave
            GameObject g = (GameObject)Instantiate (waves [currentWave], transform.position, Quaternion.identity);

            // Wait for all Enemy child elements is deleted.
            g.transform.parent = transform;

            // Wait until all Enemy in child elements is deleted.
            while (g.transform.childCount != 0) {
                yield return new WaitForEndOfFrame ();
            }

            // Delete Wave
            Destroy (g);

            // When Wave stored have executed all, currentWave makes 0.（Initialize -> loop）
            if (waves.Length <= ++currentWave) {
                currentWave = 0;
            }

        }
    }
}
```


さて、ゲームを再生してみてください。タイトル表示中はプレイヤーも敵も出てませんか？Xキーを押すとゲームが開始されますか？  
Play the game. When during display title, appear Player or Enemy. 
If press X key, game could start.  

### Finish part 10

This part is finished. If you get stuck, Download below project file and next part.  

[Download file that project file in this part](project/game_10_ShootingGame.zip)  