## How do I fix the add-on not showing up in Blender?
The add-on currently does not work great with Blender's install from ZIP file option (my directory layout is a bit off). To fix this, please install the add-on manually; Extract the downloaded ZIP. Place the `blender2nier` folder (found inside) into your Blender's Addons directory: `/Blender/2.8x/scripts/addons/` (either in Blender's program files or app-data).

## How do I enable alpha (transparency) for my exported model?
In Blender, select your model's material. Scroll down to the materials `Custom Properties`. In this list, look for a parameter titles `0_UseAlpha_5` (or something similar) and set this to `1.0`. As expected, having this set to `0.0` disables alpha.