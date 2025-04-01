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
8. Tile Preview: A preview of the tile. [Unlike the default hex](https://github.com/Aidymouse/Hexfriend/wiki/Hexfriend-Quirks#the-default-hex-is-not-a-true-hexagon), it is a true hexagon sitting in a 300px by 300px square.
9. Tile Name: The name of this tile
10. Rotate Orientation Button: Rotates the hex in the tile preview to a pointy-topped hex (or back to a flat-topped hex).
11. Duplicate Tile Button: Creates a new hex with the same colors and symbol.
12. Delete Tile Button: Deletes the current tile.
13. Background Colour: Changes the colour of the background.
14. Upload Symbol Button: Lets you upload (or replace) the current symbol.
15. Symbol Colour: Changes the tint of the symbol. See [Symbol Colour](#symbol-colour) below for an explanation.
16. Symbol Scale: The symbols size is a percentage of the hexes height (if flat-topped) or width (if pointy-topped). See [Symbol Size](#symbol-size) below for an explanation.

## Symbols
A symbol is the picture on a hexagon.

#### Symbol Size

The size of a symbol is represented as a proportion of the hexes width (for flat-topped hexes) or height (for pointy-topped hexes). For this reason, square images work best, as a pointy-topped hex of the same dimensions as a flat-topped hex (that is, rotated 90 degrees) will have a width equal to the height of the flat-topped hex. I find about 100px by 100px is good (because hexes are pretty small anyway), but larger hexes will display better close up.

The following examples both have the symbol size set to 100%.

![A tile with a square symbol. It's the same size on both orientations of hex.](https://raw.githubusercontent.com/Aidymouse/Hexfriend/refs/heads/master/wiki/tileset-how-to/square-symbol.png)

![A tile with a rectangular symbol, taller than it is wide.](https://raw.githubusercontent.com/Aidymouse/Hexfriend/refs/heads/master/wiki/tileset-how-to/rect-symbol.png)

Because of it's size, the rectangle stretches to 100% width on the pointy-topped hex, but because it maintains aspect ratio, it extends off the top! This can lead to some ugly maps.

![image](https://github.com/user-attachments/assets/bbff6c8b-bb4a-48f3-bf85-e4c6163f73d5)

#### Symbol Colour

Typically, hex symbols are created in **white** and get tinted a colour in the Tileset editor. Because of how the code works, symbols are colored with a tint.

When done correctly, the tint matches the symbols colour.

![A hex tile with a white symbol tinted green. It's smiling.](https://github.com/user-attachments/assets/c237cc7e-ef59-40a9-b218-cb5adbe2e516)

If the symbol is coloured itself, a white tint equals a coloured symbol. This can be quite confusing, so I don't encourage it, but if you want symbols with more than a handful of colours, you may need to leave the symbol colour as white.
![A hex tile with a symbol that is red, which means it's tint is white. So the ball shows white and the symbol is red. Confusing! As such, the face is frowning.](https://github.com/user-attachments/assets/df91e9e0-314a-49ec-b7bc-3aca3b083917)

Tint is additive to the color of the symbol, which means it's basically mixed with the symbol. If you upload a symbol of a colour that isn't white, the color will mix with it. The default tiles play with shades of grey to create an effect.

![A hex tile with a white symbol tinted green. It's smiling.](https://raw.githubusercontent.com/Aidymouse/Hexfriend/refs/heads/master/wiki/tileset-how-to/grey-tilesets.png)

