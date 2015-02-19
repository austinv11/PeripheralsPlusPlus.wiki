The ComputerCraft villagers will randomly trade different ComputerCraft-related items.

## Trades
The following are all of the possible trades given by the ComputerCraft villager
| Function | Returns |
|----------|---------|
|Floppy Disk + 3 Emeralds|Dungeon Disk|
|Basic Computer + 1 Emerald|Advanced Computer|
|Basic Monitor + 1 Emerald|Advanced Monitor|
|Basic Turtle + 1 Emerald|Advanced Turtle|
|Basic Portable Computer + 1 Emerald|Advanced Portable Computer|
|Basic Computer + 2 Emeralds|Basic Turtle|
|Advanced Computer + 2 Emeralds|Advanced Turtle|
|64 Emeralds|Portable Computer|
|Paper + Emerald|ComputerCraft Lore Book|


| Function | Returns | Description |
|----------|---------|-------------|
|getResolution()|_number_ width, _number_ height|Gets the screen resolution of the smart helmet wearer in question|
|sendMessage(_string_ message)|_nil_|Simplified function to easily allow for sending messages to a player's HUD|
|drawString(_string_ message, _number_ x, _number_ y[, _number_ color[, _boolean_ shadow]])|_nil_|Draws a string to a player's HUD|
|drawTexture(_string_ texture, _number_ x, _number_ y[, _number_ width[, _number_ height[, _number_ u[, _number_ v]]]])|_nil_|Draws a rectangle with the passed texture (can be an item/block id or direct resource location)|
|drawRectangle(_number_ x1, _number_ y1, _number_ x2, _number_ y2, _number_ color[, _number_ toColor])|_nil_|Draws a solid colored rectangle, if passed two colors, it will draw the rectangle with a gradient|
|drawHorizontalLine(_number_ x1, _number_ y, _number_ x2, _number_ color)|_nil_|Draws a horizontal line|
|drawVerticalLine(_number_ x1, _number_ y1, _number_ y2, _number_ color)|_nil_|Draws a vertical line|
|sync()|_nil_|Overwrites the player's render stack with the current one **Note:** Clears the current stack|
|clear()|_nil_|Clears the player's render stack **Note:** Clears the current stack|
|add()|_nil_|Adds to the current render stack to the player's one **Note:** Clears the current stack|
|getColorFromRGB(_number_ red, _number_ green, _number_ blue[, _number_ alpha])|_number_ colorValue|Computes a color value from the given rgb (and a) values|