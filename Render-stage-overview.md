# deferred rendering in jThree

In this version of jThree, light pre-pass rendering method is used for shading. It is modern technique for renderer.
This article is brief summary to describe this technique.

## render stages

Unlike to forward shading, deferred rendering needs to render many steps even if only 1 object in the scene.
