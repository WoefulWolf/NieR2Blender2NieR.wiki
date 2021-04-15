### 1. When exporting the .wmb, the textures in Blender's viewport are not used, all textures are stored & referred to in the .wtp
- This means that modifying the textures stored in the .wtp will modify what is shown on the character
### 2. If you use a custom texture or something that isn't native to the original model, you will have to export a new .wta & .wtp
- This also means that you will have to compile it in a new .DAT file (separate from the .DTT)
### 3. Go to `Output Properties` tab in Blender, scroll down to the bottom and you will see `NieR:Automata WTP/WTA Export`
### 4. Click `Purge Materials` to free any materials that aren't used in the scene.
### 5. Click `Fetch NieR:Automata Materials` to retrieve the table of all materials & identifiers used by objects in the scene.
### 6. Choose `Select Textures Directory` and choose the folder `nier2blender_extracted/#####.dtt/textures/` of your corresponding model.
- This will retrieve all the native textures of the model to the table.
### 7. Every mapping on the table (texture_path) that doesn't say "None" can be replaced with a new texture
- Unless it is a new custom shader or identifier, then it will default to "None" as you still need to assign it.
- If you replace a texture_path that says "None" or remove one without adding a replacement, the game won't load.
### 8. To replace textures, press the folder icon next to the path and select your texture file, it must be in the .dds format.
- You can convert your new textures to .dds using Paint.NET or Nvidia Texture Tools (you won't need to convert anything if they are already in .dds format from another NieR Model).
- If your image has transparent parts, export the .dds in DXT3 or DXT5 (as seen in the export menu).
- If your image doesn't have transparent parts, export the .dds in DXT1 (this is to save space, it isn't required).

(Thank you DevolasRevenge)