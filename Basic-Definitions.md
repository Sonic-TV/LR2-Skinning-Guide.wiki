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

The file with the same image number will be loaded from the previous scene if `CONTINUE` is written in the file path after the `#IMAGE`.
<img width="257" height="17" alt="image" src="https://github.com/user-attachments/assets/59f87b60-4988-4491-a3eb-b5d3896e9ad9" />

## #SRC_IMAGE and #DST_IMAGE

We'll cut out the "TEST" text inside the `image.png` for explanation.

<img width="897" height="33" alt="image" src="https://github.com/user-attachments/assets/3a7824ee-aa4e-4226-98e8-76cffd87e560" />  

And now we'll explain the parameters one by one.


Parameter | Description
-- | --
(NULL) | Usually `0`, but sometimes this column will become `index` for some elements. Check [here](https://right-stick.sub.jp/lr2skinhelp/tokusyu.html) for usages.
gr | Specify which `#IMAGE` is used via numbering. As we use `image.png` in the code above, this value should be `0`.<br/>Special `gr` numbers: `100: STAGEFILE` `101: BACKBMP` `102: BANNER` `105: Skin Select Thumbnail` `110/111: Black / White 1x1dot`
xywh | Determine the position and area for cutting out the image specified in pixels. <br/><img width="250" height="148" alt="image" src="https://github.com/user-attachments/assets/4ecfdc4a-c3bf-460a-972e-2b6335898a5a" /><br/>Please refer to the image above to understand what each value signifies. <br/><br/>The game will capture the entire image of `SRC` if `w` and `h` are `-1`. This way, you don't need to specify dimensions for background images. (For specific uses, `w` and `h` could become `-1` individually.) <br/>**Both values for `x` and `y` can NOT be negative.** **For Video files, `w` and `h` are locked on `-1` (unable to cut out).**
div_x / div_y | Determines the image divisions horizontally and vertically. This is used by `NUMBER` and `BUTTON` definitions, as well as some of the special ones.<br/>If you want to animate your parts, for example, this "TEST" text into a 4-frame animation, set the `div_x` to `4`. Notice that the `w` in `#DST_IMAGE` should already be divided.<br/>If the parts do not need to be animated, both of the values should be `1`.<br/>Related Links: [`div_x・div_y` Parameters](https://right-stick.sub.jp/lr2skinhelp/specification.html#div)
cycle | Determines the playback speed of the image animation. `0` if this part is not animated. Enter the value in milliseconds, otherwise. The smaller the value, the faster the animation plays.<br/>You **cannot** stop the animation once it's animated.<br/>**The value should be `1000` if you're doing a beat-sync animation where the animation cycles with each crochet in music. `2000` if per minim, and `500` if per quaver.**
timer | Determines the timer that triggers the animation to start. (Normally, this is only used when doing beat-sync animations where `timer = 140`.
op1～3 | Cannot be used. (Reserved but unimplemented in original LR2)

Now, onto the `#DST_IMAGE` section.
Parameter | Description
-- | --
(NULL) | Sane as `SRC`. Usually `0`.
time | Determines how long the sprite animates after the specified `timer` is activated. At least make two lines after `#DST_IMAGE` is declared if you wish to animate the sprite.<br/>Write `0` if you want the sprite to appear immediately after the timer is activated.
xywh | Same as `#SRC_IMAGE` but for the game.<br/><img width="300" height="185" alt="image" src="https://github.com/user-attachments/assets/2c716321-6507-4090-81bc-584256a16bc5" /><br/>Please refer to the image above to understand what each value signifies.<br/><br/>The `x` and `y` value could be negative unlike `SRC`, and you can animate something moving from outside of the canvas.<br/>If you want to animate something that moves from the right side or the bottom side of the screen, confirm your LR2's canvas size and make your `x` or `y` value greater than the canvas size.<br/>If `w` and `h` are negative, the sprite will not flip, either horizontally or vertically. Instead, the `x` and `y` position would be the downright side of the sprite when both `w` and `h` are negative.<br/>If the `w` and `h` do not equal the value specified in `SRC`, the game will scale the sprite automatically using point sampling. Set `filter` to 1 to use bilinear filtering if needed.
acc | Determines how the sprite animates.<br/>`0: Normal` `1: Acceleration` `2: Deceleration` `3: Non-continuous (Not used)`<br/>The game cannot stop the animation when executing the CSV code.
a | Transparency. Max value: `255`. **Set `blend` to values other than `0` for the effect.**
rgb | Set colours for the sprite. All of the values should be `255` if you do not wish to change colours. Otherwise, enter the desired value.<br/>*Trick: You can use a white square (`gr=111`) and enter the desired RGB value for plain-coloured squares.*
blend | Blending mode for the image.<br/>`0: None` `1: Alpha` `2: Add` `3: Subtract` `4: Multiply`<br/>`6: XOR` `9: Multiply by Inverted Colour Values` `10: Inversion` `11: Multiply with Alpha Channel`<br/>*Tips: Always use `1` for the blending mode when doing fade in / out animations. `0` will **ignore** the transparency value.*
filter | ON / OFF switch for bilinear filter. But there would be problems in some of the elements. Check [here](https://right-stick.sub.jp/lr2skinhelp/specification.html#filter) for details. Set `1` for ON, otherwise `0`.
angle | Determines how many degrees the sprite rotates. The anchor point is determined by `center`. `360` = 1 revolution.
center | Determines the anchor point when rotating. Both `5` and `0` set the point to the center, other values follow the calculator layout.
loop | Determines the loop point of the sprite. We'll use this code for examples.<br/><img width="769" height="49" alt="image" src="https://github.com/user-attachments/assets/bbc9539a-c6b6-476b-997f-269e3d881353" /><br/>When the value is set to `1000`, the sprite will stay static after the fading in.<br/>When the value is set to `0`, the fade-in animation will be looped.<br/>When the value is set to `500`, The sprite will first execute a 1-second fade-in animation, followed by a looped 0.5-second fade-in animation, starting from a semi-transparent state.<br/>When the value is set to `-1`, the sprite will disappear immediately when the animation's done.<br/>Check [here](https://right-stick.sub.jp/lr2skinhelp/loop.png) for graphical explanations (in Japanese).
timer | Think about this as a "trigger". This acts as a conditional trigger for most elements across the game.<br/>For example, if you wish to let a particular element only display when you get a "FULL COMBO" when playing in non-battle mode, set the `timer` value to `48`. The sprite will either appear or animate when you get a "FULL COMBO", as stated in `#DST_XXX` lines.
op1～3 | Another trigger. Enter the desired condition value in the `op1-3` fields. If entering multiple values, all of them must be fulfilled to make the element appear or animate as stated in `DST`s. <br/>Use `!x` or `-x` for "NOT" condition.<br/>Each condition value shall only declare once.<br/><br/>Related Links: [#IF(#ELSEIF・#ELSE・#ENDIF)](https://right-stick.sub.jp/lr2skinhelp/kakutyou.html#if)
op4 | For the spinning turntable icon inside the gameplay field. `1` = Left side, `2` = Right side, `0` = Do not rotate.

It'll look like this after both `#SRC` and `#DST` codes are completed.
<img width="1304" height="65" alt="image" src="https://github.com/user-attachments/assets/fcf381eb-752e-4262-965e-ffc44555a051" />

## Layering
The elements declared later in the code will cover those declared earlier.

### #IMAGE Template
```
//SRC定義,(NULL),gr,x,y,w,h,div_x,div_y,cycle,timer
#SRC_IMAGE,0,0,0,0,0,0,1,1,0,0
//DST定義,(NULL),time,x,y,w,h,acc,a,r,g,b,blend,filter,angle,center,loop,timer,op1,op2,op3
#DST_IMAGE,0,0,0,0,0,0,0,255,255,255,255,0,0,0,0,0,0,0,0,0
#DST_IMAGE,0,0,0,0,0,0,0,255,255,255,255,0,0,0,0
```

## Animation Samples

### None
<img width="1177" height="76" alt="image" src="https://github.com/user-attachments/assets/15b856e8-7916-438c-af45-b5fe7261f505" />
<img width="240" height="120" alt="image" src="https://github.com/user-attachments/assets/d63bc31c-e36c-4c69-86bd-5c6eeaddd5e4" />

### Moving Coordinates
<img width="1177" height="91" alt="image" src="https://github.com/user-attachments/assets/2ed30482-d027-469a-be45-4a04289961cc" />
<img width="240" height="120" alt="image" src="https://github.com/user-attachments/assets/14123ea2-4774-4796-97ff-9d80881e2f5f" />

### Changing Colours
<img width="1177" height="91" alt="image" src="https://github.com/user-attachments/assets/f86989ae-26fa-4113-9082-6d01acc62141" />
<img width="240" height="120" alt="image" src="https://github.com/user-attachments/assets/c1d7b1ad-d0b6-4328-b5ae-3dbe797544be" />

### Rotating / Spinning
<img width="1177" height="91" alt="image" src="https://github.com/user-attachments/assets/15e39a4b-06eb-4a7f-bed7-70eec32770d6" />
<img width="240" height="120" alt="image" src="https://github.com/user-attachments/assets/25c6daea-3657-4b2c-8f3c-5f720c8babbd" />

### Fading In / Out
<img width="1177" height="91" alt="image" src="https://github.com/user-attachments/assets/4d2101cf-09e8-451c-944b-6069804335f6" />
<img width="240" height="120" alt="image" src="https://github.com/user-attachments/assets/338b1316-6c7b-40da-b4ae-53a9ab191e15" />

### Accelerating / Decelerating
<img width="1177" height="91" alt="image" src="https://github.com/user-attachments/assets/284f8035-a489-41f7-a31d-f4076747030c" />
<img width="240" height="120" alt="image" src="https://github.com/user-attachments/assets/002d2b0c-65bf-4b5e-9c4d-3c93f652b5fe" />

### Scaling Up / Down
<img width="1177" height="91" alt="image" src="https://github.com/user-attachments/assets/6aa7b523-1f4c-4cd7-8893-fdb00331bc33" />
<img width="240" height="120" alt="image" src="https://github.com/user-attachments/assets/8002f030-89de-46a9-97f8-8af27a919e9b" />

### Non-Continuous
Make the element move in 1ms for the effect, as the game does not recognise the value when `acc = 2`.
<img width="1177" height="226" alt="image" src="https://github.com/user-attachments/assets/38649b77-3ae0-4db5-86ab-7a6375abc080" />
<img width="240" height="120" alt="image" src="https://github.com/user-attachments/assets/f40517af-0841-4626-af00-fa629a0fb8e1" />
