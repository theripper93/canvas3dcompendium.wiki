## Required Modules
The following modules are all required for 3D Canvas to function, you must install them or you will not be able to enable 3D Canvas:

* [Lib Wrapper](https://foundryvtt.com/packages/lib-wrapper): Library module for multi module interaction
* [Socketlib](https://foundryvtt.com/packages/socketlib): Library module for sending commands between clients
* [Wall Height](https://foundryvtt.com/packages/wall-height): To handle wall size
* [Better Roofs](https://foundryvtt.com/packages/betterroofs): For tile logic and for Levels to function
* [Levels](https://foundryvtt.com/packages/levels): To handle 3d vision and other 3d logic

## Recomended Modules
The following modules are not strictly required but all provide enhancements to the 3D Experience:

* [3D Canvas Compendium](https://theripper93.com/#/module/canvas3dcompendium): **Higly Recomended**, this module contains assets that you can use in 3D Canvas, such as 3D Tiles, Skyboxes, HDRIs and Miniatures.
* [3D Canvas Token Collection](https://github.com/theripper93/canvas3dtokencompendium): **Higly Recomended**, A collection with 1000+ Hero tokens and every DnD5e creature and more.
* [Levels - Automatic Cover Calculator](https://theripper93.com/#/module/levelsautocover): With this module you will be able to calculate cover in 3D, the module is customizable and compatible with all systems.
* [Levels - Volumetric Templates](https://theripper93.com/#/module/levelsvolumetrictemplates): This module will automatically target in 3D when you place a template (AoE) calculating spheres, cones etc...
* [3D Portraits](https://theripper93.com/#/module/three-actor-portrait): With this module you can have 3D Portraits on your sheets, Import HeroForge miniatures both in portraits and as tokens on the board and enable 3D Models previews in the filepicker (if you have Filepicker+)
* [Filepicker+](https://theripper93.com/#/module/filepicker-plus): If you have 3D Portraits you will se 3D Previews when hovering over 3D Files.
* [Combat Booster](https://foundryvtt.com/packages/combatbooster): By enabling the Pan Camera to Current Combatant and having AutoPan enabled in the 3D Canvas Settings you will have a nice Turn-Based-RPG Style camera.
* [Auto-Rotate](https://foundryvtt.com/packages/autorotate): This module will automatically set the rotation of tokens when moving or targeting, this will reflect in 3D and give your minis the correct orientation.
* [Automated Animations](https://foundryvtt.com/packages/autoanimations): Set up Special Effects on item use without the need to fiddle with macros.
* [Drag Ruler](https://foundryvtt.com/packages/drag-ruler): Change the 3D Ruler color based on how much movement that specific token has.
* [Splatter](https://foundryvtt.com/packages/splatter): Add special effect when a token gets damaged.

## Your First 3D Scene

Now that you are setup with all the modules you need let's get into 3D.

As a GM you can enable 3D on any map by pressing the **Toggle 3D Mode** button (<img src="https://user-images.githubusercontent.com/1346839/168565538-5f408c18-6055-4eb4-9a17-91fb3a247976.png" width="24" height="24"/>) located under the **Token Controls** (<img src="https://user-images.githubusercontent.com/1346839/168566514-2e40d1ae-9965-4eef-a102-b7b69403efdc.png" width="24" height="24"/>)
You can try this in your existing maps, enabling 3D Mode will not make any changes to your original 2D Scene!

Lost with how to navigate in 3D? Check the [Controls](https://github.com/theripper93/canvas3dcompendium/wiki/Controls) Page!

Now that you are familiar with enabling the 3D Mode, Let's make a simple 3D Scene.

1. Create a new Scene
2. In the Scene Configuration, in the 3D Tab, enable "**Enable for Players**" and "**Enable 3D on Load**" and "**Use 3D Geometry for Sight Calculations**" and Save the scene configuration.
3. Download a 3D Model to use as map (Let's use [THIS](https://sketchfab.com/3d-models/arena-game-level-design-2af935c72b0d4e758ef5ad376d0dba32) model for this example) - Chose the **GLTF format**.
4. Extract the whole downloaded folder and copy (or upload if on remote hosting) the extracted "arena_-_game_level_design" folder to your Foundry VTT user data (at the moment it's not possible to upload 3D Models directly in Foundry, but this should be possible with V10).
5. In your newly created scene, enter 3D Mode and navigate to the Tiles Layer, click the Folder icon and browse to the "scene.gltf" file. Drag n Drop it onto the scene. **Note: If you open the File Browser while in 2D Mode it will show images instead of 3D Models!**
6. In your compendiums, in the sidebar, locate the "3D Canvas Macro Compendium", select your tile by clicking on it (A gizmo and an orange box will appear) then run the "Fit Tile To Scene" Macro.
7. Drag some tokens from the sidebar to the scene and start playing in 3D!

### What next?
Now that you are familiar with basic 3D Canvas functionality, it's highly suggested that you install [3D Canvas Mapmaking Pack](https://theripper93.com/#/module/canvas3dcompendium) and [3D Canvas Token Collection](https://github.com/theripper93/canvas3dtokencompendium) so you have some Tiles, Tokens and Premade Scenes to play around with! It's also suggested that you install [3D Portraits](https://theripper93.com/#/module/three-actor-portrait) and [Filepicker+](https://theripper93.com/#/module/filepicker-plus) to get 3D Previews when you hover over files!

Once that is setup, you can start building your own scenes by using 3D Tiles! To get started:
1. Create a new scene, with the same settings as above.
2. Head to the Tiles Layer
3. You will see a **Controller** icon, this will show you a quick reference of the Tile Builder controls, click it.
4. Open the File Browser by clicking the Folder icon and navigate to "modules/canvas3dcompendium/assets/Tiles"
5. Chose your preferred assets, drag n drop them onto the scene and start building!

Go back to the [Table of Contents](https://github.com/theripper93/canvas3dcompendium/wiki#table-of-contents) to continue your 3D Canvas learning journey!