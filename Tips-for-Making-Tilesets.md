# Making Tilesets

Did you know Hexfriend has a tileset builder? It's in settings.

![Hexfriends Tileset builder is in Settings, under Tilesets.](https://raw.githubusercontent.com/Aidymouse/Hexfriend/refs/heads/master/wiki/tileset-how-to/builder-in-menu.png)

A tile in Hexfriend consists of
- A static background color
- A symbol (e.g. a tree)

![A green hexagon with a tree on it. The green is the background, the tree is the symbol.](https://raw.githubusercontent.com/Aidymouse/Hexfriend/refs/heads/master/wiki/tileset-how-to/sample-tile.png)

## How to use the Builder

![The tileset builder. Subsequent numbers relate to elements on the screen.](https://raw.githubusercontent.com/Aidymouse/Hexfriend/refs/heads/master/wiki/tileset-how-to/tileset-builder.png)

1. Exit Builder Button: Exits the tileset builder
2. Tileset Name: The name of this tileset
3. Tileset Author: The author of the tileset (you!)
4. Tileset Version: The version of the tileset. Can be helpful if you update the tileset.
5. Import: Imports a Hexfriend tileset (.hfts) into the builder so you can edit it.
6. Export: Exports the tileset in the builder to a .hfts file that can be used in Hexfriend.
7. New Tile Button: Adds a new tile to the builder. You can also drag tiles around to re-order them.
8. Tile Preview: A preview of the tile. It's 
9. Tile Name: The name of this tile
10. Rotate Orientation Button: Rotates the hex in the tile preview to a pointy-topped hex (or back to a flat-topped hex).
11. Duplicate Tile Button: Creates a new hex with the same colors and symbol.
12. Delete Tile Button: Deletes the current tile.
13. Background Colour: Changes the colour of the background.
14. Upload Symbol Button: Lets you upload (or replace) the current symbol.
15. Symbol Colour: Changes the tint of the symbol. See **Symbol Colour** below for an explanation.
16. Symbol Scale: The symbols size is a percentage of the hexes height (if flat-topped) or width (if pointy-topped). See **Symbol Size** below for an explanation.

## Symbols
A symbol is the picture on a hexagon.

**Symbol Size:** The size of a symbol is represented as a proportion of the hexes width (for flat-topped hexes) or height (for pointy-topped hexes). For this reason, square images work best, as a pointy-topped hex of the same dimensions as a flat-topped hex (that is, rotated 90 degrees) will have a width equal to the height of the flat-topped hex. I find about 100px by 100px is good (because hexes are pretty small anyway), but 


**Symbol Colour:** Typically, hex symbols are created in **white** and get tinted a colour in the Tileset editor.

Because of how the code works, symbols are colored with a tint. Tint is additive to the color of the symbol, which means it's basically mixed with the symbol. If yo


