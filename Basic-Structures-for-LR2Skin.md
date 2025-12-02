# Basic Structures

Typically, an LR2Skin contains definition files and image/video files.  
The definition files (`csv/lr2skin`) are all text files and can be viewed/edited in Notepad.  
Some skins do not use image/video files, but these skins will not be covered in this wiki.  

Additionally, by checking definitions that reference external files at first, such as images or `CSV` files, it would be easier to understand which specific files are used in the skin. That way, it would be easier to get a clear picture of the skin.  

The reference definitions for external files are as follows.  
[#IMAGE](https://right-stick.sub.jp/lr2skinhelp/base.html#image) (For image/video files)  
[#INCLUDE](https://right-stick.sub.jp/lr2skinhelp/kakutyou.html#include) (For `CSV` files)  
[#LR2FONT](https://right-stick.sub.jp/lr2skinhelp/lr2font.html#lr2font) (For `LR2FONT` files)  

The following article will cover which files are used and software recommendations for editing them.  
If you're not familiar with the files in the skin folder, you should read the following article while browsing them.  

## LR2Skin Files

The core definition files of the skin. These files are also being detected when LR2 is starting up.  
There are several dedicated definitions in the file, and the program will sort things out based on the information in the `LR2Skin` file, allowing it to be changed in the Skin Select screen.
**The program will not recognise the skin if the file extension is changed.**

Text editors and spreadsheet editors can be used to edit the file, since it contains only plain text in comma-separated values.  

For editing `CSV` files, it's recommended to use "Cassava Editor". You can also use WPS Office or Microsoft Excel to make your editing process more convenient.  

Related links: [`#INFORMATION`](https://right-stick.sub.jp/lr2skinhelp/kakutyou.html#information) [Skin Customise-Related Documents](https://right-stick.sub.jp/lr2skinhelp/kakutyou.html#customize)

## CSV (Comma-Separated Value) Files

Highly recommended but not required. You can write all definitions inside the `LR2Skin` file if your definition only contains a few lines of code. These files could be edited via text editors and spreadsheet editors.  

### So Why CSV?

Several reasons.
1. Implementing complex conditional branches
2. More convenience using Excel/WPS to edit skin definitions
3. It will be more convenient to manage skins via separate CSVs if the skin UI varies greatly depending on the conditions (e.g. Playside).
4. Both Excel and WPS only recognise the `CSV` format.

Notice: The `CSV` files are **not** referenced directly by the program, so the skin will still appear if the necessary `CSV` files are missing.

## Image/Video Files

For images, PNG is recommended due to its convenience for editing. Other formats would also work, though (`TGA/BMP/JPG/DDS`). Photoshop and GIMP are recommended for editing.
For videos, you can use any format you want as long as it doesn't crash the game easily.  

## LR2Font Files / DXA files

Dedicated definition file for image fonts used in LR2.  
This file is plain text on its own, but dedicated programs generate the files and the image fonts.  
`DXA` files for LR2 are packed archives of the files mentioned before. See [this link](https://right-stick.sub.jp/lr2skinhelp/lr2font.html) for details.  

Related links: [#LR2FONT](https://right-stick.sub.jp/lr2skinhelp/lr2font.html#lr2font) [#SRC_TEXT](https://right-stick.sub.jp/lr2skinhelp/hanyou.html#src_text)

## Relationships Between Files

Elements marked in round brackets are conditioned.

```
Your Decoders   --------->    Images / Videos
      ↑                       ↑             ↑
      |                       |             |
      |                       |             |
      ↓                       ↓             ↓
     LR2        ---------> LR2skin ----> (CSVs)
      ↑                       ↑             ↑
      |                       |             |
      |                       |             |
      ↓                       ↓             ↓
  Your Fonts    --------->    [[[[LR2Font]]]]    ---->   Image Fonts
```
