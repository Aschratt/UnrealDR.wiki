The `CameraSeeThroughComponent` allows you to use the front cameras of your Virtual Reality HMD to enable visual see-through (VST). It enables stereo-vision by capturing the frame buffer from two front-facing cameras, so currently only devices with (at least) two cameras are supported.

## Enable Camera Vision

The `CameraSeeThroughComponent` is typically attached to a `CameraComponent`. For example, if you want the user to simply switch the VR HMD into see-through mode, create a new pawn blueprint. Add two components to the pawn's *DefaultSceneRoot*: a *Camera* and a *Camera See Through* as a child of it, like so:

![Component Hierarchy](https://github.com/Aschratt/UnrealDR/blob/main/docs/images/CameraSeeThrough/wiki/component_hierarchy.jpg)

The component works by capturing the HMD's camera frame buffer from for each eye and passing it to a material. This material is then assigned to each of the view planes, that are placed in front of the camera. The material can then use the textures to manipulate the image drawn for each eye. Note that the material is also responsible of drawing the correct image for each eye. 

### Visual See Through

To select a material that handles the processing of the camera images, select the *Camera See Through* component and search for *UnrealDR*, *Camera Stream* under the component details. The material can be set in the *Camera Image Material* property. If you just want to pass the camera images to the user's vision, you can select the `SeeThoughMaterial` from the plug-in contents.

![Material Selection](https://github.com/Aschratt/UnrealDR/blob/main/docs/images/CameraSeeThrough/wiki/material_selection.jpg)

### Chroma Keying

Of course, VST on itself does only allow for augmented reality, but not diminished reality. If you want to alter the user's vision, you have to decide which region of the image should be removed and how they should be replaced. There are different approaches to this. The most simplistic one, implemented by UnrealDR is *Chroma-Keying*, which looks for a color key and blends in a texture parameter in the detected region. To use chroma keying, instead of selecting the `SeeThrougMaterial` for the camera see through component, use the `ChromaKeyingMaterial`. If you want to have control over the color key or other parameters, you can create a material instance and use this instance instead. Most of the parameters used in the material are directly forwarded to the `Chroma_Key_Alpha` material node.

- *Chroma Color*: the color key to inpaint.
- *Alpha Cutoff Min*/*Alpha Cutoff Max*: min/max value of the chroma range.
- *Lower Alpha Threshold*: applied after chroma keying to set the opacity to *1.0*, if the alpha value is above this threshold. You can disable this behavior by setting the parameter to *1.0* itself.
- *Despill Cutoff Max*: the upper bound of the despill chroma range.
- *Despill Amount*: the alpha factor for the despill mask.

(For more information on how this shader is implemented, check out [this](https://www.unrealengine.com/en-US/tech-blog/setting-up-a-chroma-key-material-in-ue4) blog).

### Preview View-Frustum

You can enable per-eye view frustum preview by enabling the `showFlags.CameraFrustums` from the console or by activating the setting for your editor viewport. To do this, select *Show*, *Advanced* and click *Camera Frustums* in your current viewport.