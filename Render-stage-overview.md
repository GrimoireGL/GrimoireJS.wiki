# deferred rendering in jThree

In this version of jThree, light pre-pass rendering method is used for shading. It is modern technique for renderer.
This article is brief summary to describe this technique.

## render stages

Unlike to forward shading, deferred rendering needs to render many steps even if only 1 object in the scene.
![](https://i.gyazo.com/0fc57349cebf3acd2a657ed594689f9f.png)

### Pre effect step
This step is mainly used for initializing default rendering target.
Skybox is one of example of this step.

### Main rendering step
Scene will be rendered by this step. Only this step can process geometries not quad.
This step will be described later.

### Post effect step
This step is mainly used for adding effect for rendering result.
GrayScale step,Blur step is examples.
In this step, each step process quad geometry. Input is result texture and output is also result texture.

## Main rendering step description

Main rendering step consists of 3 steps.

* G-buffer generation
* Lighting
* Forward shading

### G-buffer generation

This step is used for generating G-buffer that is used in lighting step.

![](https://i.gyazo.com/5d50ca5bf09de58aa7ba5a52e3785655.png)

NOTE:
* Normal X and Normal Y is compressed.
* Normal and Depth is stored in view-space value.

### Lighting

In this step, jThree generates 2 of lighting buffer.

* Diffuse lighting buffer  8bit Uint RGBA
* Specular lighting buffer 8bit Uint RGB

### Forward shading

In this step, the 2 of lighting buffer is used as input texture.
And each material can calculate specific shading.

