# GLSL coding rule

```glsl
precision mediump float;

attribute vec4 position;    //attribute variable is lower camel case

uniform vec3 lightDirection;//uniform variable is lower camel case

varying vec3 vNormal;       //varying variable is camel case with 'v' as a prefix.

vec2 getSomethingVector(float somethingArgument) // function name should be lower camel case, argument name is also lower camel case
{
   return vec2(1,somethingArgument);
}

void main(void)
{
   float result;//local variable is lower camel case
}
```