I'll preface this by saying this information is likely to change in future both when we move to Godot 4, as our understanding of Blender and Godot increase and if the requirements of our models (which for lightspeed at least are pretty basic) grow more complex (e.g animations, custom data, etc.). But we have to start somewhere and so for now this is the process to use when exporting your 3D models from blender.

# What is exported from blender
The following is a list of what data can be exported from blender including the purpose of the data, the format it is saved in and how to export it.

## The scene (.glb)
The first item of data you'll export from blender will be your scene. This can contain one or more objects, however, it should only ever contain objects that are related, so for example a turret and it's stand are related but two spacecraft wouldn't be. You should not export lights or camera (or any other non-visible objects) from your scene. As we haven't exported a multi object scene yet I'm unsure as to whether it is better for the development team if the objects are exported separately or jointly, once we've done the turret model we'll be in a better place to judge but I suspect that it will depend on the complexity of the functionality of the object within godot (collisions, physics etc). Assume for now that single file containing multiple related objects is the preference.

We should probably talk about naming conventions for models at this point, objects in your scene should be named using camel-case starting with an uppercase character, for example Spacecraft or GunTurret. We aren't able to rename mesh objects we import into Godot so it's important to name things based on an agreed convention with the development team. For example all spacecraft must have one object in the scene named as Spacecraft currently, this is expected by the code that updates the colour of decals. For this reason object names should be agreed between developers and designers before hand.

To export your scene, from the main menu select **File > Export > gLTF (.glb/glft)**.

