# Behavior feature specification

## Overview
In jthree v2, there is no such a specification to manage behavior of objects efficiently. Although jQuery's API is very easy to operate any objects or configuration in GOML , these codes can be spread and fragmentation.
Almost all of current game engines has features to manage behavior of objects efficiently,readable,debugable.
This feature is also effective to split plugins.
And this is included in GOML feature, not jThree interface feature nor jThree core feature.

In many parts of this library are affected by Unity API design. This feature will be also affected Unity API,like MonoBehaviour. This document shows what is component feature of this library.

## API design

This feature is called "Behavior". This name is same as Unity.
Unlike Unity, jThree needs to register any behavior to use it because jThree has no feature like "project" in Unity.
This registering phase will be proceed in plugin registering phase, or behavior registering phase for user.

### Behavior interface
This is design for behavior interface that describes how the behavior will perform. This interface can be implemented by writing class code or writing object simply.

```Typescript
interface GomlBehaviorDeclarationBody
{
	/**
	 * The number of order for execution.
	 * If this number is low, it will be executed faster.
	 * Default:1000
	 */
	order?:number;
	
	attributes?:GomlAttributeDeclaration;
	
	/**
	 * Is this component enabled or not.
	 * Default:True
	 */
	enabled?:boolean;	
	
	onEnabled?:Delegates.Action1<GomlTreeNodeBase>;
	
	onDisabled?:Delegates.Action1<GomlTreeNodeBase>;
	
	/**
	 * The handler to process when this component is loaded.
	 */
	awake?:Delegates.Action1<GomlTreeNodeBase>;
	
	/**
	 * This handler will be 
	 */
	start?:Delegates.Action1<GomlTreeNodeBase>;
	
	/**
	 * The handler to process when frame will be update.
	 */
	update?:Delegates.Action1<GomlTreeNodeBase>;
}
```

These interface methods or variables will perform like MonoBehavior in Unity.
(You are recommended to see this document before proceeding reading [http://docs.unity3d.com/ScriptReference/MonoBehaviour.html])

### Registering interface(j3.addBehavior method)

To register a behavior, user should use addBehavior method.(This should be only the wrapper to use GomlLoader API)
j3.addBehavior can receive object which has function or object property. And this method returns nothing.

```typescript
j3.addBehavior(behavior:Delegates.Action0|any):void;
```

When the behavior are required, if the behavior are registered as function, it will be created new instance by calling with new.
if the behavior are registered as object, it will be copied to use.

### Usage in GOML

```xml
<any-tag>
   <behaviors>
      <behavior name="BEHAVIOR NAME" prop-name-1="SOME" prop-name-2="SOME"/>
   <behaviors>
</any-tag>
```

There is several built-in attribute in behavior tag.

|Tag name|Description|
|:-:|:-:|
|name| **This attribute must be specified.** This attribute should be specified with the name matches the name used in j3.defineBehavior|
|enabled|Default value of this attribute is true. If this attribute is false, jThree will not call update method when application is running.|

### Contraction with behavior tag and behavior methods.

Each behavior methods(update,start,awake ... etc) can access to attributes specified in behavior tag.
There is 2 ways to use attribute.

#### 1. Using default attribute

You can access to attribute with just specifying your own attribute in behavior tag.
This is simple example.

```xml
<any-tag>
   <behaviors>
      <behavior name="BEHAVIOR NAME" test="This is test string"/>
   <behaviors>
</any-tag>
```

The "test" attribute can be accessed in behavior methods with "this.test".
This simple attribute accessing system is called default attribute.
Any default attribute will be passed as string type. If you want to specify rotation value to attribute, you should consider to use dynamic attribute(second way).

#### 2. Using dynamic attribute
