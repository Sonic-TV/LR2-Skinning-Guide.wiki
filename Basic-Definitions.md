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
