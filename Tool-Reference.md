<h2>GTE Tool Set Routines</h2>
<p>To introduce you to the capabilities of the GTE Tool Set the routines are grouped by function and briefly described in Table 1. These routines are described in detail later where they are separated into housekeeping routines (discussed in routine number order) and the rest of the GTE Tool Set routines (discussed in alphabetical order).</p>

<table class="intro">
<tbody><tr><th colspan="2">Table 1</th></tr>
  <tr><th colspan="2" style="font-weight: normal;">GTE Tool Set routines and their functions</th></tr>
  <tr class="intro_header"><th>Routine</th><th>Description</th></tr>
 
  <tr><th colspan="2">Housekeeping Routines</th></tr>
  <tr><td>GTEBootInit</td><td>Initializes the GTE Tool Set; called only by the Tool Locator — must not be called by an application</td></tr>
  <tr><td>GTEStartUp</td><td>Starts up the GTE Tool Set for use by an application</td></tr>
  <tr><td>GTEShutDown</td><td>Shuts down the GTE Tool Set when an application quits</td></tr>
  <tr><td>GTEVersion</td><td>Returns the version number of the GTE Tool Set</td></tr>
  <tr><td>GTEReset</td><td>Resets the GTE Tool Set; called only when the system is reset — must not be called by an application</td></tr>
  <tr><td>GTEStatus</td><td>Indicates whether the GTE Tool Set is active</td></tr>
 
  <tr><th colspan="2">Sprite Routines</th><th></th></tr>
  <tr><td>GTECreateSpriteStamp</td><td>Creates a sprite stamp from the tile set</td></tr>
  <tr><td>GTEAddSprite</td><td>Add a active sprite to the scene</td></tr>
  <tr><td>GTEMoveSprite</td><td>Changes a sprite's location</td></tr>
  <tr><td>GTEUpdateSprite</td><td>Changes a sprite's tile set</td></tr>
  <tr><td>GTERemoveSprite</td><td>Removes a sprite from the scene</td></tr>

  <tr><th colspan="2">Tile Routines</th></tr>
  <tr><td>GTELoadTileSet</td><td>Copies a tileset into the GTE tileset memory</td></tr>
  <tr><td>GTESetTile</td><td>Assigns a tile to a tile map index</td></tr>

  <tr><th colspan="2">Primary Background Routines</th></tr>
  <tr><td>GTESetBG0Origin</td><td>Sets the upper-left origin point in the primary background</td></tr>
  <tr><td>GTERender</td><td>Draws the current scene to the graphics screen</td></tr>

  <tr><th colspan="2">Functions affecting the global state</th></tr>
  <tr><td>GTESetScreenMode</td><td>Sets the playing field's port rectangle to a pre-defined size, or a specified width and height</td></tr>

  <tr><th colspan="2">Misc. Functions</th></tr>
  <tr><td>GTEReadControl</td><td>Reads the keyboard and returns key events in a gamepad structure</td></tr>
  <tr><td>GTEGetSeconds</td><td>Returns the number of seconds elapsed since the toolset was started</td></tr>
 </tbody>
</table>

<h3>GTEStartUp(Word dPageAddr, Word capFlags, Word userId)</h3>

Starts up the engine and allocates and initialized any memory needed based of the specified capabilities.

 * dPageAddr: 16-bit address of two pages of page-aligned Bank 0 memory
 * capFlags: Capability flags to set the engine mode
 * userId: Application word returned by the Memory Manager. All memory allocated by GTE will use this userId

| capFlags | | |
|----|------|----|
| ENGINE_MODE_TWO_LAYER | $0001 | Enables the second background layer.  This will have a moderate impact on rendering performance.
| ENGINE_MODE_DYN_TILES | $0002 | Enables the use of dynamic (animated) tiles.  This will have a small impact on performance and requires allocating 8 pages of Bank 0 memory
| ENGINE_MODE_BNK0_BUFF | $0004 | Allocates a 32KB buffer in Bank 0 for advanced graphical effects and customizations.

<h3>GTEShutDown(void)</h3>

Shuts down the engine.  No arguments.

