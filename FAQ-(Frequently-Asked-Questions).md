## How do I fix the add-on not showing up in Blender?
Maybe try installing the add-on manually; Extract the downloaded ZIP. Place the `blender2nier` folder into your Blender's Addons directory: `/Blender/2.8x/scripts/addons/` (either in Blender's program files or app-data).

## How do I enable alpha (transparency) for my exported model?
In Blender, select your model's material. Scroll down to the materials `Custom Properties`. In this list, look for a parameter titles `0_UseAlpha_5` (or something similar) and set this to `1.0`. As expected, having this set to `0.0` disables alpha.

## How do I fix "blocky/pixelated/low poly" models?
https://github.com/WoefulWolf/Blender2NieR/wiki/How-to-fix-%22blocky-pixelated-low-poly%22-DLC-models