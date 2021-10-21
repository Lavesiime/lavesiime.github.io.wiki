# RetroScript V4 Handbook

<!-- TODO: write an actual intro -->
This is a work-in-progress handbook for RetroScript V4. As such, please note that some things may be incomplete or otherwise lacking.

## Introduction to RSDK and RetroScript

### About RSDK

The Retro Engine Software Development Kit (Retro-Engine or RSDK) is a primarily 2D game engine with many “old-school” graphics effects, including palette-based graphics and functionality akin to “Mode 7” on the SNES. The dubbed the Retro Sonic Engine, the first game made with the RSDK was Retro-Sonic in 2020. Then, the engine was later upgraded in 2021 to be used in Sonic Nexus. RSDKv3, the 3rd version which was previously thought to be RSDKV2, was only used in the Sonic CD (2011) remaster. Then, the engine was then upgraded to RSDKv4, previously thought to be RSDKvB, for the Sonic 1 and 2 mobile remasters and likely the Sonic 3 proof-of-concept, using an updated version of RetroScript with more built-ins. Mania uses RSDKv5, the latest officially used version of RSDK, which uses a transpilable version of RetroScript. Versioning for RSDK has followed the editor’s version since v3. RetroScript remains officially unnamed, though it was previously confused with TaxReciept, which is Retro-Sonic's bytecode.

### About RetroScript

RetroScript V4 is the scripting language used in RSDKV4, or the version of the Retro Engine to first be released in 2013. It is a simple object-oriented language with a somewhat syntax similar to that of Visual Basic or Python. Because of it being a scripting language, it offers many benefits compared to a typical language such like C:

- Scripts are recompiled when a stage is loaded/restarted
  - Changes are incredibly easy to make and test almost instantly
- Specifically designed to create object code, making it easy to create objects

<!-- However, because of this, there are also many drawbacks which can add a challenge for more experienced programmers: -->
As with any programming language, it is important to know the formatting of RetroScript and how the syntax works. Although it is similair to other programming languages, there are also small things to note, such as:

<!-- TODO: Below is incorrect, needs updating. Mainly customvariables point (static values) and int types point (menus) -->

- Line breaks are regarded as the end of a code line
  - Semicolons are only to be used in static variable declarations, using them as a line break will not work
- Custom variables cannot be defined. One must use the temporary built-in variables (discussed later in the handbook)
- There are no data types other than integers. No decimal places (floats) or strings can be stored, except for passing some string constants to some built-in functions
- User-defined functions cannot be passed any parameters. All variables are however kept the same, so it is possible to use the built-in variables as a “passing” method
- You cannot have multiple expressions on one line. For example, A = B + C is invalid, but A = B then A += C is valid (discussed more on the next page)

## Arithmetic

### Mathematics

As previously mentioned, you can only have 1 single arithmetic expression in a line. There can only ever be 1 variable on the right and another on the left. This means that, for complex calculations, each operation must all be done one by one. The list of mathematical arithmetic operators is limited to the following assignment operators:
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
  - `++` - used as `Variable++`, equivalent to `Variable += 1`
  - `--` - used as `Variable--`, equivalent to `Variable -= 1`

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
      - recommended to use `TypeName[objectName]`rather than numerical types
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

<!-- TODO: enum section sounds bad -->

There are also a couple of editor-related events available. They are never called in-game and are only used by external editors, such as RetroED or the official RSDK editor. It is not necessary to have these present in objects, but it is highly recommended.
- `RSDKDraw` - Similar to `ObjectDraw`, used by the program to draw each object
- `RSDKLoad` - Similar to `ObjectStartup`, used by the program to load any assets and sprite frames needed in order to draw the object
<!-- - `RSDKEdit` - Used to set bonus stuff WIP -->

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

RetroScript v4 has 1 preprocessor directive that is available to use. The preprocessor directive format for it is as follows:
- `#platform: [type]` [...] `#endplatform`
This will skip over any lines of code inbetween the two statements if the type does does match what the code is being compiled for.

