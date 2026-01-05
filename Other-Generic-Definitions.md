For those elements other than images, you have numbers, bar graphs, buttons, texts, etc. We'll cover these elements on this page.

## #SRC_NUMBER
For numbers, obviously.  
<img width="897" height="33" alt="image" src="https://github.com/user-attachments/assets/e53bc8f5-7d3a-43a6-9473-b81dc99bd4d9" />  
Make sure your numbers look like **this** when editing the game image.  
<img width="165" height="56" alt="image" src="https://github.com/user-attachments/assets/a54cf5fe-95cc-49a2-970c-a8d2de4adad8" />

Parameter | Description
-- | --
(NULL) | Make it `0`. Useless in numbers.
gr | Enter the desired value as stated in `#IMAGE`.
xywh | Same as `#IMAGE`, but please enter the dimensions for **all of the numbers**, `div_x / div_y` will handle the rest.
div_x<br>div_y | **Please make sure that the multiplication of these two values can be divided by either 10, 11 or 24.**<br>Make the number set as follows to suit different divisors.<br>`10: 0123456789` `11: 01234567890` `24: 01234567890+01234567890-`<br>The farmost `0` is for leading zeroes. You can also omit the leading zero when setting the divisor to `24` by removing the zeroes before the `+` and `-`, and it will look like `0123456789 +0123456789 -`.<br><br>*Tips: You might need to make two lines of numbers when the `div_x · div_y = 24`.*<br>*If `div_x · div_y = 10 or 11 or 24 · z`, animations would be executed first.*
cycle | Same as `#SRC_IMAGE`.
timer | Trigger for when the element animates.
num | Determines which type of number to display. Check [here](https://right-stick.sub.jp/lr2skinhelp/number.html) for types.
align | Alignment for the numbers.<br>`0: Right 1: Left 2: Center`
keta | Determines how many digits to display. Do not count the + or - signs if your element contains them.<br>If + and - signs are included, please make sure that you have `keta + 1` spaces for the element.

The `w` and `h` values in `#DST_NUMBER` are for single digit, and the values will be displayed based on `x`, `y`, `align` and `keta`.

### Reference for alignments

<img width="253" height="174" alt="image" src="https://github.com/user-attachments/assets/3dcdf5d5-c3f6-41e6-95d4-93b7c0cddad7" /><br>
Notice that the extra zeroes are considered (shown in semi-transparent).
It's recommended to check this image first before you make the numbers, especially if you want to include extra zeroes.

Related Links: [Different reference types in specific scenes](https://right-stick.sub.jp/lr2skinhelp/specification.html#dynamic_option) [Reminders when "align" in "num" = "2"](https://right-stick.sub.jp/lr2skinhelp/bug.html#number_align2) ["keta" and "align" combinations for "NUMBER" definitions](https://right-stick.sub.jp/lr2skinhelp/application.html#number_align) [Bargraphs using "NUMBER" definitions](https://right-stick.sub.jp/lr2skinhelp/application.html#number2bargraph) [FC-related forks](https://right-stick.sub.jp/lr2skinhelp/application.html#max_combo)

### Template

```
//SRC定義,(NULL),gr,x,y,w,h,div_x,div_y,cycle,timer,num,align,keta
#SRC_NUMBER,0,0,0,0,0,0,1,1,0,0,0,0,0
//DST定義,(NULL),time,x,y,w,h,acc,a,r,g,b,blend,filter,angle,center,loop,timer,op1,op2,op3
#DST_NUMBER,0,0,0,0,0,0,0,255,255,255,255,0,0,0,0,0,0,0,0,0
#DST_NUMBER,0,0,0,0,0,0,0,255,255,255,255,0,0,0,0
```

## #SRC_SLIDER
For sliders, including lane covers (and lift covers).
<img width="961" height="33" alt="image" src="https://github.com/user-attachments/assets/c6707203-ece7-4ec9-b7e4-b04164bb342c" />

Parameter | Description
-- | --
(NULL) | Make it `0`. Useless in sliders.
gr | Enter the desired value as stated in `#IMAGE`.
xywh | Same as `#IMAGE`, but please enter the dimensions of the **moving part only** for `w` and `h`.<br>The game **will not** scale the part, so the `w` and `h` values should be the same for `#SRC` and `#DST`.<br>for `#DST`, Enter the starting position of the slider for `x` and `y`.
div_x<br>div_y | Same as `#IMAGE`. Make both `1` if not using.
cycle | Same as `#IMAGE`. Make it `0` if not using.
timer | Trigger for when the element animates.
muki | Directions for movement of the slider.<br>`0: D-U` `1: L-R` `2: U-D` `3: R-L`
range | Moving range for the slider. Unit: px.
type | Determines the slider type.
disable | Determine whether the mouse can change the slider position.<br>`0: Yes` `1: No`

### Template

```
//SRC定義,(NULL),gr,x,y,w,h,div_x,div_y,cycle,timer,muki,range,type
#SRC_SLIDER,0,0,0,0,0,0,1,1,0,0,0,0,0
//DST定義,(NULL),time,x,y,w,h,acc,a,r,g,b,blend,filter,angle,center,loop,timer,op1,op2,op3
#DST_SLIDER,0,0,0,0,0,0,0,255,255,255,255,0,0,0,0,0,0,0,0,0
#DST_SLIDER,0,0,0,0,0,0,0,255,255,255,255,0,0,0,0
```

## #SRC_BARGRAPH
For bargraphs. Use it if you want to visualise your scores or other data that supports visualisations.
<img width="833" height="33" alt="image" src="https://github.com/user-attachments/assets/dc792a01-428c-4664-884c-6eeb6e51447b" />

Parameter | Description
-- | --
(NULL) | Make it `0`. Useless in bargraphs.
gr | Enter the desired value as stated in `#IMAGE`.
xywh | Specify the image when the bargraph is in 100% state.<br>Notice that the game will **scale** the texture rather than cut it off. Pay attention to it if you want to make a stroke for the graph.<br>*Tips: If you want to make a stroke for the bargraph, determine the size of your stroke first, then make a bargraph with plain colour only. Make the stroke one goes to the bottom layer when layering.*<br>*This trick is only usable when you are not making transparent layers.*
div_x<br>div_y | Same as `#IMAGE`. Make them `1` if omitting.
cycle | Same as `#IMAGE`. Make it `0` if not using.
timer | Trigger for when the element animates.
type | Determines the bargraph type.
muki | Directions for movement of the bargraph.<br>`0: R-L` `1: U-D`<br>Make `h` negative if you want the bargraph to move in the opposite direction.

For `#DST`, the `xywh` should be the same as in `#SRC`. Others are the same as `#IMAGE.`

Related Links: [Different reference types in specific scenes](https://right-stick.sub.jp/lr2skinhelp/specification.html#dynamic_option)

### Template

```
//SRC定義,(NULL),gr,x,y,w,h,div_x,div_y,cycle,timer,type,muki
#SRC_BARGRAPH,0,0,0,0,0,0,1,1,0,0,0,0
//DST定義,(NULL),time,x,y,w,h,acc,a,r,g,b,blend,filter,angle,center,loop,timer,op1,op1,op3
#DST_BARGRAPH,0,0,0,0,0,0,0,255,255,255,255,0,0,0,0,0,0,0,0,0
#DST_BARGRAPH,0,0,0,0,0,0,0,255,255,255,255,0,0,0,0
```

## #SRC_BUTTON
For buttons or status display, depending on how they are used.
<img width="961" height="33" alt="image" src="https://github.com/user-attachments/assets/b194e7bf-7b8d-47bb-b1ba-4b25048ae9a4" />

Parameter | Description
-- | --
(NULL) | Make it `0`. Useless in buttons.
gr | Enter the desired value as stated in `#IMAGE`.
xywh | Write the dimensions for **all of the button states**. Check the corresponding button type inside the reference table for them.
div_x<br>div_y | Count the states for the specified button and enter the value. One of the values should be `1`.
cycle | Useless. Just `0`. Make multiple definitions and time-based animation if animating from `#SRC`.
timer | Useless. Just `0`. Use `#ONMOUSE` if you want to animate something when the cursor lands on the button.
type | Determines the button type.
click | Determine whether the button state could be changed by clicking.<br>`0: No` `1: Yes`<br>Hit the right half of the button for addition, and the left half of the button for subtraction. Same for next / previous state.
panel | The button only appears when a specific panel is opened, when `panel` ≠ `0`.<br>The button will only appear when no panels are appearing if `panel` = `-1`.
plusonly | Set `1` to make the button only do additions or go to the next state, when `-1` does the opposite. Defaults to `0` if omitted.<br>The button still responds to clicking entirely if `plusonly` ≠ `0`.

`#DST` lines are omitted.

Related Links: ["PITCH" in effector buttons](https://right-stick.sub.jp/lr2skinhelp/specification.html#pitch) [Layering of multiple button definitions](https://right-stick.sub.jp/lr2skinhelp/specification.html#double_button) [Other usages of buttons](https://right-stick.sub.jp/lr2skinhelp/application.html#button_other) [Definition forks for battle mode](https://right-stick.sub.jp/lr2skinhelp/application.html#battle_button)

### Template

```
//SRC定義,(NULL),gr,x,y,w,h,div_x,div_y,cycle,timer,type,click,panel,plusonly
#SRC_BUTTON,0,0,0,0,0,0,1,1,0,0,0,0,0,0
//DST定義,(NULL),time,x,y,w,h,acc,a,r,g,b,blend,filter,angle,center,loop,timer,op1,op2,op3
#DST_BUTTON,0,0,0,0,0,0,0,255,255,255,255,0,0,0,0,0,0,0,0,0
#DST_BUTTON,0,0,0,0,0,0,0,255,255,255,255,0,0,0,0
```

## #SRC_ONMOUSE
For anything related to mouse-hovering.
<img width="1025" height="33" alt="image" src="https://github.com/user-attachments/assets/cb00ce09-bfcd-434d-924f-9155d3076d12" />

Parameter | Description
-- | --
(NULL) | Make it `0`. Still useless.
gr | Enter the desired value as stated in `#IMAGE`.
xywh | Same as `#IMAGE`.
div_x<br>div_y | Same as `#IMAGE`. Make them `1` if omitting.
cycle | Same as `#IMAGE`.
timer | Same as `#IMAGE`.
panel | panelを指定すると、規定のパネルが出ているときのみ表示されます。またpanel=-1の場合のみ、パネルがすべてオフのときのみ表示となります。
x2y2w2h2 | 問題はここです。ONMOUSE定義ではこれら4つの値でマウスの判定座標を指定しますが、このx2y2はxyからの相対座標になります。ちなみにx2とy2では負の値も使えます。試してませんがおそらくwhでも出来ると思います。右図は赤の範囲をSRCで切り出す画像全体、緑の範囲をマウス判定座標とした時の各値の関係です。つまり 緑の範囲にマウスカーソルが重なると赤の範囲が表示されます。この時の判定座標は切り出し画像内に無くても問題ありません。（マウス判定のみ画面の反対側で行う、といったことも可能です）表示するパーツがマウス判定座標と同じ位置・サイズであれば、x2y2が0、w2h2はSRCと同じ値で済みますが、サイズが異なる場合の方が多いのがこの定義の面倒くさいところ。x2y2に緑範囲の左上座標点も含めて取ってしまいよく失敗しましたが、x2y2には緑範囲（マウス判定範囲）は含まれません。注意しましょう。








