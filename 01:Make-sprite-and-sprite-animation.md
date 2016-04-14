

### **Sprite**

Sprite is 2D graphic object on 2D game, for example character, item, etc.
Please refer document [Sprite](http://docs.unity3d.com/ja/current/ScriptReference/Sprite.html)、[SpriteRenderer](http://docs.unity3d.com/ja/current/Components/class-SpriteRenderer.html) for more information.


1.1　Make multi sprite from single texture using Sprite Editor.
----------------------------------------------------------------------------------------------------------------

Select "Spaceship" into Sprites/Spaceship.


![マウスカーソルでテクスチャのSpaceshipを選択した状態。](images/game/01/selected_texture.png)
<br/>図1.1: Selecting "Spaceship" texture.

### Confirm Texture Import Setting


"Spaceship" texture import at 2D mode, already should import as Sprite.
If **TextureType** is Texture,  change Sprite after **Apply** button like fig.1.2.


![](images/game/01/tis.png)
<br/>fig1.2:


If single Texture contain multi Sprite in Texture Import Settings, **Sprite Mode** change **Multiple**, and **Pixels Per Units** change **50**.

![](images/game/01/sprite_multiple.png)
<br/>fig1.3:


### Pixels Per Units

Length unit we call **unit**. Speaking more, 1 unit convent 1 meter.
"Pixels Per Units" is relationship of pixel and unit.
#### Pixel Per Unit is 1

The same size 1 pixel as 1 unit.

![](images/game/01/1pixel_unit.png)

#### Pixels Per Units is 100

The same size 100 pixel as 1 unit.

![](images/game/01/100pixel_unit.png)


In Texture Import Settings, push **"SpriteEditor"** button and open SpriteEditor.

![](images/game/01/sprite_editor.png)
<br/>fig1.4:


### **"SpriteEditor"**
Sometimes a sprite texture contains just a single graphic element but it is often more convenient to combine several related graphics together into a single image. For example, the image could contain component parts of a single character, as with a car whose wheels move independently of the body. Unity makes it easy to extract elements from a composite image by providing a Sprite Editor for the purpose.
Please refer document [SpriteEditor](http://docs.unity3d.com/ja/current/Manual/SpriteEditor.html) for more infomation.


### Separate Grid By Cell Size

Multi sprite edit for texture. Click to Slice button on upper left. Type change Automatic to Grid By Cell Size.

![](images/game/01/automatic_to_grid.png)
<br/>fig1.5:

**Pixel Size** input **X 48 Y 48**.

![](images/game/01/pixel_size_48.png)
<br/>fig1.6:

Push **Slice** button and confirm to add glid-line in texture, and reflection by push **Apply** button.

![](images/game/01/sprite_editor_apply.png)
<br/>fig1.7:

When it's figure 1.8 as Project View, it's OK.

![](images/game/01/sprite_spaceship_prjectview.png)
<br/>fig1.8:

1.2　Animation of Player
------------------------------------------------------------------------

<br/>Animation make as figure 1.9 on Unity.


![GIFファイルです](images/game/01/player_gif.gif)
<br/>fig1.9:Animation of Player(gif)

### Make file Animation Controller and Animation Clip.

AnimatorController and AnimationClip make automation by multi sprite in Scene View, Drag and Drop.
Please Drag and Drop in Scene view from **Spaceship_0** to **Spaceship_3**.

![](images/game/01/drag_sprites_player.png)
<br/>fig1.10:

Sprites/Spaceship then AnimationController file which corresponds to Animation Clip file is made.
File name change `Player`, Animation Clip file name change `Normal`, Drag & Drop into `Animations/Player`.

![SpaceshipのフォルダにAnimation ClipとAnimationControllerが作成される](images/game/01/animation_created_at_folder.png)
<br/>fig1.11: `Sprites/Spaceship` animation Clip file and AnimationController file is made.

The name of `Spaceship_0` of each of GameObject and AnimationController is changed to `Player`.

![](images/game/01/player_name.png)
<br/>fig1.12:


![](images/game/01/player_animation_name.png)
<br/>fig1.13:


### Change name of GameObject

There are 2 ways to change the name of GameObject.
</br>1\.Change the name on the inspector.
Inspector show various infomation when select GameObject. GameObject name is shown at the top of the inspector is able to edit, edit and push Enter.

![](images/game/01/rename_1.png)
<br/>fig1.14:


2\.Change the name on the Hierarchy.
Select GameObject on Heirarchy and push Enter, the name is able to edit. Edit and push Enter.

![](images/game/01/rename_2.png)
<br/>fig1.15:



By now, Sprites Animation is completed. Push Play button and play game gack.

1.3　Animation of Enemy
-------------------------------------------------------------------

<br/>Animation make as figure 1.16 on Unity.


![GIFファイルです](images/game/01/enemy_gif.gif)
<br/>fig1.16:Animation of Player(gif)


Drag and Drop in Scene view from **Spaceship\_4** to **Spaceship\_7**, AnimatorController and AnimationClip make in Scene View.

![](images/game/01/drag_sprites_enemy.png)
<br/>fig1.17:


Named **Enemy**.


![](images/game/01/enemy_name.png)
<br/>fig1.18:



![](images/game/01/enemy_animation_name.png)
<br/>fig1.19:


1.4　Make Bullet
------------------------------------

Sprite Mode of `Bullet` change Multiple, open Sprite Editor.
Type is Grid By Cell Size and Pixel Size input **X 16 Y 16**.

![](images/game/01/sprite_bullet.png)
<br/>fig1.20:


Slice and push **Apply** button. Beside Pixels Per Units change 100 (Bullet scale is small).

1.5　Animation of Explosion
------------------------------------------------

We will be make below Animation


![GIFファイルです](images/game/01/explosion_gif.gif)
<br/>fig1.21: Animation of Explosion(gif) 

Open Editor. Type change Grid By Cell Size and Pixel Size input **X 80 Y 80**.
Push Slice button and confirm to add glid-line in texture, and reflection by push **Apply** button.

![](images/game/01/sprite_explosion.png)
<br/>fig1.22:


Drag and Drop in Scene view from **Explosion\_0** to** to **Explosion\_10**, AnimatorController and AnimationClip make in Scene View. Named `Explode`.

![](images/game/01/drag_sprites_explosion.png)
<br/>fig1.23:



![](images/game/01/explosion_animation_name.png)
<br/>fig1.24:


### Make Prefab

Made **"Player"**, **"Enemy"**, **"Explosion"** in Hierarchy, preserve as **Prefab** file. Make `Prefabs` directory and Drag and Drop **one by one**.

![](images/game/01/create_prefabs.png)
<br/>fig1.25:


GameObject on Scene which became Prefab delete. Click the right button on GameObject and select **Delete**.


![](images/game/01/delete_menu.png)



![](images/game/01/delete_gameobject.png)




### What is prefab?


![](images/game/01/prefab.jpg)
<br/>fig1.26:

Please refer document [Prefabs](http://docs.unity3d.com/ja/current/Manual/Prefabs.html) for more infomation.


### Finish part 01

This part is finished. If you get stuck, Download below project file and next part.

[Download file that project file in this part](project/game_01_ShootingGame.zip)