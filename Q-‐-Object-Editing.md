One of SonLVL-RSDK's core features is its object editing system, used to manage things from rings to monitors to enemies and more. Paired with proper object definitions, objects can be placed, edited, and previewed with useful visualiations and indicators that reflect their in-game behvaiour.

This guide covers object editing in SonLVL-RSDK, from placing objects and editing their properties in the **Objects Tab**, to adding completely new object types through the **Settings Tab**.

> [!WARNING]
> If objects are displayed as question marks (`?`) in the editor, it means their definitions aren't loading correctly. Make sure that you have set up SonLVL-RSDK properly, and that the `SonLVLObjDefs` folder is in the correct place.<br>
> [View the setup guide](https://lavesiime.github.io/guides/sonlvl/install/) for full instructions.

**Example Level Info**  
**Game:** *Sonic 1*  
**Stage:** *Green Hill Zone Act 1*

(some stuff)

### Objects Tab Overview

Give a pic of the Objects Tab, annotate and highlight every button/window, would a keybind list go here?

### Placing Objects

<!--
Overview/Plan: Describe the several ways to place objects
- Drag from the object palette
- Double click to bring up Add Object Menu
- Right click -> Add Object
- Right click -> Add Group of Objects (use a gif to show off these last two)
-->

There are several ways to place objects into a level in SonLVL-RSDK. The easiest way to add an object to a level is to simply drag the object from the Object Palette into the level view. This will apply default properties to the object, if applicable. 

<!-- gif goes here of dragging a few Rings into Green Hill Zone Act 1? -->
![SonLVL-RSDK_zdyVi8pOEy](https://github.com/user-attachments/assets/d28a1378-c618-47bb-94e2-5508cb88659d)


Additionally, there are more advanced options to spawn in objects through right clicking anywhere in the level view. Doing so will bring up the Object Context Menu. From here, the two main buttons of focus are the "Add Object..." and the "Add Group of Objects..." buttons. The former spawns a single object at the position clicked, while the latter button will spawn several, evenly spaced objects. Upon pressing either button, the Add Object form will appear, where you can select which object type to spawn in. Depending on the object selected, a set of presets will be presented on the right as well.

When spawning a group of objects through "Add Group of Objects...", once the object type is selected, then another form will appear, asking for how many objects to spawn and the spacing between them. The "Columns" value will control how sets of objects to spawn in the horizontal direction (or left to right), while the "X Distance" will control how many pixels should be between each of these columns. On the other hand, the "Rows" value will control how many sets of objects to spawn in the vertical direction (or upwards to downwards). After you set the values you want, pressing OK will spawn in the objects.

> [!TIP]
> In order to bring up the Add Object menu, you can also double click in the level view to open it immediately!

<!-- gif goes here of spawning in a Sonic Monitor through the Right Click>Add Object menu, and then spawn in three evenly-spaced rings right after through Right Click>Add Group of Objects in the same gif-->
![SonLVL-RSDK_C0k1uPg67F](https://github.com/user-attachments/assets/bb74b48d-ad6e-4b1d-a5ee-904aebfb5684)

#### Object Grid

Additionally, it can be useful to note SonLVL-RSDK's grid feature. It can be used to help in aligning objects, from aligning them with each other to aligning them with chunk borders. The grid can be managed from the Object Toolstrip bar. The "Show Grid" option (`I` key) controls whether the grid is visible, while the "Snap Objects" (`K` key) button controls whether objects should be snapped to the grid when moving them, regardless of whether the grid is visible or not. The size of the grid is controlled by (to no surprise) the "Grid Size" setting, where it can be set to various powers of 2.

![SonLVL-RSDK_hAKN2yDV47](https://github.com/user-attachments/assets/92aebed2-6f9d-4826-854a-4c301a2618b7)


### Selecting and Modifying Objects

<!--
Overview/Plan: Selecting objects goes here - ways to select them:
- Left click on them
- Start dragging on an empty area and move around the mouse to select several
- Alternatively, select one and hold CTRL to click and select more
-->

In order to change the properties of objects, the objects must first be selected. Objects can be selected by simply clicking them on the editor. Holding the Control key while clicking on an object will allow selecting multiple objects, instead of resetting the current selection. Alternatively, multiple objects can also be selected by clicking the mouse in an empty area and holding the mouse down, dragging it around to select all objects within an area. To move objects, simply click on a selected object and drag it around by using the mouse.

<!-- demo gif showing both selecting objects as well as object movement - select a Monitor, then use the square/drag select to select a handful of rings, and then move all of them together at once. -->

Editing objects:
- Discuss the Properties Sidebar
- Copy/cutting/pasting objects

Deleting objects also goes here. To delete them:
- Select them, and either right click and hit `Delete`, or press the Delete key

### Adding New Object Types

Before an object can be placed into a level, it first must be added to that level’s object list. This section goes over how to do that, using the **Settings tab**.

In order to add a new object type into your level (for example, adding Labyrinth Zone's Goggles into Green Hill), first go to the **Settings tab**. From there, use the Add button underneath the Object List in order to add your new object type into the stage. You

### Tips & Tricks

- Don't forget that SonLVL-RSDK supports undoing (and redoing) changes, so if you accidentally misplace an object or delete something you didn't want to, don't worry! Just press Edit>Undo (`CTRL`+`Z`), and the level will go right back to how it was before!
  - However, do note that in levels with large amounts of complex objects, undo may take a moment sometimes.. apologies!-
- When editing stages, pressing the `Play...` button under the `File` menu (or just pressing the `F5` key) will start the game directly to the stage currently opened in SonLVL-RSDK, as opposed to the Title Screen or Save Select menu. Use this frequently to get a feel for how your level plays!
- If you find yourself frequently switching between the Objects and Foreground tabs when editing the level, don't forget that you can use 
- Tell the user to save frequently?
- Hm.. I guess I'll think of other things to write here as I continue writing this page?
- Useful keybord shortcuts:
  - Collision view:
    - **Q**: Disable collision view
    - **W**: View collision for Path A
    - **E**: View collision for Path B
    - **R**: Toggle collision angle view
  - **T**: Toggle objects above/below high plane.
  - Y/U tile stuff

### Related Pages

- **Layer Editing** (link to page) - Learn how to modify the chunk layouts of levels in the Foreground and Background tabs.
- **Object Definitions** (link to page) - Learn how to write new object definitions, in order to make your custom objects display correctly in SonLVL-RSDK!
