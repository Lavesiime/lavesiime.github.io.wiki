# RetroScript V4 Handbook

<!-- TODO: write an actual intro -->
A handbook for RetroScript V4, please note that some things may be incomplete or otherwise lacking information.

## Introduction to RSDK and RetroScript

### About RSDK

The Retro Engine Software Development Kit (Retro-Engine or RSDK) is a primarily 2D game engine with many “old school” graphics effects, including palette-based graphics and functionality akin to “Mode 7” on the SNES. RSDKv3, the 3rd version which was previously thought to be RSDKV2, was only used in the Sonic CD (2011) remaster. Then, the engine was then upgraded to RSDKv4, previously thought to be RSDKvB, for the Sonic 1 and 2 mobile remasters and likely the Sonic 3 proof-of-concept, using an updated version of RetroScript with more built-ins. Mania uses RSDKv5, the latest officially used version of RSDK, which uses a transpilable version of RetroScript. Versioning for RSDK
has followed the editor’s version since v3. RetroScript remains officially unnamed, though it was previously confused with TaxReciept, which was Retro-Sonic bytecode.

### About RetroScript

RetroScript’s syntax is like that of Visual Basic. It does not use semicolons or braces and instead uses line breaks to mark expression endings. Because of it being a scripting language, it offers many benefits compared to a typical language such like C:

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
x -= --d //x subtracted by 4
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
  - Switches behave similarly as they do in C; default is optional and break is used in cases to stop fallthrough
- Foreach statements:
  - `foreach (TypeName[objectName], store, type)`
    - iterates every object of type `TypeName[objectName]` and sets store to the object’s slotID
      - object type can be `0` go through all objects
    - `type` is either `ALL_ENTITIES` or `ACTIVE_ENTITIES`
  - next - use as the “ending brace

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

All these set CheckResult to either 0 or 1 based on the result of the function, which can later be checked and ORed/ANDed with.

### Examples

<!-- TODO: this looks scary fix it -->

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

```cpp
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
- `ObjectMain` - Called once every frame per object if priority allows for it [see priority notes]
- `ObjectDraw` - Called once every frame per object if priority allows for it [see priority notes]. The ordering is based on the value of `object.drawOrder`
- `ObjectStartup` - Called once per object type and once when the stage loads. Used for loading assets and sprite frames

There are also a couple of editor-related events available. They are never called in-game and are only used by external editors, such as RetroED or the official RSDK editor. It is not necessary to have these present in objects, but it is highly recommended.
- `RSDKDraw` - Similar to `ObjectDraw`, used by the program to draw each object
- `RSDKLoad` - Similar to `ObjectStartup`, used by the program to load any assets and sprite frames needed in order to draw the object

### Functions

Custom functions are defined by using `function [name]` to start a function and `end function` as the “closing brace.” Functions can be forward declared using the preprocessor directive `reserve function [name]`. To call functions, you use `CallFunction([name])`, which means functions cannot have built in parameters, but there are ways to get around it in the example below. `return` can be used to preemptively end a function.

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
     y += 2; //Increase x by 2
     return;
     y += 5; // This line doesn’t hit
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
- `#platform: [type]` [...] `#endplatform` - Skips over lines of code if type does not match with what the bytecode is being compiled for. `type` can be:
  - `STANDARD` or `MOBILE`
  - `SW_RENDERING` or `HW_RENDERING`
  - `USE_F_FEEDBACK` or `NO_F_FEEDBACK`
  - `USE_NETWORKING`
  - `USE_MOD_LOADER`

## Variables

<!-- TODO: for aliases, add something about how object value aliases work and how to access specific slots. also expand on tables, maybe even give them their own section -->

RetroScript v4 has 3 formats for extra variables that are available to use. These use the keywords `public` and `private`. `public` means this variable can be accessed by any script compiled after the current one, while `private` means the variable can only be accessed by the script it was created in. the formats for the variables are as follows:
- `[public]/[private] alias [val] : [name]` - Creates a new alias that gets replaced by `val` on compile time
  - Example: `private alias 1 : myAlias` would make the compiler treat all instances of `myAlias` as simply being the number `1` instead.
- `[public]/[private] value [name] = [val]` - Creates a new static variable with the value of `val`. Static variables are not tied to an object and thus should not be used when a value is needed for every instance of an object. Instead, they are regular values that can be accessed the same as any other built-in one.
  - Example: `public value myValue = 0` would create the value `myValue` with a default value of `0` and allow any other objects compiled after this one to access the value.
- `[public]/[private] table [name] [values]` [...] `end table` - Creates a new table and fills the table with any values it reads until it hits the `end table` keyword. Values should be separated by either a `,` character or a newline. Having both after one entry will cause an empty entry in between.

## Built-ins

### Audio

| Function/Variable/Alias | Description
|-|-
| `music.volume` | Current master volume for music
| `music.currentTrack` | Currently playing music track ID. Read only, but can be changed with `PlayMusic()`
| `music.position` | Position of currently playing music
| `engine.bgmVolume` | BGM volume (ranges from 0-100), combined with Music.Volume to get the final output volume
| `engine.sfxVolume` | Sound FX Volume (ranges from 0-100)
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music
| `music.volume` | Current master volume for music


