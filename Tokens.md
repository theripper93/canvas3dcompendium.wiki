# Loading a 3D Token
To get a 3D Token into 3d Canvas simply open the 3D Tab on the token configuration and select your 3D Model.
If the rotation is incorrect, 99% of the times you can fix it by setting an X Rotation of 270 degrees

# Token Configuration
 
3D Model: This is the 3d model you want to load, FBX, GLB and GLTF files are supported - if your file is in a different format check resources(3d).md for the conversion process (it's pretty easy)
Texture: This is the texture applied to the 3d model, if no model is present in the 3D Model field this image will be used as a "stand up" 2d image. animated formats are supported
Material: You can change how the material of the model looks, keep in mind that this is supported only for simple models. When using standups it's suggested to use the Basic material so they don't get darkened by shadows. The Texture/Color option will preserve the original model data while modifing only those two parameters (this is suggested for 3d models included in the 3D Canvas Compendium)
Color: This is the color to use for the model, this will also colorize "stand up" images
Draggable: Whether to enable or not mouse interaction, usefull for scenery models that you don't want to drag around during gameplay
Always Visible: Since tokens in the 3d view follow vision rules from the 2d view - you can force certain models to always be visible (usually scenery/props)
Animation Index: If the model has multiple animations you can chose which one to use - keep in mind that you can use macros to change this number and it will be updated live in the 3d canvas.
Offeset parameters: Rotation and Offset parameters are usefull to move your model, usually this won't be necessary and you will be at moste setting the Rotation X to 270 for converted STLs but you have the option. Scale is scale :P.
Collision Plane: If enabled this model will be used for collision calculation when dragging. Keep in mind that complex models might not work.