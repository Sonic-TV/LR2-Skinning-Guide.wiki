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



