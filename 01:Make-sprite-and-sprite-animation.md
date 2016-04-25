

### **Sprite**
スプライトは2Dゲームで登場するキャラクターやアイテムなどの2Dのグラフィックスオブジェクトことを指します。 詳しくはドキュメントのSprite、SpriteRendererを御覧ください。  
Sprite is 2D graphic object on 2D game, for example character, item, etc.  
Please refer document [Sprite](http://docs.unity3d.com/ja/current/ScriptReference/Sprite.html), [SpriteRenderer](http://docs.unity3d.com/Manual/class-SpriteRenderer.html) for more information.  

1.1　Sprite Editorで1枚のテクスチャから複数のスプライトを作成する
1.1　Make multiple sprite from single texture using Sprite Editor.
----------------------------------------------------------------------------------------------------------------
プロジェクトビューでSprites/SpaceshipフォルダにあるSpaceshipを選択してください。  
Select "Spaceship" into Sprites/Spaceship.  


![マウスカーソルでテクスチャのSpaceshipを選択した状態。](images/game/01/selected_texture.png)  
fig1.1: Selecting "Spaceship" texture. マウスカーソルでテクスチャのSpaceshipを選択した状態。  

### Confirm Texture Import Setting

2Dモード時にテクスチャをインポートしていれば既にSprite（スプライト）としてインポートされているはずです。 もしTexture TypeがTexture（テクスチャ）になっている場合は図1.2のようにSpriteへ変更してApplyボタンを押しましょう。  
"Spaceship" texture import at 2D mode, already should import as Sprite. If **TextureType** is Texture, push **"Apply"** button and change Sprite like fig.1.2.  


![](images/game/01/tis.png)  
fig1.2:  

1つのTextureに複数のSpriteがある場合はTexture Import SettingsのSprite ModeをMultipleに、Pixels Per Unitsを50に変更します。  
When single Texture contain multiple Sprite in Texture Import Settings, **Sprite Mode** change **Multiple** and **Pixels Per Units** change **50**.  

![](images/game/01/sprite_multiple.png)  
fig1.3:  


### Pixels Per Units

Unityでは長さの単位をUnitと表します。更に細かく言えば1ユニットは1メートルです。 「Pixels Per Units」はピクセルとユニットの関係性を表すものです。  
Length unit call **unit** in Unity. Speaking more, convert 1 unit to 1 meter."Pixels Per Units" is relationship of pixel and unit.  
#### When Pixel Per Unit is 1

1ピクセルの大きさが1ユニットと同じになります。  
The same size 1 pixel as 1 unit.  

![](images/game/01/1pixel_unit.png)

#### Pixels Per Units is 100

100ピクセルの大きさが1ユニットと同じになります。  
The same size 100 pixel as 1 unit.  

![](images/game/01/100pixel_unit.png)

Texture Import Settingsの「SpriteEditor」ボタンを押してSpriteEditorを開いてみましょう。  
In Texture Import Settings, push **"SpriteEditor"** button and open SpriteEditor.  

![](images/game/01/sprite_editor.png)  
fig1.4:  


### **"SpriteEditor"**
スプライトはひとつのグラフィック要素しか含まない場合もありますが、複数のグラフィックをひとつのテクスチャに含めたほうが効率が良いです。そこで、スプライトエディターで複数のスプライトを作成します。 詳しくはドキュメントの[SpriteEditor](http://docs.unity3d.com/ja/current/Manual/SpriteEditor.html)を御覧ください。  
Sometimes a sprite texture contains just a single graphic element but it is often more convenient to combine several related graphics together into a single image. For example, the image could contain component parts of a single character, as with a car whose wheels move independently of the body. Unity makes it easy to extract elements from a composite image by providing a Sprite Editor for the purpose.Please refer document [SpriteEditor](http://docs.unity3d.com/Manual/SpriteEditor.html) for more infomation.  


### Separate Grid By Cell Size

テクスチャから複数のスプライトを作成します。左上のSlice（スライス）をクリックしてください。 TypeをAutomatic（オートマチック）からGrid By Cell Sizeに変更します。  
Multiple sprite edit for texture. Click **"Slice"** button on upper left. Change Type Automatic to Grid By Cell Size.  

![](images/game/01/automatic_to_grid.png)  
fig1.5:  

Pixel SizeをX 48 Y 48に変更します。
**Pixel Size** input **X 48 Y 48**.

![](images/game/01/pixel_size_48.png)  
fig1.6:  

Sliceボタンを押してテクスチャに枠線が付いたことを確認しApplyボタンを押して反映します。  
Push **"Slice"** button and confirm to add glid-line in texture, and reflection by push **"Apply"** button.  

![](images/game/01/sprite_editor_apply.png)  
fig1.7:

Project Viewで図1.8のようになっていればOKです。  
When it's figure 1.8 like as Project View, it's OK.  

![](images/game/01/sprite_spaceship_prjectview.png)  
fig1.8:  

1.2　自機（Player）のアニメーション  
1.2　Animation of Player
------------------------------------------------------------------------

図1.9のようなアニメーションをUnity上で作成します。  
Make Animation as figure1.9 on Unity.  


![GIFファイルです](images/game/01/player_gif.gif)  
fig1.9: Player Animation(gif)

### Make file Animation Controller and Animation Clip.

複数のSpriteをScene View（シーンビュー）にDrag & Drop（ドラッグ アンド ドロップ）すると自動でAnimatorControllerとAnimationClipファイルが作られます。 今回はSpaceship_0からSpaceship_3までの4つを選択し、シーンビューにドラッグ&ドロップしましょう。  
Make AnimatorController and AnimationClip automation when Drag and Drop multiple sprite in Scene View. Drag and Drop in Scene view from **Spaceship_0** to **Spaceship_3**.  

![](images/game/01/drag_sprites_player.png)  
fig1.10:  

するとAnimationClipファイルと対応するAnimationControllerファイルがSpaceshipのフォルダに作成されます。 AnimationControllerファイルの名前をPlayerに、AnimationClipのファイルの名前をNormalに変更して、 Animations/PlayerフォルダにDrag & Dropして移動しましょう。  
Sprites/Spaceship, then AnimationController file which corresponds to Animation Clip file is made. File name change `Player` and AnimationClip file name change `Normal`, Drag & Drop into `Animations/Player` each other.  

![SpaceshipのフォルダにAnimation ClipとAnimationControllerが作成される](images/game/01/animation_created_at_folder.png)  
fig1.11: `Sprites/Spaceship` animation Clip file and AnimationController file is made.  

ゲームオブジェクトとAnimationControllerそれぞれのSpaceship_0の名前をPlayerに変更します。  
The name of `Spaceship_0` of each of GameObject and AnimationController is changed to `Player`.  

![](images/game/01/player_name.png)  
fig1.12:  


![](images/game/01/player_animation_name.png)  
fig1.13:  


### Change name of GameObject

ゲームオブジェクトの名前を変更するには2通りの方法があります。  
There are 2 ways to change the name of GameObject.  

1.インスペクター上で名前を変更する  
ゲームオブジェクトを選択するとインスペクターに様々な情報が表示されます。インスペクターの上部に名前が編集可能な状態で表示されているので変更した後、Enterで名前の更新を行います。  
1.Change the name on the inspector.  
When select GameObject, Inspector show various information. GameObject name is shown at the top of the inspector is able to edit, edit and push Enter.  

![](images/game/01/rename_1.png)  
fig1.14:  

2. ヒエラルキー上で名前を変更する  
ヒエラルキー上でゲームオブジェクトを選択し、Enterを押すと名前の編集モードになります。名前を変更した後、Enterで名前の更新を行います。  
2.Change the name on the Hierarchy.  
Select GameObject on Heirarchy and push Enter, the name is able to edit. Edit and push Enter.  

![](images/game/01/rename_2.png)  
fig1.15:  


さて、もう既にスプライトアニメーションは完成しています。 プレイボタンを押してゲームを再生してみましょう。  
By now, Sprites Animation is completed. Push Play button and play game.  

1.3　Animation of Enemy
-------------------------------------------------------------------


Animation make as figure 1.16 on Unity.  


![GIFファイルです](images/game/01/enemy_gif.gif)  
fig1.16: Player Animation(gif)  

同じようにSpaceship_4からSpaceship_7までの4つを選択し、シーンビューにドラッグ&ドロップしてAnimatorControllerとAnimationClipファイルを作成してください。  
Drag and Drop in Scene view from **Spaceship_4** to **Spaceship_7**, make AnimatorController and AnimationClip in Scene View.  

![](images/game/01/drag_sprites_enemy.png)  
fig1.17:  


Named **Enemy**.


![](images/game/01/enemy_name.png)  
fig1.18:  



![](images/game/01/enemy_animation_name.png)  
fig1.19:  


1.4　Make Bullet
------------------------------------

BulletのSprite ModeをMultipleにしてSprite Editorを開きましょう。 TypeはGrid By Cell SizeでPixel SizeをX 16 Y 16とします。  
Change Sprite Mode of `Bullet` Multiple, open Sprite Editor. Type change **Grid By Cell Size** and Pixel Size input **X 16 Y 16**.  

![](images/game/01/sprite_bullet.png)  
fig1.20:  

スライスしたらApplyボタンを押しましょう。 また、Pixels Per Unitsを100に変更します。（弾のスケールを小さくします）  
Slice and push **"Apply"** button. Besides **Pixels Per Units change 100** (Bullet scale make small).  

1.5　Animation of Explosion
------------------------------------------------


We will be make below Animation  


![GIFファイルです](images/game/01/explosion_gif.gif)  
fig1.21: Animation of Explosion(gif)  

ExplosionのSprite ModeをMultipleにしてSprite Editorを開きましょう。TypeはGrid By Cell SizeでPixel SizeをX 80 Y 80とします。スライスしたらApplyボタンを押しましょう。  
Change Sprite Mode of Explosion Multiple and open Sprite Editor. Type change **Grid By Cell Size** and Pixel Size input **X 80 Y 80**. Push **"Slice"** button and confirm to add glid-line in texture, push **"Apply"** button.  

![](images/game/01/sprite_explosion.png)  
fig1.22:  

同じようにExplosion_0からExplosion_10までの11つを選択し、シーンビューにドラッグ&ドロップしてAnimatorControllerとAnimationClipファイルを作成してください。アニメーション名はExplodeにします。  
Drag and Drop in Scene view from **Explosion_0** to **Explosion_10**, make AnimatorController and AnimationClip in Scene View. Animation named `Explode`.  

![](images/game/01/drag_sprites_explosion.png)  
fig1.23:  


![](images/game/01/explosion_animation_name.png)  
fig1.24:  


### Make Prefab

今まで作成した「Player」、「Enemy」、「Explosion」をPrefabファイルとして保存します。 Prefabsフォルダを作成し、フォルダに向けてゲームオブジェクトを１つずつドラッグ＆ドロップします。  
Made **"Player"**, **"Enemy"**, **"Explosion"** in Hierarchy, preserve as **Prefab** directory. Make `Prefabs` directory and Drag and Drop **one by one**.  

![](images/game/01/create_prefabs.png)  
fig1.25:  

3つともPrefabにしたらシーン上にあるゲームオブジェクトは削除しましょう。 ゲームオブジェクトの上で右クリックをしてメニューを表示します。Deleteを選択してください。  
When make Prefab about 3 GameObject, delete GameObject on Scene. Right-click on GameObject and select **Delete**.  


![](images/game/01/delete_menu.png)  


![](images/game/01/delete_gameobject.png)  


### What is prefab?


![](images/game/01/prefab.jpg)  
fig1.26:  

Please refer document [Prefabs](http://docs.unity3d.com/Manual/Prefabs.html) for more infomation.  


### Finish part 01

This part is finished. If you get stuck, Download below project file and next part.

[Download file that project file in this part](project/game_01_ShootingGame.zip)