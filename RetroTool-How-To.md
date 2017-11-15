# **Welcome to the retrotool wiki!**

You'll find here some documentation on what you can do with the tool and, of course, how to do it.

## Creating Sprites
_With this functionality you can create sprites from any graphic file. The idea is not for the tool to become a full fledged sprite editor, but rather let you use any graphics tool you are used to and the help you transform these images into usable sprites for your system of choice._
### Getting Started

Create your image in any tool of your preference and with (almost) any format you prefer to use, just remember that pixels are usually of a certain geometry (16x16 pixels, 8x8 Pixels, etc...) so try to keep your sprites into imaginary boxes of these sizes.

Go to the RetroTool and simply open the image you would like to use vie the File/Open Image menu.

This will insert your image into the main screen of the tool:

You can zoom in and zoom out of the image via the slider you see on the bottom of the tool's main screen.

Once you're satisfied with the loaded image, you must select the "transparent color", this means the color of the image that will be treated as "transparent" or as a "0 bit" when creating the sprites. As such, it is preferable to use a color that is not in the final palette to be this "transparent" color.

Once you have selected your transparent color, select the "Tools/Sprite Viewer-Editor" menu/option, this will create two new windows:

One screen is the result of converting the image into sprites, the second screen is the palette resulting from the image.

_Concerning the palette:_
_The palette will be based on the palette of the "output system", and it will be limited to what the system can do, for example for MSX1, you will be limited to the standard colors and the tool will try to match your image's colors with this standard palette as much as possible, taking into account the target screen mode. With MSX2 and later, the palette will be limited to the number of colors of your target screen mode, and if possible, the tool will first try to match with the standard palette, keep track of the used colors, and then remove the unused colors and update them with the colors coming from the image you loaded._
_Since the colors will most of the times be transformed from 8bits (255 max integer) to 4 bits (15 max integer), you might notice a loss or difference in the final colors_
_Eventually, when more target screens are added the conversion will be maybe better, maybe no_

Back to the sprites: Once the sprites have been loaded, you can move them around with the cursor keys in order to place them perfectly on the grid.

By the way, when crating the sprites, if the target system allows for it, the tool will try to find the colors to "OR", meaning that using this well known technique in the MSX you will have the possibility to have 3 colors per line in your sprites.

Once you're satisfied with the result, you can export your sprites to ASM format, this will create a file with 3 main labels:

`SPRITE_DATA`
`SPRITE_COLORS`
`PALETTE`

The 'SPRITE_DATA' will hold the sprite information in "db binary" format, with a line per sprite line (taking into account the particular way the msx has to store 16px wide sprites). It will also create a small comment for each sprite with a number so you can easily find them back if needed.

The 'SPRITE_COLORS' data will have the colors assigned to each line of the sprite, and will of course take care of putting the correct value when the color needs to be "ored". Remember, a 3 color sprite in practice means two sprites overlapped, and the "oring" will happen at overlapping '1' bits. For more information on this "or" technique please refer to: [MSX Org's OR Color page](https://www.msx.org/wiki/The_OR_Color)

For the moment the system selection is not yet completely implemented, so basically the output is based on an MSX2 (w/bit oring), a proper selection of target systems will be finished as soon as possible.

### Animating sprites

You can have a small preview on how the sprites will look animated by selecting the "Tools/Animate Sprites" option, this will create a new window where you can flip through the sprites by pressing the right and left cursor keys.

For the moment this functionality will show the sprite range based on the 

`animCols = 3 # Number of columns for the sprite animation`

`animRows = 4 # Number of rows for the sprite animation`

`animArray = [14,15,16]  # "character" list to show in animation`

parameters in the config.py file. Soon preferences to cater with all these will be available.

### Draw sprites

You can update pixels directly into the sprites just by clicking the pixels in the grid, the color used will be the one selected in the palette window. You can select a color by clicking with the left mouse button in any color.

### Swap palette colors

You can swap colors in the palette by simply selecting one with the left mouse button, and selecting the target one with the right mouse button. This will swap the colors indexes but will also update the sprites (and tiles) so the color that is seen does not change.

## Creating Tiles

Second big functionality of the tool is the ability to create tiles from an image, this is specially useful if you want to create your image in any editor, and then let the tool "extract" the tiles out of this image.

First load the image as previously mentioned, and select the color that will be your "0" color.

Then select the Tools/Tile Viewer - Editor option and the tool will start creating the tiles.

For the moment you can change the desired tile size in the parameters 

`tilexsize = 8 # default sprite width`

`tileysize = 8 #default sprite height`

of the config.py file. It is not yet possible to change this if you run the executable file, but it will come.

once the tool has finished, two new windows will open: one with the tiles, and another one with the palette.

The tile screen will show you the tiles extracted from the image. The tool will scan tilexsize x tileysize pixels in the screen, create a new tile if the pattern does not exist or just skip it if the pattern already exists.

At the same time, it will create a "Tile Map", referencing all the tiles created to be able to "re construct" the original screen based on this map.

As with the sprites, when creating the tiles the tool will try to match the original palette and if not replace the unused colors _and_ add any additional colors found in the image.

Once you're happy with the resulting tiles you can do several things:

### Export to [Tiled](http://www.mapeditor.org/)

This will create two files to be used by tiled:

- The .png file containing the tiles
- the .tmx file containing the information of the tiles and the tilemap mentioned before

Opening these in Tiled will allow you to manipulate the map in an easy way.

### Export to ASM

As for the sprites, this will output an .asm file, with the following labels:

`TILE_DATA, TILE_COLORS, TILE_MAP`

In a similar way as the sprites, the labels will contain (depending on the target system), the tiles bits themselves, the color for each tile, and the tile map referencing the proper tiles to create the final image.

## Exporting to MSX file format

Once you have loaded a screen, you will be able to export it to a MSX screen format, for the moment only .SC5 (screen 5) is supported. Simply select the File/Export to MSX option and enter an output filename, this will save the file, and if you run the tool from the command line, you will see a small BASIC program that will let you test the screen directly on a MSX (or emulator):

`10 SCREEN 5:COLOR 15,0,0`

`20 DATA 0,0,0,1,4,1,5,5,5,7,3,3,2,2,7,6,6,1,5,1,1,2,6,7`

`30 DATA 1,1,7,7,4,3,6,6,2,6,6,4,1,5,2,5,3,5,6,6,6,7,7,7`

`40 FOR C=0 TO 15:READ R,G,B:COLOR=(C,R,G,B):NEXT`

`50 BLOAD "SCREEN.SC5",S`

`60 GOTO 60`

_Important: You should first create tiles before exporting, this will be solved later _

## Target System Menu

This menu will allow you to select the target system, for the moment it is just there but it does not do anything yet!

## WORK IN PROGRESS

The Retrotool is constantly being updated with bug-fixes and new features, so do not be surprised if something doesn't work anymore, disappears or suddenly reappears. DO not hesitate to report any issues you find here.

Also, if you have any suggestions please do not hesitate to send them to me, they are all welcome!


## THANKS

Thanks to everyone that helped with testing and with new features requests, specially to [JOS (@TessMSX)](https://twitter.com/TessMSX) for following the tool from the beginning.

Stay tuned for more new stuff!