The types for it are the following

### STANDARD | MOBILE

The only type that truly is for platforms, this is used to differentiate between different platforms the game may be running on. This can be used for things such as handling input, where it's necesary to decide whether to take touchscreen or gamepad input.

It's recommended to use `engine.deviceType` with `RETRO_STANDARD`/`RETRO_MOBILE` instead, as that runs via normal code and will run across different systems correctly, even after compilation.

### SW_RENDERING | HW_RENDERING

For software rendering and hardware rendering, respectively. It is normally not needed to change things based on current renderer, as even mobile phones are now powerful enough to run software rendering. However, these platform flags are still here, just in case.

### USE_F_FEEDBACK | NO_F_FEEDBACK

For whether haptic feedback is enabled or not. Although these exist, there isn't much use to these, either, as there are no haptic feedback functions actually available.

### USE_NETWORKING

Used to determine if RSDK networking is enabled or not. Normally used for multiplayer, although it can also be used for other things.

### USE_DECOMP

A platform flag for code meant to be used specifically for the Retro Engine V4 decompilation. Currently, this is the only public place with the RetroScript V4 compiler, but this platform flag is here in case another compiler comes in the future.

### USE_MOD_LOADER

A platform flag also meant for the Retro Engine V4 decompilation, this one is used set to true if the mod loader is enabled. The mod loader being enabled itself isn't too major of a thing, but it also brings several features of its own which are discussed later in this document.

## Variables

<!-- TODO: for aliases, add something about how object value aliases work and how to access specific slots. also expand on tables, maybe even give them their own section given how complex they are-->

RetroScript v4 has 3 formats for extra variables that are available to use. These use the keywords `public` and `private`. `public` means this variable can be accessed by any script compiled after the current one, while `private` means the variable can only be accessed by the script it was created in. the formats for the variables are as follows:
- `[public]/[private] alias [val] : [name]` - Creates a new alias that gets replaced by `val` on compile time
  - Example: `private alias 1 : myAlias` would make the compiler treat all instances of `myAlias` as simply being the number `1` instead
- `[public]/[private] value [name] = [val];` - Creates a new static variable with the value of `val`. Static variables are not tied to an object and thus should not be used when a value is needed for every instance of an object. Instead, they are regular values that can be accessed the same as any other built-in one
  - Example: `public value myValue = 0;` would create the value `myValue` with a default value of `0` and allow any other objects compiled after this one to access the value
- `[public]/[private] table [name] [values]` [...] `end table` - Creates a new table and fills it up with values from `values`
  - For more information, see below

### Tables

One of RetroScript V4's additions from its V3 counterpart is the addition of tables. The format of a table is described above, with `[values]` holding all the values the table should have, with the end being signified by an `end table` keyword. Values should be separated by either a `,` character or a newline. Having both after an entry will cause an empty entry in between.

To interact with tables, the `[G/S]etTableValue` functions exist. Their arguments are as follows

### GetTableValue(var store, int index, arr array)
- Gets a value from table `array` at position `index` and stores the result in `store`
  - Used for reading from tables

### SetTableValue(int value, int index, arr array)
- Sets the value in table `array` at position `index` to `value`
  - Used for writing to tables

Just like any other language, tables can be used for a variety of purposes. One example can be seen below, where a table is being used to hold frame durations used in the animation of an object.


<table>
<tr>
<td> RetroScript (with custom variables) </td>
</tr>
<tr>
<td>

<!-- Example adapted from SHC 2021 splash screen -->

```cpp
private table Object_dummyTable
	64, 1, 1, 1, 1, 1, 2, 1, 2, 1, 234
end table

event ObjectMain
  GetTableValue(temp0, object.frame, Object_dummyTable)
  object.timer++
  if object.timer == temp0
    object.timer = 0
    object.frame++
  end if
end event
```

