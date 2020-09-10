To be able to use this resource you will need to follow everything in this page.

***

## Requiriments
* A Super Mario World ROM, it can be enhanced with Vitor Vilela's [SA-1 Pack](https://github.com/VitorVilela7/SA1-Pack)
* [AddMusicK 1.0.6](https://www.smwcentral.net/?p=section&a=details&id=17546)
* [PIXI 1.2.15](https://www.smwcentral.net/?p=section&a=details&id=23755) or superior
* [Python 3.7+](https://www.python.org) (any version should work, but I only tested it with Python 3.7)
* `argparse` module for python. You can download it via command line with `pip3 install argparse`

**NOTE:** Before continuing this guide, you **NEED** to have AddMusicK **installed** before inserting the sprite! You have been warned.

***

## Generate VWF Text
Generating text with the tool requires Python 3 and can be done like this:

`python3 vwftool.py def.txt <list of scripts> <output file>`

**Example**

`python3 vwftool.py def.txt list.txt vwf_data1.asm`

This will generate a file with the definitions in `def.txt`, the dialogues referenced in `list.txt` and putting everything together in `vwf_data1.asm`

To build your own list, you have to create a text file (or use list.txt) which has the following format:

`<dialog number><space><dialog filename with extension>`

**Example**
```
00 hello_world.txt
01 level106.txt
02 quiz.txt
03 credits.txt
```
The numbers should be consecutive and have leading zeroes if applicable, they also need to be hexadecimal (00-0F). Do note that you can generate different files and the dialog numbers aren't shared between the files, this is useful in case you want to have too many messages.

If you want to know how to write your own dialogues, please visit [this page](https://github.com/TheLX5/VWF-Cutscene-Tool/wiki/Writing-VWF-text) once you finish reading this page.

***

## Using the sprite
To use the sprite you require using PIXI to insert at least **two** sprites into your ROM. You also **need** to utilize the included ExGFX file in order to have proper graphics for the arrows.

The main sprite is `vwf.cfg` which can be found inside the `vwf` folder. This sprite **is** the main engine of the dialog system, you really don't need to touch this file at all under any circumstance.

The included `vwf_data1.cfg` has `hello_world.txt` built into it, this file has inside the required data for the system to show dialogs.

Once you have inserted both sprites to your ROM, you can now proceed to place them in Lunar Magic.

| File | Usage |
| :----: | :---- |
| `vwf.cfg` | <ul><li>Its placement can be **anywhere** on the screen of the level.</li><li>Be sure to make it use Extra Bit 2 and not 3, 3 will hang the game.</li></ul>
`vwf_data`<br>Or any other data sprite | <ul><li>This sprite uses its X and Y coordinates to determine which dialog it will show.</li><li>Placing it in the coordinates 0,0 will display the dialog 00.</li><li>Moving the sprite one tile to the right will make it use the dialog 01, but moving it downwards will add 10 (in hex) to the final dialog number (11 is the final number in this case).</li><li>The screen number doesn't matter to select the dialog.</li></ul>
