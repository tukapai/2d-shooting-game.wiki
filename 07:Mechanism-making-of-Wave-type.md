![](images/game/07/wave.png)  

Last time, by background make and scroll, to become like the game. 
This part, more contents of the game will make. 
This tutorial is wave type shooting game.  

7.1　Make wave
--------------------------------------

Empty GameObjet make and named **Wave**. Wave position is **(0, 0, 0)**. 
Next 3 Enemy make child elements and line Enemy up like figure7.1.  


![](images/game/07/create_wave.png)  
fig7.1:  

Make Wave Prefab and GameObject delete.  

7.2　Make **Emitter** to invoke Wave
----------------------------------------------------------------------------

Make Wave prefab from script. 
First make **Emitter.cs** in script directory.


Emitter.cs

```cs
using UnityEngine;
using System.Collections;

public class Emitter : MonoBehaviour
{
    // Store Wave Prefab.
    public GameObject[] waves;

    // Current Wave.
    private int currentWave;

    IEnumerator Start ()
    {

        // If Wave don't exist, coroutine finish.
        if (waves.Length == 0) {
            yield break;
        }

        while (true) {

            // Make Wave.
            GameObject wave = (GameObject)Instantiate (waves [currentWave], transform.position, Quaternion.identity);

            // Wave make Emitter to Child elements.
            wave.transform.parent = transform;

            // Wait for all Enemy child elements is deleted .
            while (wave.transform.childCount != 0) {
                yield return new WaitForEndOfFrame ();
            }

            // Delete Wave.
            Destroy (wave);

            // When Wave stored have executed all, currentWave makes 0.（Initialize -> loop）.
            if (waves.Length <= ++currentWave) {
                currentWave = 0;
            }

        }
    }
}
```


Make empty GameObject and named **Emitter**. 
Position GameObject is **X 0 Y 3.5 Z 0**. 
Emitter.cs attach to Emitter GameObject and Wave Prefab store like figure7.2.  


![](images/game/07/emitter_inspector.png)  
fig7.2:  


Play the game in this state. 
When Enemy overthrow or go pass, Wave appears once again.  


![弾が多く敵を倒せない場合はWaveプレハブにあるEnemyのCanShotのチェックを外そう](images/game/07/play.png)  
fig7.3: If you can't overthrow Enemy too many bullet, ckeck remove of canShot in Wava Prefab in Enemy.  


### Finish part 07

This part is finished. If you get stuck, Download below project file and next part.

[Download file that project file in this part](project/game_07_ShootingGame.zip)