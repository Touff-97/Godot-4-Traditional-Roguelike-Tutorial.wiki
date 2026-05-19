For this part, we skip some things related to off-screen rendering. In the original Python tutorial, they would need it later on to create UI elements, allegedly. But in Godot we can do it in faster and simpler ways, because we're not really rendering text to screen. But hopefully still keeping the simplicity and speed of development.

# Generalizing

We'll begin by creating a separate script for 'Objects'. The key characteristic will be their movement mechanics. It'll be useful for entities like characters, items, and moveable volumes. Create a simple script, inheriting Node, with this code block:

```
extends Node
class_name RLObject

@export var x : int
@export var y : int
@export var char : Vector2i
@export var color : Color


func _init(nx: int, ny: int, nchar: Vector2i, ncolor: Color) -> void:
	x = nx
	y = ny
	char = nchar
	color = ncolor


func move(dx: int, dy: int) -> void:
	x += dx
	y += dy

```

This new class, doesn't draw or clear itself, as opposed to the Python version (at least for now). But we take advantage of class naming, so that Godot recognizes it and autocompletes in other scripts, and built-in classes like the Vector2i, in the case of the display character we will choose for it from the tileset. I don't bother to use it for its position, but you could.

Now, in the game script, inside the variable section we can create a few objects, which we will also store inside an Array (Python's list equivalent), and we can go ahead and erase the 'player_x' and 'player_y' variables, since this information is now stored directly in the 'Object':

```
@export var objects : Array[RLObject]

var player = RLObject.new(
	floori(SCREEN_WIDTH / 2.0),
	floori(SCREEN_HEIGHT / 2.0),
	Vector2i(9, 3), # @
	Color.WHITE
)
var npc = RLObject.new(
	floori(SCREEN_WIDTH / 2.0) - 5,
	floori(SCREEN_HEIGHT / 2.0),
	Vector2i(11, 3), # $
	Color.WHITE
)

func _ready() -> void:
	Engine.set_max_fps(LIMIT_FPS)
	objects += [ player, npc ]
```

As an added benefit of adding them to this object array, we can iterate over them and draw them in sequence every frame. We don't actually want a line of code for every entity in the game.

In the main loop, we can replace the line to render the '@' symbol with a simple loop that does just this.

```
func _process(_delta: float) -> void:
    # Clear screen
    ground.clear()
        
    # Draw tiles in sequence
    for obj in objects:
        ground.set_cell(Vector2i(obj.x, obj.y), 0, obj.char)

    # Listen for player input
    handle_keys()
```

Pretty simple abstraction!

# The Map

Just as before, we can keep generalizing different things in our code. We covered things that move, but now we can also add things that stay put. These would be walls, for example. They block the player's movement, they could block the player's line of sight, and they're immovable. Quite different from the 'Object' class.

To that end, we'll first create a map, to store these tiles. At the top of the game script, we can define these properties:

```
const MAP_WIDTH = 80
const MAP_HEIGHT = 45
```

We can leave open space at the bottom to place some UI elements later on. But it really doesn't matter in our case, since the UI can block some space without clashing with the map characters.

The basic definition of a 'Tile' will then be as follows:

```
extends Node
class_name RLTile

@export var blocked : bool
@export var block_sight : bool


func _init(nblocked: bool, nblock_sight: bool = false) -> void:
	blocked = nblocked
	block_sight = blocked if blocked else nblock_sight
```

As stated above, the 'Tile' can block the path of 'Object' instances like the player, and optionally, block their line of sight. By default, we set it to block sight if it blocks the player's path. But this can not be the case if we add a window 'Tile'. It still blocks our path, but not our sight.

Moving on to the 'Map' logic, similar to how we store objects in an Array, we will want to do the same for the tiles. The problem is that, while we don't care about the order of objects, we do for tiles! In this case, a two-dimensional array is needed. Which is only an array of arrays. But this data structure allows us to have both columns and rows, and accurately represent a 2D Map, as we want:

```
func make_map() -> void:
	for y in range(MAP_HEIGHT):
		var row : Array = []
		for x in range(MAP_WIDTH):
			row.append(RLTile.new(false))
		map.append(row)
```

In this new function, located at the end of our game script, we create a row for each "map height" of size "map width". In this way, the size of the map array is equal to the height of the map, and the size of the row array is equal to the width of the map. This is why we need to access the tiles in a different way, compared to the Python version. To reference a 'Tile' within the map you can write: map[y][x]; y for rows, x for columns.

And to demonstrate, let's add two new wall tiles to our map in the _process function:

```
func _process(_delta: float) -> void:
    # Clear screen
    ground.clear()
        
    # Draw objects in sequence
    for obj in objects:
        ground.set_cell(Vector2i(obj.x, obj.y), 0, obj.char)

    # Make tiles solid
    map[22][30].blocked = true
    map[22][30].block_sight = true
    map[22][50].blocked = true
    map[22][50].block_sight = true

    # Listen for player input
    handle_keys()
```

Initially, in the create_map function, we created a whole lot of tiles filling the map, and their 'blocked' property set to false. So, now we turn on this 'blocked' property to make them solid.

But wait! The tiles are not defined to be displayed... And as we now have multiple classes to display, we would rather separate this logic from the _process loop.

```
func _process(_delta: float) -> void:
    # Clear screen
    ground.clear()

    # Draw every entity
    render_all()

    # Make tiles solid
        map[22][30].blocked = true
        map[22][30].block_sight = true
        map[22][50].blocked = true
        map[22][50].block_sight = true

    # Listen for player input
    handle_keys()


func render_all() -> void:
    for obj in objects:
	ground.set_cell(Vector2i(obj.x, obj.y), 0, obj.char)
	
    for y in range(MAP_HEIGHT):
        for x in range(MAP_WIDTH):
			background.set_cell(
			    Vector2i(x, y),
			    0,
			    Vector2i(10, 3) if map[y][x].block_sight else Vector2i(18, 2)
			)
```

We iterate over every 'Tile' and check if it blocks line of sight, at which case we know it's likely a wall. If not, it's a floor tile. I selected the '#' symbol for walls and the '.' symbol for the floor, as per tradition. You can choose other ones as well. Or none, as the absence of character can also be considered a valid floor display.

Finally, we add make_map to the _ready function, so that it's already generated in time for the main loop to iterate over it.

```
func _ready() -> void:
	Engine.set_max_fps(LIMIT_FPS)
	
	objects += [ player, npc ]
	make_map()
```

And, before we forget, we need to make the player actually interact with solid tiles. Right now, the player doesn't know the difference! In the handle_keys function, we'll add this check (also updating it to use the new move method in the 'Object' class):

```
func handle_keys() -> void:
    # Calculate direction vector
    var dir := Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")

    # Check if player collides with Tile, then move
    if not map[player.y + dir.y][player.x + dir.x].blocked:
        player.move(dir.x, dir.y)
```

In Godot, we can use this 'get_vector' function to simplify the direction logic, and also take advantage of it for the collision check. If all is OK, we pass it to the player's move method.



[Previous part](https://github.com/Touff-97/Godot-4-Traditional-Roguelike-Tutorial/wiki/Part-1%3A-Graphics) | [Go on to the next part](https://github.com/Touff-97/Godot-4-Traditional-Roguelike-Tutorial/wiki/Part-3:-The-Dungeon)