![image](https://user-images.githubusercontent.com/3046287/212586163-973d0b76-445a-4cf0-b77d-339091586116.png)

A dialog will popup that includes a number of export options on the right, you'll need to change some of these settings before exporting your scene:

- **Include > Limit to > Renderable Objects** (We only wont to export objects in the scene that can be rendered (at least at the moment)
- **Mesh > Apply Modifiers** (Make sure this is selected, otherwise for example if you have an object with the mirror modifier applied only one half of it will be exported)
- **Material > Materials > No export** (We don't want to export materials with out objects, we'll export texture maps separately and manually build our materials for objects in Godot - in the future we may change our mind on this but currently I prefer the control/flexibility we gain from manually building materials in godot).

![image](https://user-images.githubusercontent.com/3046287/212586233-be12534b-fbe5-4d05-b2e9-29603acd9343.png)

The filename you use should be the same as that of the primary object, for example Turret.glb in most cases, however, where there are multiple models for the same object (such as for asteroids or spacecraft) a number should be postfixed to filename (e.g Spacecraft01.glb), speak to the development team to determine the number as it may need to match a predefined Id (I recommend naming the blender file (.blend) itself the same).

## Textures in general (.png) 
At the moment I recommend texture images are set at 2048 x 2048 px in size, this might be on the large size but it's easier to scale down (not so easy to scale up), however, for this reason I also recommend leaving plenty of space between islands within your UV map, this is important if we want to scale the textures down later, but also for mipmapping (where the game engine auto shrinks textures when a model is further away). Save textures as PNGs, PNGs are lossless and support alpha if required.

The texture requirements will likely change from project to project, however, for lightspeed all of the textures listed here are require for spacecraft, for other man-made objects it's likely you'd require all but the decal texture
s, and for organic objects it's likely you'd require color, AO and normals.

### Color texture (color.png)
The color (yep we use the american spelling because blender and godot use the american spelling) is what it sounds like,  the base texture map that provides color for an object(s) in the scene.

![image](https://user-images.githubusercontent.com/3046287/212586277-53f05fdf-65aa-4395-9107-cb4b6b9c99ee.png)

### AO (ao.png) (ambient occlusion)
Shadows in godot are projected not ray cast, that means they are simple, they don't support features that you would see in a blender render such as fall off, instead they look like single intensity shadows with at best blurry edges. To help create the illusion of better quality shadows we can use an ambient occlusion texture. This is a texture baked (generated) by blender rendering the shadows (with a ray cast) based on an ambient light source (a light from all directions).

![image](https://user-images.githubusercontent.com/3046287/212586302-d86551b7-1427-46a3-b6e8-ba4a93fb5301.png)

To bake an AO texture watch the video on generating an edge texture and read the section on baking your textures at the bottom if this page, once you've done this take a look at the material node graph below which shows you how to set up your nodes for ao rendering.

![image](https://user-images.githubusercontent.com/3046287/213018245-38e687a6-d18a-4ae1-bb22-8ff71d7c62b1.png)


### Edges (edges.png) (or cavities)
Edges attempts to produce an effect similar to blenders viewport cavity effect (which you likely have enabled when viewing your scene). It adds highlights to the edges of objects within your scene and can either be baked into the color texture (by using gimp to overlay the edges texture on to the color texture) or can be applied as a details mask and texture against a material in godot. 

If this texture is kept separate we use godot's material detail feature (applying the edges texture as both a mask and albedo), this is more convenient because it means you don't need to manually combine the color and edges textures as part of the process, however, if it turns out that there's a negative impact on performance for this may revert to requiring it to be baked into the color texture. 

![image](https://user-images.githubusercontent.com/3046287/212586330-499d23aa-7f77-4691-95fd-13c2cfd27be3.png)

To generate/bake an edges node in blender follow the steps in this video tutorial: https://www.youtube.com/watch?v=JMMy-xqrwdw if you prefer to watch a video..

### Emissions (emissions.png)
Emissions don't actually emit light so this the name is a little misleading, I would describe emissions as a way to paint certain areas of a model as unshaded, that is the color is unaffected by light (and shadows) so if you add a white block to the emissions texture it will appear 100% white in the game no matter what, it will be unaffected by any shadow cast or AO. Emission maps are useful for representing thruster jets or lighting on an object, one thing to remember is that because it does not actually emit light you will need to include falloff/bleed from the light emitting areas within the texture or the effect may look sharp/unrealistic. 

![image](https://user-images.githubusercontent.com/3046287/212586439-4669fb0e-5741-4c64-82f9-63f434113fe8.png)

### Normals (normals.png)
Normal maps can be used to add additional details (usually fine details like panel edges) to an object without increasing the polygon count (they work similar to depth maps but in a normal map RGB information represents the XYZ coordinates of a point). I've not had much of a play with normal maps, typically you bake them in blender from a higher resolution version of your model (not an approach we'll be looking to take at this time), but in experimenting it's possible to create normals maps for simple details (such as panel seams) by manually tracing the lines drawn on a color map into a separate image using the relevant RGB values. I imagine this is something that can be improved over time, but even with my limited time creating experimenting with them their potential to add detail is clear (especially for the close up view in the pilot setup).

![image](https://user-images.githubusercontent.com/3046287/212586385-c7cfc601-8fe1-4fb4-b360-79b8952943ed.png)

### Decals (decals.png)
For spacecraft there is a special case texture that is used to apply decals to the object that can be recolored via gdscript (e.g the player can set their own colours as part of the pilot setup). The Ddcals textures should be a single transparent texture with the decals marked out in 2 different colors, either #FFFF00 or #00FFFF. Any colors other than these will be ignored.

![image](https://user-images.githubusercontent.com/3046287/212586403-37eb2b59-8067-47c8-9f76-3a2fab8d90ac.png)


# Baking textures

The first requirement when baking textures is that you use the cycles engine not the Eevee engine, in fact switching to use the Cycles engine for your projects would be my recommendation overall as it seems better suited to low poly modelling and generating textures to accompany them. To change the engine select the Render properties tab (right pane, lower section) and then for Render Engine select Cycles.

> **NOTE** You cannot bake a texture for an object unless the UV map is in place for it. Also baking can take a VERY long time if you leave the standard parameters in place, under Render properties > Sampling > Render set the Max samples to 32.

Textures are baked within shading mode (so enter Shading mode). To bake a texture you'll need to add an Image texture node within the active material of the object you are trying to bake, then add an image using the Image texture node you just added (remember the size specifications of 2048 x 2048 px given earlier). This is the image we'll be baking to.

To perform the bake, with the object and image texture node selected, open the Render properties tab, open the Bake section, set the Bake Type to Ambient Occlusion and then select the Bake button. This may take a few seconds, a progress bar will appear at the centre of the bottom of the UI.

Once your texture has been baked it should be displayed in the bottom right quadrant of the screen, from here you can save the texture out via the hamburger menu > Image > Save as...

![image](https://user-images.githubusercontent.com/3046287/213015454-6ed2d9a4-56f1-4233-bf31-1b2277434bce.png)


