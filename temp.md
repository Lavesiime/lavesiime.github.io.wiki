# RetroScript V4 Handbook

<!-- TODO: write an actual intro -->
This is a work-in-progress handbook for RetroScript V4. As such, please note that some things may be incomplete or otherwise lacking.

## Introduction to RSDK and RetroScript

### About RSDK

The Retro Engine Software Development Kit (Retro-Engine or RSDK) is a primarily 2D game engine with many “old-school” graphics effects, including palette-based graphics and functionality akin to “Mode 7” on the SNES. RSDKv3, the 3rd version which was previously thought to be RSDKV2, was only used in the Sonic CD (2011) remaster. Then, the engine was then upgraded to RSDKv4, previously thought to be RSDKvB, for the Sonic 1 and 2 mobile remasters and likely the Sonic 3 proof-of-concept, using an updated version of RetroScript with more built-ins. Mania uses RSDKv5, the latest officially used version of RSDK, which uses a transpilable version of RetroScript. Versioning for RSDK
has followed the editor’s version since v3. RetroScript remains officially unnamed, though it was previously confused with TaxReciept, which was Retro-Sonic's bytecode.

### About RetroScript

RetroScript’s syntax is similar to that of Visual Basic or Python. It does not use semicolons or braces and instead uses line breaks to mark expression endings. Because of it being a scripting language, it offers many benefits compared to a typical language such like C:

- Scripts are recompiled when a stage is loaded/restarted
  - Changes are incredibly easy to make and test almost instantly
- Specifically designed to create object code, making it easy to create objects

However, because of this, there are also many drawbacks which add a challenge to more experienced programmers:

<!-- TODO: Below is incorrect, needs updating. Mainly first point (static values) and second point (menus) -->

- Custom variables cannot be defined. One must use the temporary built-in variables (discussed later in the handbook)
- There are no data types other than integers. No decimal places (floats) or strings can be stored, except for passing some string constants to some built-in functions
- User-defined functions cannot be passed any parameters. All variables are however kept the same, so it is possible to use the built-in variables as a “passing” method
- You cannot have multiple expressions on one line. For example, A = B + C is invalid, but A = B then A += C is valid (discussed more on the next page)

## Arithmetic

### Mathematics

As previously mentioned, you cannot have more than 1 arithmetic expression in one line and they all must be done one by one. There can only ever be 1 variable on the right and another on the left. Because of this, the list of mathematical arithmetic operators is limited to the following assignment operators:
- `=` - regular assignment
- 4-function
  - `+=` -- addition
  - `-=` - subtraction
  - `*=` - multiplication
  - `/=` - division, rounding down (flooring)
  - `%=` - division, remainder (modulo)
- Bit math
  - `<<=` - shift left
  - `>>=` - shift right
  - `&=` - AND
  - `|=` - OR
  - `^=` - XOR
- Unary
  - `++` - used as Variable++, equivalent to Variable += 1
  - `--` - used as Variable--, equivalent to Variable -= 1

### Examples

<table>
<tr>
<td> Pseudo-code </td> <td> RetroScript (with custom variables) </td>
</tr>
<tr>
<td>

```cpp
i = 0;
j = 15;
i++; //i is 1
i = j + 2; //i is 17
```

</td>
<td>

```cpp
i = 0
j = 15
i++ //i is 1
i = j //i is 15
i += 2 //i is 17
```

</td>
</tr>
<tr>
<td>
</td>
<td>
</td>
</tr>
<tr>
<td>

```cpp
x = 19;
y = 3;
d = 5;
x -= d-- //x subtracted by 4
y -= d-- //y subtracted by 4
//d is already 3
```

</td>
<td>

```cpp
x = 19
y = 3
d = 5
d--
x -= d //x subtracted by 4
y -= d //y subtracted by 4
d-- //d is now 3
```

</td>
</tr>
</table>

## Conditionals and Statements

### Control Statements

