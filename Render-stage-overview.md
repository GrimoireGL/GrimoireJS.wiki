# deferred rendering in jThree

** This specification is working in progress**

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

![](https://i.gyazo.com/5f036fd43ae260a072fa4d2a6c3244dd.png)
![](https://i.gyazo.com/ce83f980e8deec750bf49bf9dad91135.png)

### G-buffer generation

This step is used for generating G-buffer that is used in lighting step.

![](https://i.gyazo.com/5d50ca5bf09de58aa7ba5a52e3785655.png)

NOTE:
* Normal X and Normal Y is compressed.
* Normal and Depth is stored in view-space value.

This is texture ids to be used for managng textures.

|Texture name|texture id|
|:-:|:-:|
|G buffer -1|gbuffer.primary|
|G buffer -2|gbuffer.secoundary|
|G buffer -3|gbuffer.third|

![](https://i.gyazo.com/c92e5cc073955c60908276cc1ecf9fd1.png)

* Upper left -> G-buffer 3
* Lower left -> G-buffer 1
* Lower right -> G-buffer 2

### G-buffer -1 (Primary G buffer) 

Primary G buffer contains the elements below.

* Normal
* Depth
* Specular coefficient

Therefore, these input variable are needed as uniform variable.

* matrix Model-View-Projection
* matrix View
* matrix inverted projection
* float specular coefficient

Attribute varibales
* position
* normal

#### G-buffer-2 and G-buffer-3

These buffer is very simple to write. You can see actual code.

### Lighting

In this step, jThree generates 2 of lighting buffer.

* Diffuse lighting buffer  8bit Uint RGB
* Specular lighting buffer 8bit Uint RGB

![](https://i.gyazo.com/500b50cc68c96906535645b73c1ddaba.png)

All light parameter is passed by texture. It means all of light parameter is transformed into texture dynamically.
This is light parameter texture structure.

![](https://i.gyazo.com/47f477322505d33bfb6c79073735bfd8.png)

### Forward shading

In this step, the 2 of lighting buffer is used as input texture.
And each material can calculate specific shading.

## Render stage class specification

Each render stage class extends RenderStageBase. This chapter describes how RenderStageBase should be extended.
This is interfaces should be overridden.
```typescript
class RenderStageBase extends JThreeObject {
	constructor(renderer: RendererBase) {
		super();
		this.renderer = renderer;
	}

	/**
	 * This method will be called before process render in each pass
	 */
	public preBeginStage(scene: Scene, passCount: number, texs: ResolvedChainInfo) {

	}
	/**
	 * This method will be called after process render in each pass.
	 */
	public postEndStage(scene: Scene, passCount: number, texs: ResolvedChainInfo) {

	}

	public render(scene: Scene, object: SceneObject, passCount: number, texs: ResolvedChainInfo) {

	}

	public needRender(scene: Scene, object: SceneObject, passCount: number): boolean {
		return false;
	}

	public getPassCount(scene: Scene) {
		return 1;
	}

	public get TargetGeometry(): string {
		return "scene";
	}

	public applyStageConfig() {
		//cull enabled/disabled
		this.applyStageConfigToGLFeature(this.RenderStageConfig.cullFace, GLFeature.CullFace, true);
		this.applyStageConfigToGLFeature(this.RenderStageConfig.depthTest, GLFeature.DepthTest, true);
		//cull face direction
		if (!this.RenderStageConfig.cullFront) {
			this.GLContext.CullFace(GLCullMode.Front);
		} else {
			this.GLContext.CullFace(GLCullMode.Back);
		}
		this.resetActiveTextures();
	}

	public get RenderStageConfig(): RenderStageConfig {
		return {
			cullFace: true,
			cullFront: false,
			depthTest: true
		};
	}
}
```

Any class extends RenderStageBase should override these 3 of properties below.

### RenderStageConfig getter

```typescript
	public get RenderStageConfig(): RenderStageConfig {
		return {
			cullFace: true,
			cullFront: false,
			depthTest: true
		};
	}
```

This is configuration that implies how RenderStage should be drawed.
In this configuration, you can specify these configs below.

* Culling configuration
* Depth test configuration
* Blend configuration

### TargetGeometry getter

This getter should return the value being type of string. These 3 pattern is valid for this getter.

|name|description|
|:-:|:-:|
|scene|Default value. This means the geometry passed into RenderStage will be all geometry in scene.|
|quad|This means the geometry passed into RenderStage will be just a quad geometry. This is intended to use in post effect|
|cube|This means the geometry passed into RenderStage will be just a cube geometry. This is intended to use in SkyBox|