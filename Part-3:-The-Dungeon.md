# Dungeon building blocks

We're going to begin working on the most basic dungeon layout: the rectangular room maze. To do that, in the original guide we would create a 'Rect' class, but in our case we will take advantage of the in-built 'Rect2' instead.

To access its coordinates, Godot exposes 'position' and 'end'. Two Vector2 coordinates that will enable us to get the 'x1', 'x2', 'y1' and 'y2'. And later on, we'll also use other functions inherent to this class to check for intersections, and more.

Godot often applies the same logic Python does, as it is a mash-up of it along with Lua. So, directly from the Python tutorial, we can also assume:
> The range function, however, excludes the last element in the loop. For example, for x in range(x1, x2) will only loop until x2 - 1. So the code to fill a room with unblocked tiles could be: 

```
func create_room(room: Rect2i) -> void:
	# Go through the tiles in the rectangle and make them passable
	for x in range(room.position.x, room.end.x + 1):
		for y in range(room.position.y, room.end.y + 1):
			map[y][x].blocked = false
			map[y][x].block_sight = false
```
> The + 1 at the end takes care of the issue we mentioned. But we actually want to leave some walls at the border of the room, so we'll leave out one tile in all directions.

Basically, you can control the thickness of the walls, tweaking this value.

```
func create_room(room: Rect2i) -> void:
	# Go through the tiles in the rectangle and make them passable
	for x in range(room.position.x + 1, room.end.x):
		for y in range(room.position.y + 1, room.end.y):
			map[y][x].blocked = false
			map[y][x].block_sight = false
```

Doing it in this way, you can ensure a minimum separation of 1 tile even when rooms are right next to each other.

To test it out, we will modify the make_map function to support room creation:

```
func make_map() -> void:
    # Fill map with "blocked" tiles
    for y in range(MAP_HEIGHT):
        var row : Array[RLTile] = []
        for x in range(MAP_WIDTH):
            row.append(RLTile.new(true))
        map.append(row)
    
    #create two rooms
    var room1 := Rect2i(20, 15, 10, 15)
    var room2 := Rect2i(50, 15, 10, 15)
    create_room(room1)
    create_room(room2)
```

But before running the game, we need to put the player inside the created rooms, as we will not be able to move in blocked tiles.

```
func _ready() -> void:
    Engine.set_max_fps(LIMIT_FPS)
	
    objects += [ player, npc ]

    player.x = 25
    player.y = 23

    make_map()
```

Next, we'll define a corridor so that we can move between rooms, at the end of the game script (after make_map):

```
func create_h_tunnel(x1: int, x2: int, y: int) -> void:
	# horizontal tunnel
	for x in range(min(x1, x2), max(x1, x2) + 1):
		map[y][x].blocked = false
		map[y][x].block_sight = false
```

The logic as to why we use min() and max() within this range, is to accomodate the origin of the corridor from room1 to room2, or from room2 to room1, without doing many edge case if-else statements. No matter which coordinates we pass as first or second, it'll handle the creation of the corridor correctly.

The function to carve vertical functions is pretty similar.

```
func create_v_tunnel(y1: int, y2: int, x: int) -> void:
	# vertical tunnel
	for y in range(min(y1, y2), max(y1, y2) + 1):
		map[y][x].blocked = false
		map[y][x].block_sight = false
```

Going back to the make_map function, we can connect both rooms like so:

```
create_h_tunnel(25, 55, 23) # x1, x2, y
```

And that's it! We can now create rooms and connect them via corridors. But it wouldn't be right to define each of these manually. We will tackle random dungeon generation next!

# Dungeon generator

I will let the original description speak for itself, as we will be copying exactly, for the most part:

> The basic idea is this. Pick a random location for the first room, and carve it. Then pick another location for the second; it cannot overlap with the first. Connect the two with a tunnel, and repeat. This will yield a sequence of connected rooms.

> One important property is that the player is guaranteed to be able to reach every room. The downside is that there will be lots of overlaps between the tunnels, and even tunnels overlapping rooms, but that's not too bad since the player can't distinguish between tunnel floor and room floor. The overlaps actually give it a more complicated look than if it were just a simple string of rooms!

But we will skip some helper functions, that Godot has by default (center and intersect).

To set up the logic, we will first define these constants:

```
const ROOM_MAX_SIZE : int = 10
const ROOM_MIN_SIZE : int = 6
const MAX_ROOMS : int = 30
```

And now, back to the make_map function, first remove the previous code that creates the example rooms and corridor and replace it with the following:

```
var rooms := []
	var num_rooms := 0
	
	for r in range(MAX_ROOMS):
		# Random width and height
		var w = randi_range(ROOM_MIN_SIZE, ROOM_MAX_SIZE)
		var h = randi_range(ROOM_MIN_SIZE, ROOM_MAX_SIZE)
		# Random position without going out of the boundaries of the map
		var x = randi_range(0, MAP_WIDTH - w - 1)
		var y = randi_range(0, MAP_HEIGHT - h - 1)
```

The rand_range function enables us to pick a number between A and B, following the constants we defined before. And here is where the 'Rect' class will come in handy. We will check if each room fits correctly with the previously generated rooms:

```
		# "Rect" class makes rectangles easier to work with
		var new_room := Rect2i(x, y, w, h)
		
		# Run through the other rooms and see if they intersect with this one
		var failed := false
		for other_room in rooms:
			if new_room.intersects(other_room):
				failed = true
				break
```

If it doesn't fail, we create the room! And let the player start in the center of the first room.

```
		if not failed:
			# This means there are no intersections, so this room is valid
			# "paint" it to the map's tiles
			create_room(new_room)
			
			# Center coordinates of new room, will be useful later
			var new_x = new_room.get_center().x
			var new_y = new_room.get_center().y
			
			if num_rooms == 0:
				# This is the first room, where the player starts at
				player.x = new_x
				player.y = new_y
```

And obviously, we want to connect each room to the next after the first room is created. But, sometimes a straight shot is not enough to connect the rooms, given misalignments and other issues. We can choose randomly between starting on the vertical or horizontal orientations.

```
			else:
				# All rooms after the first:
				# Connect it to the previous room with a tunnel
				# Center coordinates of previous room
				var prev_x = rooms[num_rooms-1].get_center().x
				var prev_y = rooms[num_rooms-1].get_center().y
				
				# Draw a coin (random number that is either 0 or 1)
				if randi_range(0, 1) == 1:
					# First move horizontally, then vertically
					create_h_tunnel(prev_x, new_x, prev_y)
					create_v_tunnel(prev_y, new_y, new_x)
				else:
					# First move vertically, then horizontally
					create_v_tunnel(prev_y, new_y, prev_x)
					create_h_tunnel(prev_x, new_x, new_y)

			# Finally, append the new room to the list
			rooms.append(new_room)
			num_rooms += 1
```

And with that, you should have a few good dungeons to run around in!

[Previous part](https://github.com/Touff-97/Godot-4-Traditional-Roguelike-Tutorial/wiki/Part-2:-The-object-and-the-map) | [Go on to the next part]()