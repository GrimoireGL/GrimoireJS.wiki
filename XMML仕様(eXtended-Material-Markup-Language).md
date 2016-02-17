# 概要
WebGLなどOpenGL系に置いて材質を記述するための最低要件はGLSLを書くことであるが、フラグメントシェーダーと頂点シェーダが分割されていたり、マルチパスの場合さらに大量のシェーダーがファイルとして分割されやすく管理が煩雑化しやすい実情がある。

XMMLは拡張可能な、特にWebGLにおけるマテリアルをより汎用性高く効率的に管理するためのファイルフォーマットである。その目的は以下の通りである。

* 多重に同様のことを記述することを繰り返すことなく、フラグメントシェーダーと頂点シェーダを結合して記述できること。
* 基本的なレンダリングの設定も記述できること。(カリング設定、深度テスト設定、描画優先順序など)
* GLSLにおける変数とJavascriptの変数を二度手間になることなくバインドできること

# 仕様

## GLSLシェーダーのパース
XMMLはXML仕様に基づくマークアップ言語であるが、その一部に含む拡張されたGLSLコードに関して以下に記す。

XMMLにおけるGLSLシェーダーは以下のようにして結合して記述される。

```glsl
        @import jthree.builtin.vertex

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

        @vert{
        void main(void)
        {
          BasicVertexTransformOutput out =  basicVertexTransform(position,normal,uv,matMVP,matMV);
          gl_Position = vPosition = out.position;
          vNormal = out.normal;
          vUv = out.normal;
        }
      }
        @frag{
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
      }
```

以上のコードから以下のようにしてフラグメントシェーダーのコード及び頂点シェーダのコードを得る。

### 頂点シェーダ
1. `@frag`に続くブロックを削除する
2. `@import`により登録されたシェーダーを挿入する

### フラグメントシェーダー
1. `@vert`に続くブロックを削除する
2. `@import`により登録されたシェーダーを挿入する
3. attribute変数を削除する

また、各変更がされるとともに、シェーダー中に存在するattribute変数及びuniform変数の型及び変数名をリスト化する。
この際、各変数には設定用のアノテーションを以下のように付加することができる。

```glsl
@JSON形式
uniform 変数型 変数名;
```

もしくは

```glsl
@JSON形式
attribute 変数型 変数名;
```

## XMMLのパース

XMML自体はXMLフォーマットに則った仕様であり、上記のシェーダーコードをCDATAを用いて内包する。
以下はXMMLの例である。

```xml
<?xml version="1.0" encoding="UTF-8"?>
  <material name="builtin.phong" group="jthree.basic.forematerial" order="300">
    <uniform-register>
      <register name="builtin.phong"/>
    </uniform-register>
    <passes>
      <pass>
        <blend enabled="true" src="1" dest="1"/>
        <depth enabled="false"/>
        <cull mode="FRONT" enabled="true"/>
        <glsl>
          <![CDATA[
          @import builtin.vertex

          attribute vec3 position;
          attribute vec3 normal;
          attribute vec2 uv;

          varying vec3 vNormal;
          varying  vec2 vUv;
          varying vec4 vPosition;

          uniform sampler2D dlight;
          uniform sampler2D slight;
          @{test:"variable",test2:"variable2"}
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

          @vert{
            void main(void)
            {
            BasicVertexTransformOutput out =  basicVertexTransform(position,normal,uv,matMVP,matMV);
              gl_Position = vPosition = out.position;
              vNormal = out.normal;
              vUv = out.normal;
            }
          }

          @frag{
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

レンダリング時のパスを指定するタグである。glslタグを含むことが必須であり、以下のタグを内包することができる。

* cull・・・カリング設定
* blend・・・アルファブレンディング設定
* depth・・・深度テスト設定
* mask・・・マスク設定

それぞれの詳細は以下の通りである。

#### cullタグ

**属性**

|属性名|説明|
|:-:|:-:|
|mode|カリングのモードを指定する。modeに受け付けることのできる値は以下。string|

**mode属性**
mode属性には以下の値が指定できる。

* NONE ・・・ カリングしない。表裏両方が描画されない。
* FRONT ・・・表面をカリングする。つまり、裏側だけ描画される。
* BACK　・・・裏面をカリングする。つまり、表面だけ描画される。
* FRONT_AND_BACK ・・・裏表をカリングする。

デフォルト値はBACKが指定される。

#### blendタグ

**属性**

|属性名|説明|
|:-:|:-:|
|enabled|カリングのモードを指定する。boolean|
|src|source側のブレンディングについて指定する。string|
|dst|destination側のブレンディングについて指定する。string|

**src及びdstに指定可能な値**
gl.blendFuncに指定する定数名と等しい。
ただし、ZEROは0、ONEは1と表記することも可能。

#### depthタグ

**属性**

|属性名|説明|
|:-:|:-:|
|enabled|深度テストが有効かどうか指定する。boolean|
|mode|深度テストのモードを指定する。string|

**modeに指定可能な値**
gl.depthFuncに指定可能な定数名と等しい。
https://www.opengl.org/sdk/docs/man/docbook4/xhtml/glDepthFunc.xml

#### maskタグ

|属性名|説明|
|:-:|:-:|
|red|赤成分のマスクを設定する。boolean|
|green|緑成分のマスクを設定する。boolean|
|blue|青成分のマスクを設定する。boolean|
|depth|深度成分のマスクを設定する。boolean|