Since RetroScript does not use braces, there are specific keyword pairs that get used, along with small specifics for each:
- If statements:
  - `if [statement]` - `[statement]` is a single boolean expression
  - `else`
  - `endif` - use as the “ending brace”
  - **There is no such thing as a direct else-if in RetroScript**. To achieve an else-if, one must make a new if statement on a new line and close it properly
- While statements:
  - `while [statement]` - `[statement]` is a single boolean expression as shown above
  - `loop` - use as the “ending brace”
- Switch statements:
  - `switch [variable]` - `[variable]` is the variable to check for
  - `case [int/alias]` - `[int/alias]` is an integer or alias to check if the variable is equal to
  - `endswitch` - use as the “ending brace”
  - Switches behave similarly as they do in C; `default` is optional and `break` is used in cases to stop fallthrough
- Foreach statements:
  - `foreach (objectType, store, type)`
    - iterates every object of type `objectType` and sets `store` to the object’s slotID
      - recomended to use `TypeName[objectName]`rather than numerical types
      - object type can be `0` go through all objects
    - `type` is either `ALL_ENTITIES` or `ACTIVE_ENTITIES`
  - `next` - use as the “ending brace"

### Boolean Logic

Boolean operation is also possible but can only be used in control statements, and thus why they are in this section. There is no such boolean “or” or boolean “and” operator (|| and && respectively). The list of operators are as follows:
- `==` - equal to (not = on its own)
- `>` - greater than
- `>=` - greater than or equal to
- `<` - less than
- `<=` - less than or equal to
- `!=` - not equal to

There are, however, some functions that you can use to assign variables boolean expressions:
- `CheckEqual(A, B)`
- `CheckNotEqual(A, B)`
- `CheckGreater(A, B)`
- `CheckLower(A, B)`

All these set CheckResult to either 0 or 1 based on the result of the function, which can later be checked and ORed/ANDed with. An example can be seen below

### Examples

<table>
<tr>
<td> Pseudo-code </td> <td> RetroScript (with custom variables) </td>
</tr>
<tr>
<td>

```cpp
if (x == 0) {
     y = 15;
     z = 3;
} else {
     y = 3;
     z = 15;
}
```

</td>
<td>

```cpp
if x == 0
     y = 15
     z = 3
else
     y = 3
     z = 15
end if
```

</td>
</tr>
<tr>
<td>
</td>
<td>
</td>
</tr>
<tr>
<td>

```cpp
if ((x == 1) || (y == 2) || (z == 3)) {
     a = 7;
}
```

</td>
<td>

```c
CheckEqual(x, 1)
temp0 = checkResult
CheckEqual(y, 2)
temp0 |= checkResult
CheckEqual(z, 3)
temp0 |= checkResult
if temp0 == true
     a = 7
end if
```

</td>
</tr>
<tr>
<td>
</td>
<td>
</td>
</tr>
<tr>
<td>

```cpp
while (x < 10) {
     x++;
     if (y == 5) break;
}
```

</td>
<td>

```cpp
while x < 10
     x++
     if y == 5
          break
      end if
loop
```

</td>
</tr>
<tr>
<td>
</td>
<td>
</td>
</tr>
<tr>
<td>

```cpp
switch (x) {
case 1:
case 2:
     y++;
case 3:
     x++;
     break;
default:
     z++;
     break;
}
```

</td>
<td>

```cpp
switch x
case 1
case 2
     y++
case 3
     x++
     break
default
     z++
     break
endswitch
```

</td>
</tr>
</table>

## Events and Functions

### Events

Events are easily thought of as “default functions” and are all called periodically during gameplay. To define events, you can use `event [name]` as the start and `end event` as the “closing brace”. The definable game events are as follows:
- `ObjectMain` - Called once every frame per object if priority allows for it, see priority notes
- `ObjectDraw` - Called once every frame per object if priority allows for it, see priority notes. The ordering is based on the value of `object.drawOrder`
- `ObjectStartup` - Called once per object type and once when the stage loads. Used for loading assets and sprite frames

