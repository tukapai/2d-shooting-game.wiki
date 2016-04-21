

![](images/game/07/wave.png)



前章では、背景を作りスクロールさせたことにより、よりゲームらしくなってきました。この章では、さらにゲームの中身を作っていきます。今回のチュートリアルはWave型のシューティングゲームです。
Last time, by background make and scroll, to become like the game.
This part, more contents of the game will make.
This tutorial is wave type shooting game.

7.1　Make wave
--------------------------------------

空のGameObjectを作成し、名前を**Wave**としてください。Waveの**位置は（0,0,0）**とします。
次に３つのEnemyを子要素として図7.1のように並べます。
Empty GameObjet make and named **Wave**. Wave position is **(0, 0, 0)**.
Next 3 Enemy make child elements and line Enemy up like figure7.1.


![](images/game/07/create_wave.png)
<br/>fig7.1:



最後にプレハブにして、ゲームオブジェクトの方は削除しましょう。
Wave make Prefab and GameObject delete.

7.2　Make **Emitter** to invoke Wave
----------------------------------------------------------------------------

Waveプレハブをスクリプトから作成します。
まず、**Emitter.cs**をScriptsフォルダの中に作成します。
Wave prefab make from script.
First, in script directory, **Emitter.cs** make.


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

    IEnumerator Start ()
    {

        // If Wave don't exist, coroutine finish
        if (waves.Length == 0) {
            yield break;
        }

        while (true) {

            // Make Wave
            GameObject wave = (GameObject)Instantiate (waves [currentWave], transform.position, Quaternion.identity);

            // WaveをEmitterの子要素にするWave make Emitter to child elements 
            wave.transform.parent = transform;

            // Wait for all Enemy child elements is deleted 
            while (wave.transform.childCount != 0) {
                yield return new WaitForEndOfFrame ();
            }

            // Delete Wave
            Destroy (wave);

            // 格納されているWaveを全て実行したらcurrentWaveを0にする（最初から -> ループ）When Wave stored have executed all, currentWave makes 0.（Initialize -> loop）
            if (waves.Length <= ++currentWave) {
                currentWave = 0;
            }

        }
    }
}
```



次に空のゲームオブジェクトを作成し、名前を**Emitter**としてください。ゲームオブジェクトの**位置はX
0 Y 3.5 Z 0**とします。
EmitterゲームオブジェクトにEmitter.csをアタッチし、Waveプレハブを図7.2のように格納します。
Emitter.cs attach to Emitter GameObject and Wave Prefab store like figure7.2.
Position GameObject is **X 0 Y 3.5 Z 0**.

![](images/game/07/emitter_inspector.png)
<br/>fig7.2:



この状態でゲームを再生してみてください。
敵を倒したり通り過ぎて行くと再度Waveが登場します。
Play back the game in this condition.
When Enemy overthrow or go pass, Wave appears once again.


![弾が多く敵を倒せない場合はWaveプレハブにあるEnemyのCanShotのチェックを外そう](images/game/07/play.png)
<br/>図7.3: If you can't overthrow Enemy too many bullet, ckeck remove of canShot in Wava Prefab in Enemy.
弾が多く敵を倒せない場合はWaveプレハブにあるEnemyのCanShotのチェックを外そう



### Finish part 07

This part is finished. If you get stuck, Download below project file and next part.

[Download file that project file in this part](project/game_07_ShootingGame.zip)
