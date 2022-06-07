
<style>
  h2 { font-family: helvetica, sans-serif; }
</style>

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
  <tr><td>GTENewSprite</td><td>Creates a sprite from a bitmap and an optional mask</td></tr>
  <tr><td>GTEDisposeSprite</td><td>Deallocates the memory for a sprite</td></tr>

  <tr><th colspan="2">Tile Routines</th></tr>
  <tr><td>GTENewTile</td><td>Creates a tile from a bitmap and an optional mask</td></tr>
  <tr><td>GTEDisposeTile</td><td>Deallocates the memory for a tile</td></tr>
  <tr><td>GTESetTile</td><td>Assigns a compiled tile to a tile map index</td></tr>
  <tr><td>GTEGetTile</td><td>Returns the tile assigned to a tile map index</td></tr>

  <tr><th colspan="2">Primary Background Routines</th></tr>
  <tr><td>GTESetBG0TileMap</td><td>Sets the tile map for the primary background</td></tr>
  <tr><td>GTESetBG0Origin</td><td>Sets the upper-left origin point in the primary background</td></tr>
  <tr><td>GTERefreshBG0</td><td>Redraw a subset of the visible tiles on the primary background</td></tr>
  <tr><td>GTESetBG0FringeMap</td><td>Set the fringe map for the primary background.  Fringe tiles are drawn on top of the tile map</td></tr>
  <tr><td>GTECopyToBG0</td><td>Copy a pixel image to the primary background</td></tr>

  <tr><th colspan="2">Secondary Background Routines</th></tr>
  <tr><td>GTESetBG1TileMap</td><td>Sets the tile map for background #1</td></tr>   
  <tr><td>GTESetBG1FringeMap</td><td>Set the fringe map for the secondary background.  Fringe tiles are drawn on top of the tile map</td></tr>

  <tr><th colspan="2">Functions affecting the global state</th></tr>
  <tr><td>GTESetFieldRect</td><td>Sets the playing field's port rectangle to the specificed rectangle</td></tr>
  <tr><td>GTEGetFieldRect</td><td>Returns the playing field's port rectangle</td></tr>
  <tr><td>GTESetBGColor</td><td>Set the transparent color index.  Pass -1 for no transparency.</td></tr>  

  <tr><th colspan="2">Misc. Functions</th></tr>
  <tr><td>GTEGetAddress</td><td>Returns a pointer to a user-visible internal table</td></tr>
  <tr><td>GTEToolNum</td><td>Returns the tool number assigned to GTE</td></tr>
 </tbody>
</table>