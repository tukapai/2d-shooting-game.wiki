Wave is only one at present. Wave type increase 5 and implement score.  


![](images/game/12/finish_1.png)


12.1　Make Wave
----------------------------------------

Wave increase 4 further. Improve copied Wave have made in part 07. 
If enemy arrangement of Wave don't make it same, it's no problem. 
Introduce 4 Wave an example.  

Download [Wave.unitypackage](project/Wave.unitypackage)  

### Wave 2

Can't shot, HP 4 and a large quantity.  

![](images/game/12/wave_2.png)  


### Wave 3

Can shot and HP 10  

![](images/game/12/wave_3.png)  


### Wave 4

Appearance right and left, can shot and HP 10.  

![](images/game/12/wave_4.png)  


### Wave 5

Scale is three times, can a large quantity bullet and HP 100.  

![](images/game/12/wave_5.png)  


When have made, click **Emitter** GameObject and Drag & Drop Waves of Inspector in order to add Wave.  

![](images/game/12/drag_emitter.png)  


Play the game. Enemy must be looped Wave -> Wave 2 -> Wave 3 -> Wave 4 -> Wave 5 -> Wave ... 
If you feel difficulty, adjust degree of difficulty by myself. 
Enemy HP, direction and move speed is able to adjust by GameObject in Enemy or ShotPosition.  

12.2　Implement score
------------------------------------------

Implement score as last element. 
Implement the present score get during a game and the best score.  

### Display score

Set "GUIText" in order to display score. 
Make **empty GameObject** and named **Score GUI**. 
Transform Position input **X 0 Y 0 Z 0**.

![](images/game/12/create_score_gameobject.png)  


Make one more **empty GameObject** and push **Add Component** button in Inspector, add **GUI Text**. 
To filter by input the name like "GUI...". 
Make GameObject with GUI Text component as a result.  

![](images/game/12/create_guitext.png)  


Make one more the same GameObject and child in **Score GUI**. 
Named **Score** and **HighScore**.  

![](images/game/12/rename.png)  


Set **Score** and **HighScore**. 
Input Transform **Position**, GUIText **Text**, **Anchor**, **Font**, **Font Size** with seeing figure 12.1, 12.2.  

![](images/game/12/score.png)  
fig12.1:  

![](images/game/12/highscore.png)  
fig12.2:  


When setting is right, display **0** the upper right and the lower right of a game view.   

![](images/game/12/correct_view.png)  
fig12.3:  

### Make spript

Make **Score.cs** file in **Scripts** directory.  

![](images/game/12/create_score_script.png)  


In order to preserve score, use `PlayPrefs` class.  

### PlayerPrefs

