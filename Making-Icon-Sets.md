*Up to date as of Hexfriend v3.1 (4 September 2025)*

The Icon Set builder is located in the settings pane.

<img width="296" height="530" alt="image" src="https://github.com/user-attachments/assets/96876b54-e70f-491a-8900-b0ed2c0dcf36" />

An icon in Hexfriend is just an image that you can place on a hex.

![Annotated Icon set builder](TODO)

1. Exit Icon set Builder Button - exits the icon set builder and returns to the main map screen
2. Icon set Name - The name of this icon set
3. Icon set author - The name of the author of this icon set
4. Supported hex orientations -  This dropdown lets you select which orientation your icon set supports, in case it does not support both., such as if the icons are set up to synchronise with specific hex dimensions for the purposes of tiling (see [Scale Modes](link TODO)).
5. Icon set version - For your own tracking :)
6. Import icon set button - Lets you import an icon set (.hfis) into the builder
7. Export icon set button - Exports and downloads the icon set as a local .hfis file on your computer
8. Selected icon button - The currently selected icon is highlighted green
9. New icon button - This button opens an image picker dialog that lets you add a new icon.
10. Icon preview - The preview of your icon on a placeholder hex.
11. Icon name - The name of this icon
12. Icon preview controls - In order they are...
  - Change preview orientation - Changes the preview hexes orientation from flat-topped to pointy-topped and vice versa
  - Duplicate icon - Creates an exact copy of the icon
  - Delete icon - Deletes this icon from the set
13. Preview hex controls - Lets you change attributes of the background hex in the icon preview, including width, height, and color.
14. Icon tint - The color of the icon. This is applied as a tint on the icon, not a replacement, meaning it will be mixed with the color of the uploaded image. It is recommended icons are uploaded in plain white and tinted to the desired color.
15. Icon rotation - Controls for changing the default rotation of an icon. In degrees. The buttons either side of the slider allow rotation by 60 degrees (one hex face).
16. Icon scale mode - The desired scale mode for this icon. (See Scale Modes)
17. Icon scale controls - Depends on the scale mode of the icon. Either...
  - Proportion of Hex (Relative scale mode) - The percentage of the target hexes smallest dimension that the icon should take up.
  - Proportion of Width and Height (By Dimension scale mode) - The percentage of the target hexes width / height that the icons width / height should take up.

## Scale Modes

Icons are sized based on their target hex (the hex they are placed on).

The size of the icon is based on a provided size value which is scaled to a true icon scale based on the dimensions of the target hex.

There are two possible methods (called Scale Modes) that are used to perform this calculation. The method is determined per icon by the icon set creator when the icon is created.

### Relative
This scale mode is designed to give the best fit for an icon of any dimension. This is best for icons that are designed as stamps.

![Image of houses](TODO)

### By Dimension
This scale mode ensures the texture takes up the exact percentage of an icons width / height at all times. This is best for icons that are designed to tile the hex plane.

![Image of train tracks](TODO)