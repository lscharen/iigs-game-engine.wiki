
<style>
  h2 { font-family: helvetica, sans-serif; }
  table.intro {
    font-size: smaller;
    border-spacing: 0;
  }
th {
   text-align: left;
}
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