<h3>GTECreateSpriteStamp(Word spriteDescriptor, Word vBuffAddr)</h3>

Pre-renders a sprite into the virtual sprite buffer.  This must be done prior to calling
GTEAddSprite since that function takes a vbuffAddr.

The spriteDescritor word has the following structure

| Bits | |
|------|--|
| 0 - 8 | Holds a TileId that corresponds to the top-left corner of the sprite |
| 9     | Horizontal flip. Ignored for creating the stamp.  Used in GTEUpdateSprite |
| 10    | Vertical flip. Ignored for creating the stamp.  Used in GTEUpdateSprite |
| 11 - 12 | Sprite Size Selector |
| | 00 - 8x8  (1x1 tile) |  
| |   01 - 8x16 (1x2 tiles) |
| | 10 - 16x8 (2x1 tiles) | 
| |11 - 16x16 (2x2 tiles) |
| 13 - 15 | Reserved. Must be zero |

The cbuffAddr is an address in the virtual sprite buffer.  This memory is structured and will be fully documented at a later date.  For now, user are encouraged to use the `VBUFF_*` definitions to calculate an address for each sprite, e.g. slot_n = VBUFF_SPRITE_START + n * VBUFF_SPRITE_STEP.

<h3>GTEAddSprite(Word spriteDescriptor, Word xPos, Word yPos, Word spriteSlot)</h3>

Add a sprite to the scene at a specific position in the designated sprite slot.

* spriteDescriptor: Defined above.  Only the Horizontal and Vertical bits are evaluated.
* xPos: Initial on-screen position. Only unsigned values from 0 to 255 are allows.
* yPos: Initial on-screen position. Only unsigned values from 0 to 255 are allows.
* spritesSlot: Which sprite slot to use.  Valid values of 0 to 15.  Sprites in a lower sprite slot are drawn on top of higher sprite slot numbers.

<h3>GTEMoveSprite(Word spriteSlot, Word xPos, Word yPos)</h3>

Set the position of a sprite.  Unlike `GTEAddSprite`, the `xPos` and `yPos` values are signed and not limited to values <256.

<h3>GTEUpdateSprite(Word spriteSlot, Word spriteFlags, Word vbuffAddr)</h3>

Set the attributes of a sprite.  The horizontal and vertical bits of the sprite flag can be changes.  This function can also repoint the sprite to a different vBuff address to provide a different frame of animation for the sprite.

<h3>GTERemoveSprite(Word spriteSlot)</h3>

Removes a sprite from the scene.

<h3>GTELoadTileSet(Pointer tileSetPtr)</h3>

Copies a tile set from the pointer into GTE internal memory.  A tileset is a 64kb block of memory with each tile taking up 128 bytes.  The first 128 bytes must be set to zero.  Afterward, each 128-byte tile record is comprised of 4 32-byte 8x8 tile records. 

* +0 : 8x8 tile
* +32: 8x8 tile mask
* +64: 8x8 tile, horizontally flipped
* +96: 8x8 tile mask, horizontally flipped

<h3>GTESetTile(Word tileId, Word x, Word y)</h3>

Sets a tile in the backing Tile Store.  The tileId is defined below.  The range of `x` is [0, 40] and `y` is [0, 25].

```
 Bit  15 14 13 12 11 10 09 08 07 06 05 04 03 02 01 00
     +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
     |xx|xx|FF|MM|DD|VV|HH|  |  |  |  |  |  |  |  |  |
     +--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
      \____/ |  |  |  |  | \________________________/
        |    |  |  |  |  |      Tile ID (0 to 511)
        |    |  |  |  |  |
        |    |  |  |  |  +-- H : Flip tile horizontally
        |    |  |  |  +----- V : Flip tile vertically
        |    |  |  +-------- D : Render as a Dynamic Tile (Tile ID < 32, V and H have no effect)
        |    |  +----------- M : Apply tile mask
        |    +-------------- F : Overlay a fringe tile
        +------------------- Reserved (must be zero)
```

<h3>GTESetBG0Origin(Word x, Word y)</h3>

Sets the origin of the background.  Any unsigned values are allowed.

<h3>GTERender()</h3>

Render the current scene to the screen.
