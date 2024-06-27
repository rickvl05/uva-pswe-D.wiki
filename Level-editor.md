# Introduction
In T-Stax, there's also a level editor that allows you to create your own levels using various items, tiles, and backgrounds. This tool empowers players to design unique game environments by placing and customizing elements according to their creative vision. Whether it's arranging obstacles, setting up challenges, or defining the aesthetic backdrop, the level editor provides a user-friendly interface for crafting intricate gameplay experiences. Players can experiment with different combinations of assets to tailor levels to their preferences, fostering creativity and offering endless possibilities for game design.
# User Interface (UI) Overview

The level editor interface is designed for ease of use and efficiency, featuring a toolbar at the top and a palette of items, tiles, and backgrounds on the right.

**Toolbar Buttons:** 
The toolbar includes buttons for essential actions such as Save, Load, Clear, Test, and Exit. These buttons provide quick access to common functions, streamlining the editing process.

**Mode Selection:**
Options for drawing lines, erasing, and creating squares are available, allowing for versatile editing capabilities. The square toggle, in particular, enables users to easily create large squares, simplifying the process of designing larger structures or areas within the level.

**Dark Mode Toggle:**
 A toggle for Dark Mode is included, so that you also can make dark levels.

**Item, Tile, and Background Palette:** 
The right side of the interface displays the available items, tiles, and backgrounds that can be used in level design. This palette allows users to easily select and place different assets in the level, including the option to change the background, providing additional customization for the visual style of the level.

**Grid-Based Canvas:** 
The main editing area is a grid-based canvas, where users can place and manipulate tiles and items. The grid ensures alignment and precision in design.

# Implementation Choices

## Use of TileMap for Tile Management

The TileMap node is used to place tiles in the game. This provides an efficient way to build a game world with a grid-based layout. By using TileMap, tiles can be easily placed, erased, and edited using grid coordinates. This choice enhances the modularity of the editor and facilitates easier level design and customization.
## Optimization with Preview Display

To enhance the user experience, a preview display is used when dragging and drawing tiles. Before completing an action, such as finishing a line or square, a temporary preview is shown of how the tiles would look once placed. This minimizes undo actions by users and allows for visual feedback before final placement of tiles.
## Use of Export Variables for Customizability

By marking important variables such as cam_spd, max_zoom, min_zoom, etc., with export, these variables are accessible from the Godot Inspector. This enables customization of the editor to specific needs without requiring manual code adjustments. It also increases flexibility in adapting the editor to different projects and requirements.

## Saving in JSON Files
When developing our level editor, we made a deliberate choice to store levels using JSON (JavaScript Object Notation) instead of scene instances due to several strategic advantages. JSON provides a structured format that efficiently represents essential level data such as tile placements, object properties, and game mechanics parameters without the overhead of scene hierarchies or transient states. This structured approach supports clarity in data organization, crucial for managing and maintaining level configurations effectively during iterative development. It allows us to iterate on level designs more flexibly by separating data from specific scene configurations, ensuring that modifications to the editor’s node hierarchy do not necessitate rewriting level data. JSON's human-readable format also facilitates collaboration among team members and integrates seamlessly with version control systems, enabling efficient tracking of changes and maintaining data integrity across collaborative development efforts. Moreover, JSON's platform-agnostic nature ensures compatibility across different platforms and simplifies data exchange between various operating systems and development environments. While scene instances may offer optimized runtime performance within the game engine, modern JSON parsing and serialization techniques mitigate potential performance overhead during data loading and saving processes. This approach streamlines our workflow, enhancing efficiency in managing, editing, and transferring level data, thereby supporting agile development practices and enabling swift iteration on level content. Overall, adopting JSON for level storage in our editor aligns with our goal to deliver scalable, platform-agnostic solutions for game level creation and management, emphasizing robust data management practices that optimize our workflow and elevate the quality of our game development endeavors.

## Bresenham's Line Algorithm

Bresenham's line algorithm is a raster-based algorithm used for drawing straight lines between two points. The main advantage of this algorithm lies in its efficiency and ability to work with integer values, ensuring fast calculations and precise placement of pixels or tiles.
#### How It Works
The algorithm starts with the starting and ending coordinates of the line and then determines which points on the raster should be marked to form the line. It calculates the differences in the x- and y-coordinates (dx and dy) and uses these values to determine the direction of the line. The algorithm follows a decision-making process to determine whether the line moves more horizontally or vertically, marking the appropriate points on the raster as it makes these decisions.