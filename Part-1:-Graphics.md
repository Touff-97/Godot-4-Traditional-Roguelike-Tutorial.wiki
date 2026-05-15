In the previous part, we have already downloaded a font image, and we'll be using it now to get some graphics going.

# Showing the @ on screen

A big difference from making a Python roguelike with libtcod is that we don't have access to a terminal like environment right off the bat. We can't tell Godot to print a character directly to the screen, without over complicating the process. But, it's nearly seamless.

We'll use a node called 'Tilemap Layer'. You can set and erase tiles as easily as it was in Python.

First, we'll create a root scene for our game. You can simply create a new 2D Scene, with a Node2D as a root and name it 'Game'. Save it directly under 'src'. Inside this scene we'll create the 'Tilemap Layer'. On the 'Inspector', you'll see a 'Tile Set' property, right on top. Click on the drop-down and create a new one. You'll immediately notice a new panel is shown below. Here we'll create the tileset.

Navigate to your assets folder where you have the font saved and drop it into the 'Tile Sources' area. It should prompt you to automatically create the tiles. If it looks out of place, you'll have to tweak the tile size and other properties until your tileset is properly centered. Mine looks like this:

<img width="1124" height="433" alt="image" src="https://github.com/user-attachments/assets/9e5ad9a6-d2f4-4b21-9a57-1d450b094b6a" />

The only thing that matters here is that each character is centered, evenly spaced and contained in its own square.

Now, going back to the Scene. Create a script for the root node 'Game' and save it in the same folder. We'll want to reference the 'Tilemap Layer', so with the script open, you can drag the node into a line at the top. Normally, you would get "$TileMapLayer", but if you start holding CTRL after you start dragging it, you'll get "@onready var tile_map_layer: TileMapLayer = $TileMapLayer" automatically.

```
extends Node2D

@onready var tile_map_layer: TileMapLayer = $TileMapLayer
```

After this, we can set up a few global settings like this:

```
const LIMIT_FPS = 20
const SCREEN_WIDTH = 80
const SCREEN_HEIGHT = 50
```

Then, in the _ready function, you can optionally cap the FPS to 20. Recommended for real-time games.

```
func _ready() -> void:
    Engine.set_max_fps(LIMIT_FPS)
```

Finally, we'll add an '@' symbol to represent the player on the screen. Inside the _process function:

```
func _process(_delta: float) -> void:
    tile_map_layer.clear()
    tile_map_layer.set_cell(Vector2i(1, 1), 0, Vector2i(10, 3))
```

What are we doing here?

Well, first we clear the screen of every tile. This will let us update the screen without leaving trails of previously drawn tiles. In Python, you would do it after the draw calls, but in Godot that results in a blank screen.

Second, we select the 'Tilemap Layer' with the variable reference we set up earlier, and call its 'set_cell' function. The arguements are: tile_position, tileset_id, and tile_atlas_coordinates. The tileset ID should be '0' by default if no other sources exist. And the tile's Atlas Coordinates refer to the position of the tile inside the Tileset. You can hover over created tiles to see their information. In my case, the '@' symbol is on position X:10, Y:3.

# Moving around

Now we're going to move around that @ with the keys!

To do this, we'll copy the original tutorial directly and set up two new variables. Unlike Python, Godot wants us to tell it when we are declaring a variable, so we'll have to add this to the top of our script, next to the first variable:

```
var player_x : int = SCREEN_WIDTH / 2.0
var player_y : int = SCREEN_HEIGHT / 2.0
```

We specify it as an int so that Godot doesn't have to waste time evaluating the type of our variables. This way it's faster to run and safer to code. But you will notice a warning telling you about narrow conversion. This happens as we are casting a floating number into an int, losing some precision in the process. You can fix it by writing this instead:

```
var player_x : int = floori(SCREEN_WIDTH / 2.0)
var player_y : int = floori(SCREEN_HEIGHT / 2.0)
```

This makes sure we round down to the nearest int, and eliminates annoying warning messages.

Now that we have the player's coordinates ready, we can go ahead and write some code to change them. In a new function at the bottom of the script:

```
 func handle_keys() -> void:
     if Input.is_action_pressed("ui_up", true):
         player_y -= 1
     if Input.is_action_pressed("ui_down", true):
         player_y += 1
     if Input.is_action_pressed("ui_left", true):
         player_x -= 1
     if Input.is_action_pressed("ui_right", true):
         player_x += 1
```

These actions are already set up by default in Godot, but you can also create new ones to support different key configurations. As it is, this only enables arrow key movement. Additionally, the second boolean parameter allows you to hold the button and make the character move continuously. Without it, you could only move one tile for each key press, regardless of the amount of time you hold down the key.

You can add a call to this new function in the _process function:

```
func _process(_delta: float) -> void:
    tile_map_layer.clear()
    tile_map_layer.set_cell(Vector2i(player_x, player_y), 0, Vector2i(10, 3))
    handle_keys()
```

Now also replacing the original screen coordinates with the newly created variables. Each time it loops, it'll clear the screen, update the position of the player, and listen for player inputs.

And with that we're done!

[Previous part](https://github.com/Touff-97/Godot-4-Traditional-Roguelike-Tutorial/wiki/Part-0:-Set-up) | [Go on to the next part](https://github.com/Touff-97/Godot-4-Traditional-Roguelike-Tutorial/wiki/Part-2:-The-object-and-the-map)