`PlayPrefs` class is the class to preserve the data I'd like to preserve by a game. 
For example, game progress and volume of sound, high score, ranking, etc is able to implement by keeping data. 
Please refer document [PlayerPrefs](http://docs.unity3d.com/ScriptReference/PlayerPrefs.html) for more information.  

Score.cs

```cs
using UnityEngine;

public class Score : MonoBehaviour
{
    // Display score GUIText.
    public GUIText scoreGUIText;

    // Display High score GUIText.
    public GUIText highScoreGUIText;

    // Score.
    private int score;

    // High score.
    private int highScore;

    // Key in order to preserve PlayerPrefs.
    private string highScoreKey = "highScore";

    void Start ()
    {
        Initialize ();
    }

    void Update ()
    {
        // If Score larger than High score,
        if (highScore < score) {
            highScore = score;
        }

        // Display Score and High score.
        scoreGUIText.text = score.ToString ();
        highScoreGUIText.text = "HighScore : " + highScore.ToString ();
    }

    // Restore Score before playing the game.
    private void Initialize ()
    {
        // Restore Score to 0.
        score = 0;

        // Acquire High Score. If don't preserve, acquire 0.
        highScore = PlayerPrefs.GetInt (highScoreKey, 0);
    }

    // Add point.
    public void AddPoint (int point)
    {
        score = score + point;
    }

    // Preserve High score.
    public void Save ()
    {
        // Preserve High score.
        PlayerPrefs.SetInt (highScoreKey, highScore);
        PlayerPrefs.Save ();

        // Restore before playing the game.
        Initialize ();
    }
}
```



Make **Score.cs** and Drag & Drop **Score GUI** GameObject.  


![](images/game/12/drag_score_script.png)  


Drag & Drop **Score** GameObject and **HighScore** GameObject in **Score GUIText** and **High Score GUIText** on Inspector.


![](images/game/12/drag_score_and_highscore.png)  



This work, prepare for displaying score. 
Processing a point of the score is being added will be implemented next.  

### When Enemy is defeated, Player gain point.  

When Enemy is defeated, Player gain point. The variable which hold a point is added in **Enemy.cs**. 
And when exploding by OnTriggerEnter2D method, add the processing which adds a point to the score.  


Enemy.cs

```cs
using UnityEngine;
using System.Collections;

public class Enemy : MonoBehaviour
{
	// Hit Point.
	public int hp = 1;
	
	// Score Point.
	public int point = 100;
	
	// Spaceship Component.
	Spaceship spaceship;
	
	IEnumerator Start ()
	{
		
		// Acquire Spaceship Component.
		spaceship = GetComponent<Spaceship> ();
		
		// Enemy move to the minus direction of a Y axis of a local coordinate.
		Move (transform.up * -1);
		
		// If canShot is false, coroutine finish.
		if (spaceship.canShot == false) {
			yield break;
		}
		
		while (true) {
			
			// Acquire all child elements.
			for (int i = 0; i < transform.childCount; i++) {
				
				Transform shotPosition = transform.GetChild (i);
				
				// Bullet shoot ShotPosition as a location and angle.
				spaceship.Shot (shotPosition);
			}
			
			// Wait for input shotDelay.
			yield return new WaitForSeconds (spaceship.shotDelay);
		}
	}
	
	// Move Enemy.
	public void Move (Vector2 direction)
	{
		GetComponent<Rigidbody2D>().velocity = direction * spaceship.speed;
	}
	
	void OnTriggerEnter2D (Collider2D c)
	{
		// Acquire layer name.
		string layerName = LayerMask.LayerToName (c.gameObject.layer);
		
		// When layer name isn't Bullet (Player), do nothing.
		if (layerName != "Bullet (Player)") return;
		
		// Acquire PlayerBullet Transform.
		Transform playerBulletTransform = c.transform.parent;
		
		// Acquire Bullet Component.
		Bullet bullet =  playerBulletTransform.GetComponent<Bullet>();
		
		// Reduce Hit Point.
		hp = hp - bullet.power;
		
		// Delete bullet.
		Destroy(c.gameObject);
		
		// If HP is not more than 0, 
		if(hp <= 0 )
		{
			// Acquire score component and add point.
			FindObjectOfType<Score>().AddPoint(point);
			
			// Explosion.
			spaceship.Explosion ();
			
			// Delete Enemy.
			Destroy (gameObject);
			
		}else{
			
			spaceship.GetAnimator().SetTrigger("Damage");
			
		}
	}
}
```


Adjust a point of Enemy in the each Wave Prefabs. 
Changes the score by degree of difficulty. For example, when HP is high, gain expensive point.  


![](images/game/12/point_100.png)  


![](images/game/12/point_200.png)  


![](images/game/12/point_2000.png)  


Play the game. When destroy Enemy, add a point and if break the high score, update high score in the lower right on real time.  


![](images/game/12/finish_2.png)  


### Preserve the high score.

In the last, preserve the high score in game over. 
Add a postscript GameOver method ind Manager.cs.  


Manager.cs

```cs
using UnityEngine;

public class Manager : MonoBehaviour
{
    // Player Prefabs.
    public GameObject player;

    // Title.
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