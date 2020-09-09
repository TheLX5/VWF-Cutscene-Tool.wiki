Writing diaglogues is very similar to write an HTML doc; you type things and these things will be shown in game just fine, the tool also treats line breaks as spaces.

## Text

The available characters with the default font can be found in `defs.txt` or in the quote below.

> ABCDEFGHIJKLMNOPQRSTUVWXYZ<br>
> abcdefghijklmnopqrstuvwxyz<br>
> 0123456789<br>
> !?["]":;&()'.,=-+/*%[...]

Each character is assigned an ID which will be interpreted by the system to write text in game. The first character on the definitions file will be assigned the ID 0x00, the next one 0x01 and so on. Note that each ID is assigned to **one** character or one tag. If you ever need to use more than one character per ID, you can define them as a **tag**.

User defined **tags** are declared by enclosing a set of characters between `[` and `]`, you can even define already *defined* characters in a tag. Any white space in the tag themselves **will** be completely ignored. There's also a set of reserved tags that you can't use, they're defined in the next section.

The definition file will ignore any white space in it, so you can rearrange the list of characters into something more readable.

You can write comments into your text file by writting them after `//`.

## Default tags/commands
The commands or default tags use character IDs after 0x80. These commands don't display text, but they enable some customization options to the dialog itself.

| Tag | Command ID | Description |
| :----: | :----: | :---- |
| `[end=*]` | `0x80` | Ends the VWF scene/dialog.<br>Valid values:<ul><li>`00-1F`: Activates the screen exit whose screen number is corresponding to the specified number.</li><li>`exit`: Exits the level without activating events.</li><li>`goal`: Exits the level activating the normal exit event</li><li>`sgoal`: Exits the level and activates the Secret Exit #1</li></ul> |
| `[ ]` | `0x81` | Forcibly puts a 4px wide space.
| `[br]` | `0x82` | Breaks a line.
| `[wait]` | `0x83` | Waits for the player's inputs. Continues with the dialog display if either A is pressed or the B button is held. |
| `[wait=*]` | `0x84` | Waits the specified amount of frames to continue with the text. Only accepts **decimal** values. |
| `[font color=*]` | `0x85`-`0x87` | Changes the current font color. Only accepts 1, 2 or 3 as a value.<br>It's also posible to spell `colour` instead of `color` |
| `[pad left=*]` | `0x88` | Pads the line from the **left** side for the specified amount of pixels **in decimal** which accepts values from 0 to 255.<br>The default value is 8.<br>Its effects will be applied on the **next** line. |
| `[pad right=*]` | `0x89` | Pads the line from the **right** side for the specified amount of pixels **in decimal** which accepts values from 0 to 255.<br>The default value is 8.<br>Its effects will be applied on the **next** line. |
| `[pad=*,*]` | `0x8A` | Pads the line from **both** sides for the specified amount of pixels **in decimal** which accepts values from 0 to 255.<br>The first value is meant for the **left** side and the second one is meant for the **right** side.<br>The default value for both is 8.<br>Its effects will be applied on the **next** line. |
| `[music=*]` | `0x8B` | Changes the current music to the one in the specified value. The value **must** be hexadecimal. |
| `[erase]` | `0x8C` | Erases every line of text.
| `[topic] [/topic]` | `0x8D` | Changes the topic.<br>The topic should fit in the screen **without** any line break, else the game would completely freeze.<br>The colors used in the topic are the current font color + 4, so it can only be colors 5-7 on the first row.
| `[sprite=*](X,Y,T,P,S)...[/sprite]` | `0x8E` | Shows the sprite tiles specified anywhere on the screen.<br>On the first tag you must specify the amount of sprite tiles that will be shown (up to 7F).<br>Between the `[sprite]` tags you specify the OAM attributes of the sprites tiles in the format `(X,Y,T,P,S)`:<br><ul><li>X: X coordinates of the sprite on screen.</li><li>Y: Y coordinates of the sprite on screen.</li><li>T: Tile number for the sprite tile.</li><li>P: [YXPPCCCT](https://smwc.me/367797) properties of the sprite tile. The `PP` bits are unused.</li><li>S: Size of the sprite tile. You can only specify it as `big` or `small` (16x16 or 8x8)</li></ul>Using this tag when there are sprites drawn on screen, it will erase **every** sprite on screen, just as if `[sprite=erase]` were used prior the `[sprite=*]` tag. |
| `[sprite=erase]` | `0x8F` | Erases every sprite tile on screen.<br>To make it pleasant to the eyes, the command makes the screen fade to black and then erases the tiles. |
| `[label=*]` | N/A | Defines a label in the current position. This tag doesn't increase the insert size of the sprite. |
| `[branch=*]` | `0x90 0x00\|*` | Let's the player select one sentence or option from the last 2-5 sentences written and depending on which one is selected, the system will jump to the specified label.<br>You separate each label by a comma and the tool takes care of the needed calculations to make it work.<br>After a value is selected, it will break one line automatically. |
| `[branch2=*]` | `0x90 0x80\|*` | Works exactly as the `[branch=*]` tag, except this one doesn't break a line after selecting an option. |
| `[jump=*]` | `0x91` | Jumps to the specified label. |
| `[skip=*]` | `0x92` | Jumps to the specified label if the **start** button is pressed. The label should be before the `[end=*]` tag. |