</td>
</tr>
</table>

## Audio

Music is in the stored in `ogg` format, with a sample rate of `44100`. In order to use a custom music track during gameplay, all that is needed is for the file to be present in the `Data/Music/` directory. Only one music track can play at a time, but operations such as fading out, stopping, or swapping can be preformed during playback.

### SetMusicTrack(string filePath, int trackID, int loopPoint)

- Takes the music track located at `filePath` and assigns it to ID `trackID` with a loop point of `loopPoint`
- `loopPoint` is track loop point
  - 0 is used to signify no loop, 1 is used to loop from the begining of the track, any other values are the point to loop from in samples
- This will only set the music track to the track ID, it will not play the music
  - In order to play it, `PlayMusic` is needed

### PlayMusic(int trackID)

- Plays the music track loaded into the slot at `trackID`
- `trackID` music information needs to be set with `SetMusicTrack` beforehand, see previous entry

### StopMusic()

- Stops the currently playing music

### PauseMusic()

- Pauses the currently playing music
  - Can be resumed with `ResumeMusic` later

### ResumeMusic()

- Resumes the music formerly paused by `StopMusic`

### SwapMusicTrack(string filePath, int trackID, int loopPoint, int ratio)

- Works similar to `SetMusicTrack()` & `PlayMusic()` but starts at a position based on `ratio`
  - `ratio` is using an `8000`-based value, so `8000` = 1.0 music speed, `4000` = 0.5, etc

### music.volume

- The volume of the currently playing music
  - Can be manipulated in order to fade in/out music

### music.currentTrack

- ID of the currently playing music track
  - Read only, but new music can be played via `PlayMusic`

### music.position

- The position of the currently playing music track
  - Stored in sample number
  - Read only

### engine.bgmVolume

- The master volume for all music
  - Ranges from 0-100
  - Combined with `music.volume` to get the final output volume
- Changing this often is not recommended
  - `music.volume` should be changed, instead

Sound effects are stored in the `wav` format and have to be present in the `Data/SoundFX/` directory. In order to use them during gameplay, they need to be present in either the global sound effects list or the scene-specific sound effects list. Once added, a name can be entered for them in order to use `SFXName`. This isn't necessary, but it's highly recommended. Without a name, sound effects can only be played with numerical ID's.

### PlaySfx(int sfx, int loopCnt)

- Plays SFX `sfx` `loopCnt` times
  - `sfx` is ID of SFX, SFX ID can be found by looking at the by looking at GameConfig + StageConfig
  - Using `SfxName` is recomended

### SetSfxAttributes(int sfx, int loopCnt, int pan)

- Changes the properties of SFX `sfx`
  - `sfx` is ID of SFX, see above for more info
    - Using `SfxName` is recomended
  - `loopCnt` is the amount of times for the sound to loop. Use `-1` in order to leave it unchanged
  - `pan` is how much the sound should be panned. `-100` is to the left, while `100` is to the right. 0 can be used in order to balance it

### StopSfx(int sfx)

- Stops the sound effect `sfx`
  - `sfx` is ID of SFX
  - Using `SfxName` is recomended


### engine.sfxVolume

- The master volume for all SFX
  - Changing this often is not recommended

placeholder stuff pretend there's nothing below here

## Drawing

Sprites are stored in the `gif` format in the `Data/Sprites/` directory.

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

## Palettes

Palettes are stored within the `Data/Palettes/` directory.

<!-- TODO: ClearScreen seems to be wrong -->

