
 
This shader will not automatically look good without some artistic knowledge of lighting. The default settings are a demo suggestion for most basics settings to extend from. I cannot soften this blow learning.

This shader looks best for 2 to 5 tone toon styles, you can do hard or soft tones and pick different levels of realism with the specular settings and rims. As well as use matcaps to borrow "baked" setups without effort.

### What you need to begin
Understand how toon lighting emulates the art, understand how Unity Standard Specular works. You should have knowledge balancing between None Physically Based Rendering (NPR) and Physically Based Rendering (PBR) light concepts. 
You should also grasp how to setup Unity scene lights. Understand how to use direct lights and point & spot lights, understand how to set ambient baked colors (GI) and setup light probes, and how to setup a skybox or reflection probes, all in purpose for debugging your shader settings and calibrate. I recommended nearly white settings in your scene. Test lights with and without shadows.


### Setup for beginners
The default settings are a demo suggestion for most basics settings and you should play with them. To begin study the differences between diffuse toon ramps, specular shine, environmental reflections, rim lighting, matcaps, and emission. Try and shut them all off, and then enable and try to make them exaggerated.

### Importing a mmd effect
MMD models typically uses toon ramps and matcap. You have the tools to remap these with ACLS. Split the mesh materials as each matcap and ramp was used. Matcaps should be set as type: Diffuse. Specular, or Emission, please set you matcap in similar appearance.  
The toon ramp "texture" is not used directly instead you must convert the typical 3 tones into the slider based tone system in ACLS. To do this color pick the primary colors into the Forward/Core/Backward color blocks and then set the _Step_ and _Feature_ settings to match the ramp.  
To mask matcap features, these mask share  the primary true dynamic effects: Use the diffuse matcap mask, specular mask, and emission mask to control the matcap visibility per material.


### Alpha
Its important to use the right shader variants for alpha effects:
* Use `ACLS_Toon_AlphaTransparent` for emotive alpha surfaces (like face blushes) or panels over solids ONLY. Do not apply on hull or materials that lay on itself or simlar it will not sort! This is using alpha test queue and limited in sorting. Repeat do not let the material mesh lay on itself.
* Use `ACLS_Toon_AlphaTransparent_Dither` for alpha that needs to self sort! This effect, well visibly limited with a screen space dither pattern is a powerful compromise. Your editor needs MSAA enabled for the dither effect to scale smoothly. Understand how use use MSAA settings in your project or game.
* Currently there is no true transparency in this shader as shadows are a factor which needs inclusion.  

Play with the `zwrite` setting depending on context, usually keep it on unless you need to worry about background layering.