There are also a couple of editor-related events available. They are never called in-game and are only used by external editors, such as RetroED or the official RSDK editor. It is not necessary to have these present in objects, but it is highly recommended.
- `RSDKDraw` - Similar to `ObjectDraw`, used by the program to draw each object
- `RSDKLoad` - Similar to `ObjectStartup`, used by the program to load any assets and sprite frames needed in order to draw the object

### Functions

Custom functions are defined by using `function [name]` to start a function and `end function` as the “closing brace.” Functions can be forward declared using the preprocessor directive `reserve function [name]`. To call functions, you use `CallFunction([name])`. This means functions cannot have built in parameters, but there are ways to get around it as seen in the example below. `return` can be used to preemptively end a function.

### Examples

<table>
<tr>
<td> Pseudo-code </td> <td> RetroScript (with custom variables) </td>
</tr>
<tr>
<td>

```cpp
MyFunc(y);

ObjectMain() {
     x = 5; // x is 5
     MyFunc(x) // Pass x (not it’s value)
     // x is 7
}

MyFunc(y) {
     x += 2; //Increase x by 2
     return;
     x += 5; // This line doesn’t hit
}
```

</td>
<td>

```cpp
reserve function MyFunc

event ObjectMain
     x = 5
     CallFunction(MyFunc)
     // x is 7
end event

function MyFunc
     x += 2
     return
     x += 5 // This line doesn’t hit
end function
```

</td>
</tr>
</table>

## Preprocessor Directives

<!-- TODO: could probably look better -->

RetroScript v4 has 1 preprocessor directive that is available to use. this preprocessor directives are as follows:
- `#platform: [type]` [...] `#endplatform` - Skips over lines of code if type does not match with what the bytecode is being compiled for. `[type]` can be:
  - `STANDARD` or `MOBILE`
  - `SW_RENDERING` or `HW_RENDERING`
  - `USE_F_FEEDBACK` or `NO_F_FEEDBACK`
  - `USE_NETWORKING`
  - `USE_DECOMP`
  - `USE_MOD_LOADER`

## Variables

<!-- TODO: for aliases, add something about how object value aliases work and how to access specific slots. also expand on tables, maybe even give them their own section given how complex they are-->

RetroScript v4 has 3 formats for extra variables that are available to use. These use the keywords `public` and `private`. `public` means this variable can be accessed by any script compiled after the current one, while `private` means the variable can only be accessed by the script it was created in. the formats for the variables are as follows:
- `[public]/[private] alias [val] : [name]` - Creates a new alias that gets replaced by `val` on compile time
  - Example: `private alias 1 : myAlias` would make the compiler treat all instances of `myAlias` as simply being the number `1` instead.
- `[public]/[private] value [name] = [val]` - Creates a new static variable with the value of `val`. Static variables are not tied to an object and thus should not be used when a value is needed for every instance of an object. Instead, they are regular values that can be accessed the same as any other built-in one.
  - Example: `public value myValue = 0` would create the value `myValue` with a default value of `0` and allow any other objects compiled after this one to access the value.
- `[public]/[private] table [name] [values]` [...] `end table` - Creates a new table and fills the table with any values it reads until it hits the `end table` keyword. Values should be separated by either a `,` character or a newline. Having both after an entry will cause an empty entry in between.

## Built-ins

### Audio

