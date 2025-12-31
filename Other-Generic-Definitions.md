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

Related Links: [Different "num" types in specific scenes](https://right-stick.sub.jp/lr2skinhelp/specification.html#dynamic_option) [Reminders when "align" in "num" = "2"](https://right-stick.sub.jp/lr2skinhelp/bug.html#number_align2) ["keta" and "align" combinations for "NUMBER" definitions](https://right-stick.sub.jp/lr2skinhelp/application.html#number_align) [Bargraphs using "NUMBER" definitions](https://right-stick.sub.jp/lr2skinhelp/application.html#number2bargraph) [FC-related forks](https://right-stick.sub.jp/lr2skinhelp/application.html#max_combo)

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
xywh | Same as `#IMAGE`, but please enter the dimensions for **all of the numbers**, `div_x / div_y` will handle the rest.
div_x<br>div_y | Same as `#IMAGE`. Make both `1` if not using.
cycle | Same as `#IMAGE`. Make it `0` if not using.
timer | div分割アニメーション（cycle値）の動作開始timerを指定します。利用可能なtimer値はスキン関連ドキュメント内timer.txt参照。
muki | スライダーの移動方向を指定します。0：上1：右2：下3：左※時間で変化する場合はスタート地点からどちらに進むか、値を変化させる場合は最小値から最大値までの向きです。
range | スライダーの移動範囲を指定します。変更する値の最大値が決まっている場合はなるべくサイズを合わせた方が正確な動作になります。※書いてて気付きましたが音量調整って0～100までの「101段階」なんですね…綺麗に動かない訳だ…
type | スライダーの種別を指定します。利用可能な値は右表参照。
disable | マウスでの値の変更の可否を指定します。0：変更可1：変更不可※値が変更可能なものに限ります。※省略した場合は0扱いになります。









