* We have switched to version 2.80+, all files before Factorio 1.0 were saved in 2.79 or earlier.
* It is strongly recommended to use the V-tools 2 addon https://github.com/V453000/V-tools-2

* Every .blend file has View layers set up, with compositor nodes for file output.


### Compositor nodes for output file paths
* The compositor nodes are generated using V-tools “Generate Nodes” function.
* To output AO, Height or Shadow passes corectly, the View layer name must end with:

* “-main” for AO. This view layer is used as the main pass, and as an extra it also outputs the AO.
* “-height” for height map. This view layer will output only the height pass through material override. The material, and the override is automatically set by “Generate Nodes”. The “HEIGHT” material can be tweaked if the color range isn’t right for the model.
* “-shadow” for shadow. The Shadow pass will automatically be enabled, and “ShadowShitter” compositor node will be created and added into compositor nodes automatically by “Generate Nodes”.

### Rendering on multiple computers
Some scenes with many frames can greatly benefit from rendering on multiple computers. This is simply set by making the Scene output path something like a cache folder, enabling Placeholders and disabling Overwrite, all of which are automatically set by “Render on multiple computers”.
Note that the cache must be deleted each time before a new render is ran.

“Render on single computer” will reverse these settings, notably setting the Scene file output to “//OUTPUT\x\x_” which we use most of the time.


# Other
## Images / textures
* finalized .blend files should either have all images packed, or all of the images should be in /textures folder.

* V-tools has “Pack images” function, which is identical to File - External files - Pack all.
* V-tools has “Unpack images” function, which is a bit different from File - External files.