| Function/Variable | Description
|-|-
| `music.volume` | Current master volume for music
| `music.currentTrack` | Currently playing music track ID. Read only, but can be changed with `PlayMusic()`
| `music.position` | Position of currently playing music
| `engine.bgmVolume` | BGM volume (ranges from 0-100), combined with music.volume to get the final output volume
| `engine.sfxVolume` | Sound FX Volume (ranges from 0-100)
| `SetMusicTrack(string filePath,`<br>` int trackID, int loopPoint)` | Loads the ogg music file `from Data/Music/[filePath]` into the `trackList` slot `trackID`,<br> with a loop point of loopPoint (0 = no loop, 1 = loop from start, anything else is the sample to loop from)
| `PlayMusic(int trackID)` | Plays the music track loaded into the slot `trackID`
| `StopMusic()` | Stops the music track currently playing
| `PauseMusic()` | Pauses the music track currently playing
| `ResumeMusic()` | Resumes the music track previously paused by PauseMusic()
| `SwapMusicTrack(string filePath,` <br> `int trackID, int loopPoint, int ratio)` | Works similar to `SetMusicTrack()` & `PlayMusic()` but starts at a position based on `ratio`.<br> ratio is using an `8000`-based value, so `8000` = 1.0 music speed, `4000` = 0.5, etc. Normally used for speed shoes
| `SfxName[name]` | This can be used to get the ID of an SFX based on its name <br>(e.x `Jump.wav` has an sfxID of 0, so using SfxName[Jump] would be the same as using 0)
| `PlaySfx(int sfx, int loopCnt)` | Plays the sfx with index of sfx in gameconfig + stageconfig `loopCnt` times<br>(recommended to use `SfxName[]`)
| `StopSfx(int sfx)` | Stops the sfx with index of `sfx` in gameconfig + stageconfig<br>(recommended to use `SfxName[]`)
| `SetSfxAttributes(int sfx,`<br>`int loopCnt, int pan)` | Sets the amount of times for `sfx` to loop `loopCnt` times (-1 to leave it unchanged) and the panning of sfx to pan<br>(-100 to 100 for left to right, with 0 being balanced)<br>(recommended to use `SfxName[]`)

### Drawing

| Function | Description
|-|-
| `LoadSpriteSheet(string path)` | Loads a spritesheet from `Data/Sprites/[path]` and sets `object.spriteSheet` to this sheet’s ID
| `RemoveSpriteSheet(string path)` | Removes the sheet `path` from memory, provided it exists
| `SpriteFrame(int pivotX, int pivotY,`<br>`int width, int height, int sprX, int sprY)` | Creates a spriteframe with the specified values<br>`pivotX` and `pivotY` are where the center of the sprite is<br>`width` and `height` are how wide and tall the sprite is<br>`sprX` and `sprY` are where the sprite is on the sprite sheet
| `EditFrame(int frame, int pivotX,` <br>`int pivot, int width, int height,`<br>`int sprX, int sprY)` | Changes spriteframe `frame` to use the new values
| `DrawSprite(int frame)` | Draws sprite `frame` at the object’s X and Y position
| `DrawSpriteXY(int frame, int XPos,`<br> `int YPos)` | Draws sprite `frame` to the specified X and Y position using world-space<br>(`0, 0` is top left, `0, 0x10000` is 1px to the right)
| `DrawSpriteScreenXY(int frame, int XPos,`<br>`int YPos)` | Draws sprite frame to the specified X and Y position using screen-space<br>(`0, 0` is top left, `0, 1` is 1 px to the right, etc)
| `DrawSpriteFX(int frame, int fx,`<br>`int XPos, int YPos)` | Draws sprite `frame` at the object’s X and Y position using the specified FX mode<br>See below for a list of the various FX effects
| `DrawSpriteScreenFX(int frame, int fx,`<br>`int XPos, int YPos)` | Draws sprite frame to the specified X and Y position using world-space and the specified FX mode
| `FX_SCALE`<br>`FX_ROTATE`<br>`FX_ROTOZOOM`<br>`FX_FLIP`<br>`FX_INK` | IDs to be used for `DrawSprite(Screen)FX`<br>`FX_SCALE` allows for sprite scaling<br>`FX_ROTATE` allows for sprite rotation<br>`FX_ROTOZOOM` allows for sprite scaling & rotation at the same time<br>`FX_FLIP` allows for sprite flipping<br>`FX_INK` allows for different effects at once, see the INK_ section for more details
| `DrawTintRect(int XPos, int YPos,`<br>`int width, int height)` | Draws a tint rectangle with a size of `width` and `height` at `XPos` and `YPos` relative to screen-space
| `DrawNumbers(int startingFrame, int XPos,`<br> `int YPos, int value, int digitCnt,`<br>`int spacing, int showAllDigits)` | Draws values using startingFrame as the starting point at `XPos` & `YPos` (screen-space),<br>with spacing pixels between each frame. <br> Will only draw valid digits (or digitCnt digits if number is exceeded) if showAllDigits is 0, <br>otherwisedigitCnt digits will be drawn, with extras being 0
| `DrawActName(int startingFrame, int XPos,` <br>` int YPos, int align, int unknown,`<br> `int unknown2, int spacing)` | Draws the loaded stage’s act name using 26 frames starting from startingFrame <br> (only uppercase english letters are supported), at `XPos` & `YPos` (screen-space),<br>using alignment to determine where the text center is (0 = left, 1 = middle, 2 = right), <br>with spacing pixels between each letter
| `DrawRect(int XPos, int YPos, int width,`<br> `int height, int R, int G, int B, int A)` | Draws a rect with a size of `width` and `height` at `XPos` & `YPos` (screen-space), <br> with a colour of `R`, `G`, `B` and with an alpha of `A`
| `LoadAnimation(string filePath)` | Loads the animation at `Data/Animations/[filePath]` for the object to use
| `DrawObjectAnimation()` | Draws the object at its `XPos` and `YPos` based on the<br>loaded animation and `object.frame`/`object.animation`
| `AddDrawListEntityRef(int layer,`<br>`int objectPos)` | Adds `objectPos` to the drawList `layer`
| `SetDrawListEntityRef(int value,`<br> `int layer, int objectPos)` | Sets the value in drawList `layer` at `objectPos` to the value of `value`
| `GetDrawListEntityRef(var store,`<br> `int layer, int objectPos)` | Gets the value in drawList `layer` at `objectPos` and stores it in `store`
| `ClearDrawList(int layer)` | Removes all entries in drawList `layer`
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music

