Writing diaglogues is very similar to write a forum post. You type things and these things will be shown in game just fine, you can even use a few tags to alter the text or do some special things while the dialogs are being written on the screen.

## Text

The available characters with the default font can be found in `defs.txt` or in the quote below.

> ABCDEFGHIJKLMNOPQRSTUVWXYZ<br>
> abcdefghijklmnopqrstuvwxyz<br>
> 0123456789<br>
> !?["]":;&()'.,=-+/*%[...]

## User defined tags

From the original doc:
> Basing on the definition, the tool converts characters in VWF scripts into the hex numbers. You write characters and/or tags in the file. Each character or tag will be associated with the number in numerical order; in other words, the first character or tag is 0x00, the next one is 0x01, and so on. Note that each number is assigned to 'one' character or one tag. If you want to use 2 or more characters for the number, you have to specify it as a tag, which is quoted by '[' and ']'. You can also use a tag when the character was duplicated with other, as they will be treated as another character. Also, any white space in the definition file will all be ignored, so you may want to separate each character or tag with some spaces to make it more readable, or at least break a line per 8 numbers or so, so that you don't get confused in case you take a look at it later.

## Default tags/commands
The commands or default tags use character IDs after 0x80. These commands don't display text, but they enable some customization options to the dialog itself.

| Tag | Command ID | Description |
| :----: | :----: | :---- |
| `[end=*]` | `0x80` | Ends the VWF scene/dialog.<br>Valid values:<ul><li>`00-1F`: Activates the screen exit whose screen number is corresponding to the specified number.</li><li>`exit`: Exits the level without activating events.</li><li>`goal`: Exits the level activating the normal exit event</li><li>`sgoal`: Exits the level and activates the Secret Exit #1</li></ul> |
| `[ ]` | `0x80` | Forcibly puts a 4px wide space.
| `[br]` | `0x80` | Breaks a line.
| `[wait]` | `0x80` | Waits for the player's inputs. Continues with the dialog display if either A is pressed or the B button is held. |
| `[wait=*]` | `0x80` | Waits the specified amount of frames to continue with the text. Only accepts **decimal** values. |
| `[font color=*]` | `0x80` | Changes the current font color. Only accepts 1, 2 or 3 as a value.<br>It's also posible to spell `colour` instead of `color` |
| `[pad left=*]` | `0x80` | Pads the line from the **left** side for the specified amount of pixels **in decimal** which accepts values from 0 to 255.<br>The default value is 8.<br>Its effects will be applied on the **next** line. |
| `[pad right=*]` | `0x80` | Pads the line from the **right** side for the specified amount of pixels **in decimal** which accepts values from 0 to 255.<br>The default value is 8.<br>Its effects will be applied on the **next** line. |
| `[pad=*,*]` | `0x80` | Pads the line from **both** sides for the specified amount of pixels **in decimal** which accepts values from 0 to 255.<br>The first value is meant for the **left** side and the second one is meant for the **right** side.<br>The default value for both is 8.<br>Its effects will be applied on the **next** line. |
| `[music=*]` | `0x80` | Changes the current music to the one in the specified value. The value **must** be hexadecimal. |
| `[erase]` | `0x80` | Erases every line of text.
| `[topic] [/topic]` | `0x80` | Changes the topic. 
| `[sprite=*](X,Y,T,P,S)...[/sprite]` | `0x80` | Shows the sprite tiles specified anywhere on the screen.<br>On the first tag you must specify the amount of sprite tiles that will be shown (up to 7F).<br>Between the `[sprite]` tags you specify the OAM attributes of the sprites tiles in the format `(X,Y,T,P,S)`:<br><ul><li>X: X coordinates of the sprite on screen.</li><li>Y: Y coordinates of the sprite on screen.</li><li>T: Tile number for the sprite tile.</li><li>P: [YXPPCCCT](https://smwc.me/367797) properties of the sprite tile. The `PP` bits are unused.</li><li>S: Size of the sprite tile. You can only specify it as `big` or `small` (16x16 or 8x8)</li></ul>Using this tag when there are sprites drawn on screen, it will erase **every** sprite on screen, just as if `[sprite=erase]` were used prior the `[sprite=*]` tag. |
| `[sprite=erase]` | `0x80` | Erases every sprite tile on screen.<br>To make it pleasant to the eyes, the command makes the screen fade to black and then erases the tiles. |
| `[label=*]` | `0x80` | Defines a label in the current position. This tag doesn't increase the insert size of the sprite. |
| `[branch=*]` | `0x80` | Let's the player select one sentence or option from the last 2-5 sentences written and depending on which one is selected, the system will jump to the specified label.<br>You separate each label by a comma and the tool takes care of the needed calculations to make it work.<br>After a value is selected, it will break one line automatically. |
| `[branch2=*]` | `0x80` | Works exactly as the `[branch=*]` tag, except this one doesn't break a line after selecting an option. |
| `[jump=*]` | `0x80` | Jumps to the specified label. |
| `[skip=*]` | `0x80` | Jumps to the specified label if the **start** button is pressed. The label should be before the `[end=*]` tag. |