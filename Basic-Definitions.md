# What's Going On When the Game's Executing the CSV Code?

Basically, the game does the following, except for some of the definitions:  

1. Grabs the image declared in `#IMAGE`;  
2. Cut out the field declared in `#SRC_XXX`;  
3. Parse the image into the game as `#DST_XXX` declared.  

**The block would not work if you haven't written the same type of `#SRC_XXX` and `#DST_XXX`.**   

You can write other definitions if you have spaces for them, but only the same types of the `SRC` and `DST` would be considered as a usable pair, and the first `DST` would be used if there are multiple `DST`s of the same type.  

There are several definitions of skins in LR2, but `#SRC_IMAGE` and `#DST_IMAGE` will be covered first in this wiki, as they are the most commonly used. `#IMAGE` definition will also be covered, as this serves for file references.  
`#SRC_IMAGE` definitions have many parts in common with other `SRC` definitions, and as for `DST` definitions, they are all unified, so understanding them thoroughly will make things easier later on.  

Lines starting with `/` are all being identified as comments. If there's a `/` inside a line of code, the rest of the line after `/` will be treated as comments as well.  
Retaining the comments is highly recommended after completing the skin for further revisions and modifications.

## #IMAGE

`#IMAGE` is the definition for specifying files used for the skin. You can define 100 `#IMAGE`s at max.  
Images declared with `#IMAGE` will be automatically numbered from `0,1,2...` by the game itself, and can be used as the `gr` value used in `SRC`s. 

Writing a number after declaring a `#IMAGE` line is recommended to keep track of the numbering, so that you won't lose count.  

We'll use these images and declarations for examples in the following explanations.  

<img width="257" height="129" alt="image" src="https://github.com/user-attachments/assets/77493ce7-00f0-412e-ad43-f94dd2e6ab48" />

<img width="97" height="56" alt="image" src="https://github.com/user-attachments/assets/6212c625-d264-4952-9b32-52e77391b839" />|<img width="165" height="56" alt="image" src="https://github.com/user-attachments/assets/23845710-29c7-4b05-ba02-ada39267fcfb" />|<img width="51" height="56" alt="image" src="https://github.com/user-attachments/assets/0569061f-bcff-4d69-a079-ed4398bd91ef" />|<img width="70" height="56" alt="image" src="https://github.com/user-attachments/assets/65eab0a6-7bec-432c-a799-aa70c2866eee" />|<img width="68" height="61" alt="image" src="https://github.com/user-attachments/assets/f09b8f34-234d-4d16-9628-5915d6693f3b" />|<img width="60" height="56" alt="image" src="https://github.com/user-attachments/assets/628aa5b2-8b49-4784-850c-a6d48540ba85" />
-- | -- | -- | -- | -- | --
image.png | number.png | slider.png | bargraph.png | button.png | onmouse.png

And now, these images will be usable within the skin as declared by `#IMAGE`.

> ### Examples for "gr" values
> The `gr` value for the second image, which is `number.png`, should be `1`,  
> <img width="258" height="31" alt="image" src="https://github.com/user-attachments/assets/5eb1265b-ce99-4c0a-8386-a0c56c17e047" />  
>
> and the fifth image, which is `button.png`, should be `4`.  
> <img width="258" height="31" alt="image" src="https://github.com/user-attachments/assets/fde00fa9-91bb-49a9-951f-0718d82186a8" />

Use **relative paths** for images—reference to the existing skins for writing file paths.
This applies to all elements your LR2Skin uses, excluding the LR2Font file, which uses relative paths from the **LR2Font** file.
Usually, all skins utilise the `LR2files/Theme` folder, but you can specify the files and folders anywhere you want.

### Declaration of CONTINUE on #IMAGE definitions

The file with the same image number will be loaded from 1 scene before if `CONTINUE` is written in the file path after the `#IMAGE`.
<img width="257" height="17" alt="image" src="https://github.com/user-attachments/assets/59f87b60-4988-4491-a3eb-b5d3896e9ad9" />

## #SRC_IMAGE

We'll cut out the "TEST" text inside the `image.png` for explanation.

<img width="897" height="33" alt="image" src="https://github.com/user-attachments/assets/3a7824ee-aa4e-4226-98e8-76cffd87e560" />  

And now we'll explain the parameters one by one.


Parameter | Description
-- | --
(NULL) | Usually `0`, but sometimes this column will become `index` for some elements. Check [here](https://right-stick.sub.jp/lr2skinhelp/tokusyu.html) for usages.
gr | Specify which `#IMAGE` is used via numbering. As we use `image.png` in the code above, this value should be `0`.<br/>Special `gr` numbers: `100: STAGEFILE` `101: BACKBMP` `102: BANNER` `105: Skin Select Thumbnail` `110/111: Black / White 1x1dot`
xywh | SRC画像内の切り出し座標を指定します。指定範囲は右図参照。画像編集ソフトで範囲選択するとどこかに座標が出るはずなのでその値を入力します。<br/>The game will capture the entire image of `SRC` if `w` and `h` is `-1`. This way, you don't need to specify dimensions for background images. (For specific uses, `w` and `h` could become `-1` individually.) <br/>**Both values for `x` and `y` can NOT be negative.** **For Video files, `w` and `h` are locked on `-1` (unable to cut out).**
div_x div_y | 画像パーツの横方向と縦方向の分割数を指定します。div分割アニメーションやNUMBER定義、ボタン定義や一部の特殊定義で使います。例えばここでdiv_x=4にすると横に4分割され、T→E→S→Tの4コマアニメーションになります。この時のDSTのwhは分割後の値を指定します。このパーツはアニメーションさせないのでdiv_x div_y共に1。関連リンク：div_x・div_yパラメータ
cycle | div分割アニメーションの再生周期をms単位で指定します。1周に掛かる時間を決めるので再生速度がこれで決まります。上記の横4分割を例に取ると、cycle=2000で1文字500msずつ表示され、計2000msで1周し最初のTに戻って以降繰り返しとなります。ここでは0。※div分割アニメーションは基本的に停止させることが出来ません。
timer | div分割アニメーション（cycle値）の動作開始timerを指定します。利用可能なtimer値はスキン関連ドキュメント内timer.txt参照。※リズムタイマー以外で使うことはあまりないと思います。
op1～3 | Cannot be used. (Unimplemented in original LR2)