| Function/Variable/Alias | Description
|-|-
| `true`<br>`false` | Treated as `1` and `0`, respectively. Recommended for use in `bool`-esque operations
| `music.volume` | Current master volume for music
| `LoadPalette(string filePath, int palID,`<br>`int startPalIndex, int startIndex,`<br>`int endIndex)` | Loads a palette from `Data/Palettes/[filePath]` into `palID` starting from startPalIndex,<br> with a file offset of `startIndex` and reading all colour through to `endIndex`
| `RotatePalette(int palID, int startIndex,`<br>`int endIndex, int right)` | Rotates all colours in `palID` starting from `startIndex` through to `endIndex` left one index<br> if `right` is 0, else rotates one right
| `SetScreenFade(int r, int g, int b, in a)` | Sets a fade out effect based on `r`, `g`, `b` and `a`
| `SetActivePalette(int palID, int`<br>`startLine, int endLine)` | Sets the active palette to `palID` for all lines from `startLine` through to `endLine`
| `SetPaletteEntry(int palID, int index,`<br>`int colour)` | Sets the palette entry in `palID` at `index` to the value of `colour`
| `GetPaletteEntry(int palID, int index,`<br>`int store)`  | Gets the palette entry from `palID` at `index` and stores it in `store`
| `SetPaletteFade(int dstPal, int srcPalA,`<br>`int srcPalB, int blendAmount,`<br>`int startIndex, int endIndex)` | Blends `srcPalA` with `srcPalB` by `blendAmount` amount, starting at palette index<br>`startIndex` and continuing through to `endIndex` and stores the resulting colours in `dstPal`
| `CopyPalette(int srcPal, int srcPalStart,`<br>`int dstPal, int dstPalStart, int count)` | Copies count colours from `srcPal`, starting at `srcPalStart`, to `dstPal`, starting at `dstPalStart`
| `ClearScreen(int index)` | Clears all pixels on screen with the colour from `index` in the active palette

## Object

RetroScript is an object-oriented programming langauge, and as such, code cannot be run from outside an object. `index`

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

## Stages

Stages themselves are unable to have code attached to them, but 

<!-- TODO: a lot get someone else to do this -->

| Function | Description
|-|-
| `LoadStage()` | Loads a stage based on `stage.ListPos` & `stage.ActiveList`
| `stage.listPos` | The stage index in the active stage list<br>Recommended to use `StageName[name]` instead of IDs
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
| `SetLayerDeformation(int deformID,`<br>`int deformA, int deformB, int type,`<br>`int offset, int count)` | Current master volume for music
| `stage.activeLayer[index]` | Drawable layer IDs, with index 0 being the lowest and index 3 being the highest<br>Any layers that are not set with this array or are set to 9 will not be drawn
| `stage.midpoint` | Any active layers above this value will draw only tiles on the high Visual Plane,<br>otherwise they will only draw tiles on the low Visual Plane
| `stage.state` | The stage’s current state
| `STAGE_RUNNING`<br>`STAGE_PAUSED`<br>`STAGE_FROZEN`<br>`STAGE_2P` | Stage state IDs
| `stage.playerListPos` | The current player ID, based on the gameconfig’s player list
| `stage.debugMode ` | Determines if debug mode is active or not
| `stage.entityPos` | The current slotID of the object being run, same as `object.entityPos`
| `GetTileLayerEntry(var store,`<br>`int layer, int chunkX, int chunkY)` | Gets the `chunkID` of the chunk at `chunkX`, `chunkY` on tileLayer `layer` and stores it in `store`
| `SetTileLayerEntry(int value,`<br>`int layer, int chunkX, int chunkY)` | Sets the `chunkID` of the chunk at `chunkX`, `chunkY` on tileLayer `layer` and sets the index to `value`
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music

## Menus

Menus are primarily used to display large amounts of text. The font is locked to an 8x8 size, with there being no way to change it. Custom fonts are loaded via `LoadSpriteSheet()`. Text positions are the same as the default system font found in `Data/Game/SystemText.gif`.

Although unconventional, menus can also be used to load raw data which can then be read from via `GetTextInfo()`.

