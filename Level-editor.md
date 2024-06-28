# Introduction
In T-Stax, there's also a level editor that allows users to create their own levels using various items, tiles, decor and backgrounds. This tool empowers players to design unique game environments by placing and customizing elements according to their own creative vision. You can set up challenges, or define the aesthetic background. The level editor provides a user-friendly interface for crafting nice game-play experiences. Players can experiment with different combinations of assets to make levels to their preferences, encouraging creativity and offering endless possibilities for game design.
# User Interface (UI) Overview

The level editor interface is designed for ease of use and efficiency. There is a toolbar at the top of the screen and a palette of items, tiles, decor and backgrounds on the right.

**Toolbar Buttons:** 
The toolbar has buttons to save, load, clear, test, and exit the level.

**Mode Selection:**
There are options for drawing lines, erasing objects, and creating squares. These options allow for easy editing. The square toggle enables users to easily create large squares of tiles, simplifying the process of designing larger structures or the background for the level. There is also a toggle for the dark mode so that you also can make dark levels.


**Item, Tile, decor and Background Palette:** 
The right side of the interface displays the available items, decor, tiles, and backgrounds that can be used in level design. This palette allows users to easily select and place different assets in the level.


# Implementation Choices


## Grid-Based Canvas:
The main editing area is a grid-based canvas, where users can place and manipulate tiles and items. The grid ensures alignment and precision in design.

## Use of TileMap for Tile Management

The TileMap node is used to place tiles in the game. This provides an efficient way to build a game world with a grid-based layout. By using TileMap, tiles can be easily placed, erased, and edited using grid coordinates. This choice enhances the modularity of the editor and facilitates easier level design and customization.
## Optimization with Preview Display

To enhance the user experience, a preview display is used when dragging and drawing tiles. Before completing an action, such as finishing a line or square, a temporary preview is shown of how the tiles would look once placed. This minimizes undo actions by users and allows for visual feedback before final placement of tiles.
## Saving in JSON Files
When developing our level editor, we made a deliberate choice to store levels using JSON (JavaScript Object Notation) instead of scene instances due to several strategic advantages. JSON provides a structured format that efficiently represents essential level data such as tile placements, object properties, and game mechanics parameters without the overhead of scene hierarchies or transient states. This structured approach supports clarity in data organization, crucial for managing and maintaining level configurations effectively during iterative development. It allows us to iterate on level designs more flexibly by separating data from specific scene configurations, ensuring that modifications to the editor’s node hierarchy do not necessitate rewriting level data. JSON's human-readable format also facilitates collaboration among team members and integrates seamlessly with version control systems, enabling efficient tracking of changes and maintaining data integrity across collaborative development efforts. Moreover, JSON's platform-agnostic nature ensures compatibility across different platforms and simplifies data exchange between various operating systems and development environments. While scene instances may offer optimized runtime performance within the game engine, modern JSON parsing and serialization techniques mitigate potential performance overhead during data loading and saving processes. This approach streamlines our workflow, enhancing efficiency in managing, editing, and transferring level data, thereby supporting agile development practices and enabling swift iteration on level content. Overall, adopting JSON for level storage in our editor aligns with our goal to deliver scalable, platform-agnostic solutions for game level creation and management, emphasizing robust data management practices that optimize our workflow and elevate the quality of our game development endeavors.

# Bresenham's Line Algorithm

Bresenham's line algorithm is a raster-based algorithm used for drawing straight lines between two points. The main advantage of this algorithm lies in its efficiency and ability to work with integer values, ensuring fast calculations and precise placement of pixels or tiles.
#### How It Works
The algorithm starts with the starting and ending coordinates of the line and then determines which points on the raster should be marked to form the line. It calculates the differences in the x- and y-coordinates (dx and dy) and uses these values to determine the direction of the line. The algorithm follows a decision-making process to determine whether the line moves more horizontally or vertically, marking the appropriate points on the raster as it makes these decisions.

# Green-coding
Our project follows the Green Coding principles by implementing various techniques and practices that promote energy efficiency and sustainability. Below are some specific examples from our code that demonstrate how we apply Green Coding:

**Lazy Loading of Resources:**
```GDScript
@onready var current_item: PackedScene = null
```
Instead of loading all resources at startup, we use @onready to load items only when they are actually needed. This prevents unnecessary memory usage and reduces initial startup time.

### Optimization of Rendering and Processing

**Efficient Update Logic:**
```GDScript
func _process(_delta: float) -> void:
    global_position = get_global_mouse_position()
    if !GlobalLevelEditor.playing:
        handle_editor(global_position)
    else:
        ...
```
The _process function handles only necessary updates depending on the current status (such as GlobalLevelEditor.playing). This minimizes unnecessary computations and improves energy efficiency.

### Avoiding Unnecessary Repetitions and Loops
**Using Efficient Algorithms for Drawing Functions:**
```GDScript
func draw_line_tiles(start_pos: Vector2i, end_pos: Vector2i, layer: int):
    ...
    while true:
        ...
        if x0 == x1 and y0 == y1:
            break
        ...
```
For drawing lines, we use the Bresenham’s line algorithm, which is efficient in computing the points of a straight line without floating-point calculations. This reduces CPU load and saves energy.
### Avoiding Unnecessary Object Creation and Destruction