### Palettes

<!-- TODO: ClearScreen seems to be wrong -->

| Function/Variable/Alias | Description
|-|-
| `true`<br>`false` | Treated as `1` and `0`, respectively. Recomended for use in `bool`-esque operations
| `music.volume` | Current master volume for music
| `LoadPalette(string filePath, int palID,`<br>` int startPalIndex, int startIndex,`<br>` int endIndex)` | Loads a palette from `Data/Palettes/[filePath]` into `palID` starting from startPalIndex,<br> with a file offset of `startIndex` and reading all colour through to `endIndex`
| `RotatePalette(int palID, int startIndex,`<br>` int endIndex, int right)` | Rotates all colours in `palID` starting from `startIndex` through to `endIndex` left one index<br> if `right` is 0, else rotates one right
| `SetScreenFade(int r, int g, int b, in a)` | Sets a fade out effect based on `r`, `g`, `b` and `a`
| `SetActivePalette(int palID, int`<br>`startLine, int endLine)` | Sets the active palette to `palID` for all lines from `startLine` through to `endLine`
| `SetPaletteEntry(int palID, int index,`<br>`int colour)` | Sets the palette entry in `palID` at `index` to the value of `colour`
| `GetPaletteEntry(int palID, int index,`<br>`int store)`  | Gets the palette entry from `palID` at `index` and stores it in `store`
| `SetPaletteFade(int dstPal, int srcPalA,`<br>`int srcPalB, int blendAmount,`<br>`int startIndex, int endIndex)` | Blends `srcPalA` with `srcPalB` by `blendAmount` amount, starting at palette index<br>`startIndex` and continuing through to `endIndex` and stores the resulting colours in `dstPal`
| `CopyPalette(int srcPal, int srcPalStart,`<br>`int dstPal, int dstPalStart, int count)` | Copies count colours from `srcPal`, starting at `srcPalStart`, to `dstPal`, starting at `dstPalStart`
| `ClearScreen(int index)` | Clears all pixels on screen with the colour from `index` in the active palette

### Object

<!-- TODO: a lot get someone else to do this -->

