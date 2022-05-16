# Loading a 3D Token
To get a 3D Token into 3d Canvas simply open the 3D Tab on the token configuration and select your 3D Model.
If the rotation is incorrect, 99% of the times you can fix it by setting an X Rotation of 270 degrees

# Token Configuration
 
### 3D Model
This is the 3d model you want to load.

### Texture
This is the texture applied to the 3d model, if no model is present in the 3D Model field this image will be used as a "stand up" 2d image. animated formats are supported.

### Material
You can change how the material of the model looks, keep in mind that this is supported only for simple models. When using standups it's suggested to use the Basic material so they don't get darkened by shadows. The Texture/Color option will preserve the original model data while modifing only those two parameters (this is suggested for 3d models included in the 3D Canvas Compendium).

### Color
This is the color to use for the model, this will also colorize "stand up" images.

### Animation Index: If the model has multiple animations you can chose which one to use - keep in mind that you can use macros to change this number and it will be updated live in the 3d canvas.

### Offeset parameters: Rotation and Offset parameters are usefull to move your model, usually this won't be necessary and you will be at moste setting the Rotation X to 270 for converted STLs but you have the option.