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
div_x<br>div_y | **Please make sure that the multiplication of these two values can be divided by either 10, 11 or 24.**<br>Make the number set as follows to suit different divisors.<br>`10: 0123456789` `11: 01234567890` `24: 01234567890+01234567890-`<br>The farmost `0` is for leading zeroes. You can also omit the leading zero when setting the divisor to `24` by removing the zeroes before the `+` and `-`, and it will look like `0123456789 +0123456789 -`.<br><br>*Tips: You might need to make 2 lines of numbers when the `div_x · div_y = 24`.*<br>*If `div_x · div_y = 10 or 11 or 24 · z`, animations would be executed first.*
cycle | Same as `#SRC_IMAGE`.
timer | Trigger for when the element animates.
num | Determines which type of number to display. Check [here](https://right-stick.sub.jp/lr2skinhelp/number.html) for types.