| Function | Description
|-|-
| `MENU_1`<br>`MENU_2` | Menu IDs for menu parameters
| `menu1.Selection`<br>`menu2.Selection` | Current row selection for `MENU_1` and `MENU_2`, respectively
| `LoadTextFile(int menu, string filePath)` | Loads the file `filePath` and adds it to `menu`. File path is from executable directory, or `Data/..`
| `SetupMenu(int menu, int rowCount,`<br>`int selectionCount, int alignment)` | Sets up `menu` with `rowCount` rows, `selectionCount` active selections<br>and aligning to `alignment`, with `0` being left alignment, `1` being right alignment, and `2` being center alignment
| `AddMenuEntry(int menu, string text, int highlightEntry)` | Adds a menu entry to `menu` with the contents of `text` and highlighting it if `highlightEntry` is true
| `EditMenuEntry(int menu, string text, int rowID, int highlightEntry)` | Edits the menu entry in `menu` at row `rowID` to change its contents to `text` and highlighting it if `highlightEntry` is true
| `GetTextInfo(var store, int menu, int type, int index,`<br>`int offset)` | Gets the data of `type` from `menu` at row `index` and stores it in `store`<br>`offset` is only used if `type` is `TEXTINFO_TEXTDATA`
| `TEXTINFO_TEXTDATA`<br>`TEXTINFO_TEXTSIZE`<br>`TEXTINFO_ROWCOUNT` | Types of data that can be fetched via `GetTextInfo()`
| `DrawMenu(int menu, int XPos, int YPos)` | Draws `menu` to `XPos` & `YPos` using screen-space, or relative to the screen
| `GetVersionNumber(int menu, int highlight)` | Adds the game's version number as text to `menu`, highlighted if `highlight` is true

## Engine

| Function/Variable/Alias | Description
|-|-
| `engine.state` | The current engine game loop state, can be set to `2` or `RESET_GAME` to restart the game
| `engine.language` | The language the engine is actively using
| `engine.onlineActive` | Whether or not online functionality is enabled for the engine
| `engine.trialMode` | Whether or not the game is built as a “trial version”<br>Normally false
| `engine.deviceType` | The current device type the game is currently running on
| `RETRO_STANDARD`<br>`RETRO_MOBILE` | Values for `engine.deviceType`
| `music.volume` | Current master volume for music

## Misc

Things that don't really fit into any other category but are still nonetheless very important.

| Function | Description
|-|-
| `temp0`<br>`temp1`<br>`temp2`<br>`...`<br>`temp6`<br>`temp7` | Temporary values used to store things operations
| `arrayPos0`<br>`arrayPos1`<br>`...`<br>`arrayPos5`<br>`arrayPos6`<br>`arrayPos7` | Variables used for storing indexes to be used with arrays
| `checkResult` | A value that some functions set as the resulting value<br>Can be used with all sorts of arithmetic
| `TypeName[name]` | Use this to get the ID of an Object based on its name<br>EX: `Player Object` has an ID of 1 in Sonic 1, so using `TypeName[Player Object]` would be the same as using `1`
| `PlayerName[name]` | Use this to get the ID of a Player based on its name<br>EX: `SONIC` has an ID of 0 in Sonic 1, so using `PlayerName[SONIC]` would be the same as using `0`
| `AchievementName[name]` | Use this to get the ID of an Achievement based on its name<br>EX: `Ring King` has an ID of 4 in Sonic 1, so using AchievementName[Ring King] would be the same as using 4
| `Print(message, bool isInt, bool addNewLine)` | Prints a message to the console & the log. If `isInt` is set then `message`will be treated as an int,<br>otherwise it will be treated as a string. If ` addNewLine` is set a `\n` character<br>will be added to the end of the message when printed.
| `ReadSaveRAM()` | Reads the contents of the save file and stores it into `SaveRAM`
| `WriteSaveRAM()` | Writes the contents of `SaveRAM` to the save file
| `saveRAM[index]` | An array of data capable set with `ReadSaveRAM()` and saved with `WriteSaveRAM()`
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music

