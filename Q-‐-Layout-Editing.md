In the Retro Engine, 16 pixel by 16 pixel "tiles" are constructed together to build up 128 pixel by 128 pixel "chunks." From there, these "chunks" are then pieced together to construct the layout of a stage. This page said placing of chunks - for information on how to _construct_ chunks themselves, refer to the (Art Editing page) [page doesn't exist yet, sorry lol].

**Example Level Info**  
**Game:** *Sonic 1*   
**Stage:** *Green Hill Zone Act 1*

_Layout Editing_ is done from within the **Foreground Tab** and **Background Tab** in SonLVL-RSDK. Although each tab has a handful of unique properties to it, layout editing is generally similar between the two tabs. Namely, there is a singular foreground layer which contains objects, while there are 8 separate background layers, which don't hold objects but have parallax data instead. The foreground layer is unique to the current act opened, while the 8 background layers are shared between all stages in the current stage folder. Beyond this, editing between the two tabs is largely identical.

For more information on editing the objects within the foreground, see [_Object Editing_](../Q-Object-Editing). Alternatively, for information regarding editing the scrolling data in the backgrounds, see [_Parallax Editing_](../Q-Scrolling-Editing).

### Foreground/Background Tab Overview

<img src="https://github.com/user-attachments/assets/214c55ac-6263-496e-a3d3-1b594a64676a" />

The layout of the Foreground and Background tabs is fairly simple. It is split into three main sections:
- The Layer Toolbar, located at the top of the tab, holds some basic controls for the current layer.
- The Chunk List, on the right side of the tab, displays a list of all 512 chunks in the current stage folder. By default, the list is two chunks wide, although it can be resized to fit more or less chunks if desired.
- The main level view, which takes up the majority of the tab space, displays a view of the level.

### Navigating the Level

SonLVL-RSDK offers multiple ways to scroll around and explore the level. These methods are all consistent between the Objects, Foreground, and Background tabs:

- **Scrollbars**<br>
Located underneath and to the right of the level view, there are scrollbars that can be used to move the camera. The bottom scrollbar moves the camera horizontally, while the right scrollbar moves the camera vertically. Each scrollbar's range will automatically change with the current layer size.

- **Mouse Scroll Wheel**<br>
By default, the scroll wheel moves the camera horizontally.
  - Hold **Shift** to make it move the camera vertically, instead.
  - Hold **Ctrl** to increase scroll speed.

- **Middle Mouse Button**<br>
Click and hold the middle mouse button (scroll wheel), and then drag the mouse around to pan the camera freely.

- **Arrow Keys**<br>
The arrow keys move the camera in tile-sized (16-pixel) steps, by default.
  - Hold **Shift** to move in larger, chunk-sized (128-pixel) steps.
  - Hold **Ctrl** to jump to the edge of the level in the pressed direction.

> [!TIP]
> Try each navigation method and use whichever one feels the best for you! They all accomplish the same thing, just in different ways!-

### Placing Chunks

In order to select a chunk, 

### Layer Toolbar

<!-- <img width="660" height="50" alt="image" src="https://github.com/user-attachments/assets/193469ab-b525-46d8-8e08-16782f48008c" /> -->

The _Layout Toolbar_ is located at the top of the Foreground/Background Tabs. 

Additionally, you may notice that its contents differ minorly between the two tabs.


### Foreground Layer Toolbar

<img height="40" src="https://github.com/user-attachments/assets/193469ab-b525-46d8-8e08-16782f48008c" />

In the Foreground Tab, the Layer Toolbar has an added _Display Objects_ option. This controls the visibility of objects within the Foreground Tab.


However, in the Background Tab, the Layer Toolbar is as follows: 

<img height="40" src="https://github.com/user-attachments/assets/e534a8d5-199e-4920-a14e-796b4b4d776b" />



