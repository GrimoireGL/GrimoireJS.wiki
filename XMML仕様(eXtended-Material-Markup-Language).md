# 概要
WebGLなどOpenGL系に置いて材質を記述するための最低要件はGLSLを書くことであるが、フラグメントシェーダーと頂点シェーダが分割されていたり、マルチパスの場合さらに大量のシェーダーがファイルとして分割されやすく管理が煩雑化しやすい実情がある。
近年では、特にローカル実行環境では動的にCg言語をコンパイルするなどにより、より高レベルな言語からのシェーダーコードの生成が可能で、これにより効率的なマテリアルの管理が可能である。
XMMLは拡張可能な、特にWebGLにおけるマテリアルをより汎用性高く効率的に管理するためのファイルフォーマットである。その目的は以下の通りである。

* 多重に同様のことを記述することを繰り返すことなく、フラグメントシェーダーと頂点シェーダを結合して記述できること。
* 基本的なレンダリングの設定も記述できること。(カリング設定、深度テスト設定、描画優先順序など)
* GLSLにおける変数とJavascriptの変数を二度手間になることなくバインドできること

# 仕様

## GLSLシェーダーのパース
XMMLはXML仕様に基づくマークアップ言語であるが、その一部に含む拡張されたGLSLコードに関して以下に記す。

XMMLにおけるGLSLシェーダーは以下のようにして結合して記述される。

```glsl
        //@import jthree.builtin.vertex

        attribute vec3 position;
        attribute vec3 normal;
        attribute vec2 uv;

        varying vec3 vNormal;
        varying  vec2 vUv;
        varying vec4 vPosition;

        uniform vec4 diffuse;
        uniform vec4 specular;
        uniform vec4 ambient;
        uniform vec3 ambientCoefficient;
        uniform mat4 matMVP;
        uniform mat4 matMV;
        uniform mat4 matV;
        uniform int textureUsed;
        uniform sampler2D texture;
        uniform sampler2D dlight;
        uniform sampler2D slight;

        vec2 calcLightUV(vec4 projectionSpacePos)
        {
           return (projectionSpacePos.xy/projectionSpacePos.w+vec2(1,1))/2.;
        }

        //@vertonly
        void main(void)
        {
          BasicVertexTransformOutput out =  basicVertexTransform(position,normal,uv,matMVP,matMV);
          gl_Position = vPosition = out.position;
          vNormal = out.normal;
          vUv = out.normal;
        }

        //@fragonly
        void main(void)
        {
          vec2 adjuv=vUv;
          gl_FragColor=vec4(0,0,0,1);
          //gl_FragColor.rgb+=ambient.rgb;
          ////calculate light uv
          vec2 lightUV=calcLightUV(vPosition);
          gl_FragColor.rgb+=texture2D(dlight,lightUV).rgb+texture2D(slight,lightUV).rgb;
          gl_FragColor.rgb +=ambient.rgb;
        }
```

以上のコードから以下のようにしてフラグメントシェーダーのコード及び頂点シェーダのコードを得る。

### 頂点シェーダ
1. `//@fragonly`に続くブロックを削除する
2. `//@import`により登録されたシェーダーを挿入する

### フラグメントシェーダー
1. `//@vertonly`に続くブロックを削除する
2. `//@import`により登録されたシェーダーを挿入する
3. attribute変数を削除する

また、各変更がされるとともに、シェーダー中に存在するattribute変数及びuniform変数の型及び変数名をリスト化する。
この際、各変数には設定用のアノテーションを以下のように付加することができる。

```glsl
//@(アノテーション名1:値,アノテーション名2:値,アノテーション名3:値....)
uniform 変数型 変数名;
```

もしくは

```glsl
//@(アノテーション名1:値,アノテーション名2:値,アノテーション名3:値....)
attribute 変数型 変数名;
```

## XMMLのパース

XMML自体はXMLフォーマットに則った仕様であり、上記のシェーダーコードをCDATAを用いて内包する。
以下はXMMLの例である。

```xml
<?xml version="1.0" encoding="UTF-8"?>
  <material name="jthree.basic.phong" group="jthree.basic.forematerial" order="300">
    <uniform-register>
      <register name="jthree.basic.matrix"/>
    </uniform-register>
    <attribute-register>
      <register name="jthree.basic.geometry"/>
    </attribute-register>
    <passes>
      <pass>
        <blend src="1" dest="1"/>
        <depth enabled="false"/>
        <cull enabled="true" orientation="ccw"/>
        <glsl>
          <![CDATA[
          //@import jthree.builtin.vertex

          attribute vec3 position;
          attribute vec3 normal;
          attribute vec2 uv;

          varying vec3 vNormal;
          varying  vec2 vUv;
          varying vec4 vPosition;

          uniform sampler2D dlight;
          uniform sampler2D slight;
          //@(test:variable,test2:variable2)
          uniform vec3 ambientCoefficient;

          uniform vec4 diffuse;
          uniform vec3 specular;
          uniform float brightness;
          uniform vec4 ambient;
          uniform int textureUsed;
          uniform sampler2D texture;


          vec2 calcLightUV(vec4 projectionSpacePos)
          {
             return (projectionSpacePos.xy/projectionSpacePos.w+vec2(1,1))/2.;
          }

          //@vertonly
          void main(void)
          {
          BasicVertexTransformOutput out =  basicVertexTransform(position,normal,uv,matMVP,matMV);
            gl_Position = vPosition = out.position;
            vNormal = out.normal;
            vUv = out.normal;
          }

          //@fragonly
          void main(void)
          {
            vec2 adjuv=vUv;
            gl_FragColor=vec4(0,0,0,1);
            //gl_FragColor.rgb+=ambient.rgb;
            ////calculate light uv
            vec2 lightUV=calcLightUV(vPosition);
            gl_FragColor.rgb+=texture2D(dlight,lightUV).rgb+texture2D(slight,lightUV).rgb;
            gl_FragColor.rgb +=ambient.rgb;
          }
          ]]>
        </glsl>
      </pass>
    </passes>
  </material>
```

### materialタグ

XMMLを構成するトップのタグである。

**属性**

|属性名|説明|
|:-:|:-:|
|name|このマテリアルを識別する名前。ロード後、この名前を用いてインスタンス化できることを想定する。また、シェーダーやプログラムを管理する上でのユニークIDを構成する一部としても利用可能|
|group|このマテリアルの種類。レンダーステージごとに必要となる種類のマテリアルを識別するために利用する。|
|order|このマテリアルの優先描画順序。このorderが若ければ若いほど１ループの中で早めに描画される。|

### passesタグ

XMML内のpassを複数個内包するタグである。属性は特に持たない。

### passタグ

レンダリング時のパスを指定するタグである。glslタグを含むことが必要であり、かつblendタグ、cullタグ、depthタグを含むことが可能。


### cullタグ

内包されるpassタグ内でのカリング設定。

|属性名|説明|
|:-:|:-:|
|mode|カリングモードを指定することができる文字列。指定可能なリストは以下に記す.|

*modeに指定可能な文字列*

|値|説明|
|:-:|:-:|
|none|カリングを有効にしない。両面描画される。|
|ccw|Counter clock wise.反時計回りの回転を裏面とみなしてカリングする。時計回りのポリゴンは描画される。|
|cw|Clock wise. 時計回りの回転を裏面とみなしてカリングする。反時計回りのポリゴンは描画される。|