| Function | Description
|-|-
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music

### Stages

<!-- TODO: a lot get someone else to do this -->

| Function | Description
|-|-
| `LoadStage()` | Loads a stage based on `stage.ListPos` & `stage.ActiveList`
| `stage.listPos` | The stage index in the active stage list<br>Recomended to use `StageName[name]` instead of IDs
| `stage.activeList` | The active stage list to load stages from
| `stage.listSize[index]` | The amount of stages that are in stage list `index`. Uses current stage list if no `index` given
| `StageName[name]` | Use this to get the ID of a Stage based on its name<br>EX: `GREEN HILL ZONE 1` has an stgID of 0 in Sonic 1, so using `StageName[GREEN HILL ZONE 1]` would be the same as using `0`<br><br>Note that `StageName` only reads the list `stage.activeList` is set to, so setting `stage.activeList` to<br>`SPECIAL_STAGE` and doing `StageName[GREEN HILL ZONE 1]` would be invalid because<br>`GREEN HILL ZONE 1` isn't on the special stage list, only the regular stage list
| `PRESENTATION_STAGE`<br>`REGULAR_STAGE`<br>`BONUS_STAGE`<br>`SPECIAL_STAGE` | IDs for the 4 stage lists that can be used to store stages<br>Meant to be used with `stage.activeList` and `stage.listSize`
| `stage.minutes`<br>`stage.seconds`<br>`stage.milliSeconds` | Timer values for the current stage<br> These are automatically set for you if `stage.TimeEnabled` is `true`
| `stage.timeEnabled ` | Determines whether the timer should increase or not
| `stage.pauseEnabled` | Determines whether or not the player should be able to pause the game
| `stage.curXBoundary1`<br>`stage.curXBoundary2`<br>`stage.curYBoundary1`<br>`stage.curYBoundary2` | The stage’s main camera boundaries, the camera will not go beyond these
| `stage.newXBoundary1`<br>`stage.newXBoundary2`<br>`stage.newYBoundary1`<br>`stage.newYBoundary2` | The stage’s other camera boundaries, the camera will not go beyond these,<br>however these are used when setting new camera boundaries
| `stage.deformationData0[index]`<br>`stage.deformationData1[index]`<br>`stage.deformationData2[index]`<br>`stage.deformationData3[index]` | The layer deformation data arrays<br>0 & 1 are used for the FG Layer (0 being for above water, 1 being for below water),<br>while 2 & 3 are used for BG Layers (2 being for above water, 3 being for below water)
| `SetLayerDeformation(int deformID, int`<br>`deformA, int deformB, int type,`<br>`int offset, int count)` | Current master volume for music
| `stage.activeLayer[index]` | Drawable layer IDs, with index 0 being the lowest and index 3 being the highest<br>Any layers that are not set with this array or are set to 9 will not be drawn
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music


### Misc

Things that don't really fit into any other category but are still nonetheless very important.

| Function | Description
|-|-
| `temp0`<br>`temp1`<br>`temp2`<br>`...`<br>`temp7` | Temporary values used to store things operations
| `arrayPos0`<br>`arrayPos1`<br>`...`<br>`arrayPos5`<br>`arrayPos6`<br>`arrayPos7` | Variables used for storing indexes to be used with arrays
| `checkResult` | A value that some functions set as the resulting value<br>Can be used with all sorts of arithmetic
| `TypeName[name]` | Use this to get the ID of an Object based on its name<br>EX: `Player Object` has an ID of 1 in Sonic 1, so using `TypeName[Player Object]` would be the same as using `1`
| `PlayerName[name]` | Use this to get the ID of a Player based on its name<br>EX: `SONIC` has an ID of 0 in Sonic 1, so using `PlayerName[SONIC]` would be the same as using `0`
| `AchievementName[name]` | Use this to get the ID of an Achievement based on it’s name<br>EX: `Ring King` has an ID of 4 in Sonic 1, so using AchievementName[Ring King] would be the same as using 4

