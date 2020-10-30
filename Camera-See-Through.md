The `CameraSeeThroughComponent` allows you to use the front cameras of your Virtual Reality HMD to enable visual see-through (VST). It enables stereo-vision by capturing the frame buffer from two front-facing cameras, so currently only devices with (at least) two cameras are supported.

## Enabling Visual See-Through (VST).

The `CameraSeeThroughComponent` is typically attached to a `CameraComponent`. For example, if you want the user to simply switch the VR HMD into see-through mode, create a new pawn blueprint. Add two components to the pawn's *DefaultSceneRoot*: a *Camera* and a *Camera See Through* as a child of it, like so:

![Component Hierarchy](https://github.com/Aschratt/UnrealDR/blob/main/docs/images/CameraSeeThrough/wiki/component_hierarchy.jpg)

The component works by capturing the HMD's camera frame buffer from for each eye and passing it to a material. This material is then assigned to each of the view planes, that are placed in front of the camera. The material can then use the textures to manipulate the image drawn for each eye. Note that the material is also responsible of drawing the correct image for each eye. 

To select a material that handles the processing of the camera images, select the *Camera See Through* component and search for *UnrealDR*, *Camera Stream* under the component details. The material can be set in the *Camera Image Material* property. If you just want to pass the camera images to the user's vision, you can select the `SeeThoughMaterial` from the plug-in contents.

![Material Selection](https://github.com/Aschratt/UnrealDR/blob/main/docs/images/CameraSeeThrough/wiki/material_selection.jpg)

### Preview View-Frustum

You can enable per-eye view frustum preview by enabling the `showFlags.CameraFrustums` from the console or by activating the setting for your editor viewport. To do this, select *Show*, *Advanced* and click *Camera Frustums* in your current viewport.