**Reusable objects:**
```GDScript
func complete_drag():
    ...
    var new_item = current_item.instantiate()
    ...
    new_item.queue_free()
```
Objects are created only temporarily when needed and are immediately freed (queue_free) once they are no longer needed. This helps optimize memory management and reduce energy consumption.

### Managing Memory and CPU-Intensive Tasks

**Smart Memory Management When Placing and Removing Items:**
```GDScript
func place_item(item_scene):
    if item_scene and not is_item_already_placed(grid_position):
        var new_item = item_scene.instantiate()
        ...
        placed_items[grid_position] = new_item
        ...
    else:
        print("cell already occupied by item")
```
Items are placed only if they do not already exist in the same location, preventing redundant work and unnecessary memory usage.

### Balanced Camera and Viewport Operations

**Limited Zoom Levels for Energy Efficiency:**
```GDScript
    @export var max_zoom: float = 2.0
    @export var min_zoom: float = 0.5
```
By setting minimum and maximum zoom levels, we limit the amount of rendering required, saving energy, especially at higher zoom levels which demand more graphical power.

### Dynamic and Responsible Resource Management

**Avoiding Excessive Storage and Loading of Data::**
```GDScript
    func save_test(path):
        ...
        for coordinates in tile_map.placed_items.keys():
            ...
        for coordinates in tile_map.get_used_cells(0):
            ...
        var json = JSON.stringify(saved_data)
        file.store_string(json)
        file.close()
``` 
When saving data, only essential information is recorded, minimizing storage space and shortening load times.
# Features
In order to make it easy and efficient for users to create their own levels we have implemented a number of features. The meaning behind these features ranges from easy of use to sharing capabilities.
## Save
In order to save a level and be able to load it later on, or share with other people. The editor is able to save all the data necessary to reconstruct the level later on in a json file. It saves the dark level toggle, for if you want to create a dark level, it saves all the items and their positions and it saves the tile data of each used cell in the grid.
## Load
If you want to continue working on a level you created earlier, or work on a level someone shared with you, you can load in a level that has been saved in a json file. Be sure that the level was saved by the latest version otherwise the loader will not find certain essential data it need for reconstruction.
## Clear
This feature clears the level of all items and tiles so you can start with a fresh empty canvas. It does this while also freeing all the allocated items in the level so no unnecessary memory is used.
## Test
This feature saves the level and then immediately loads the level into a gameplay environment. This loader functions differently from the regular loader since we have to load in the actual objects alongside the gameplay aspects instead of just an image. We have done this by using the code that was used by the regular levels and simply executing it inside this custom made scene.
## Exit
The exit feature is designed to efficiently guide users back to the main menu after they leave a level. 
## Dark
This is a toggle button for making the level that is currently being worked on a "dark" level, which means you will need a light source to see anything during play time. This is implemented the same way as in the regular dark levels. It is advised to place backgrounds in the level if you want to make a dark level, since the light can only interact with items and tiles that are actually present with a background. Meaning the standard background, which functions as a "void" will cause undefined behavior, leading to a level that has dark blocks and items but a grey background.
## Line
This is a toggle button for using the line tool, which uses Bresenham's algorithm to draw straight lines in the grid. It will not erase any already placed items that are on the line, but it will overwrite any already placed tiles.
## Erase
This is a toggle button for using the eraser tool, when toggled on, a click on a cell will delete the object occupying the cell instead of placing an item or tile there. This is useful for deleting items specifically, since they can not be overwritten by placing something else over it.
## Square
This is a toggle button for using the square tool, which will make a square using the start point of the drag and the point where it gets released. This is useful for quickly filling up empty spaces or backgrounds so that tiles don't have to be placed one by one. This tool also does not overwrite already placed items but will overwrite already placed tiles.
# Item menu
## Items
This tab contains items that will impact gameplay, such as bombs or lanterns. Additionally, it also contains level-editor-only items with checkpoints and a spawnpoint. Some of these items are limited, like the spawnpoint or the key, since there can only be one. The items are loaded in as images in the editor and later on, while playing, will be loaded as the actual items to limit unnecessary loading of assets.
## Tiles
This tab contains the regular terrain, like dirt and stone blocks, which can be used to create the bulk of a level. The tiles are placed down into a tilemap, this is different from how the items are placed. This is for ease of use and is more efficient than creating a texture for each tile and placing that into the editor.
## Background
This tab contains the background tiles used for making the level colorful and giving the darkness mechanics an actual background to darken. These tiles can be placed behind other tiles and items, and follow the same placement logic as the regular tiles.
## Decor
This tab contains the decor tiles, these tiles are used to make a level look more interesting. These tiles are purely for decoration and do not interact with the player or any other items. They follow the same placement logic as regular tiles and are placed down on the same layer as the regular ones, but do not have any physics bound to them.
