A `Block` is the basic building element of Blocks. The parameters specify the shape of the block, the look and feel and even the interactions with the physics engine.

See [javadoc](https://rvandoosselaer.github.io/Blocks/1.0.0/javadoc/com/rvandoosselaer/blocks/Block.html)

## Paramaters

The following parameters can be set on a block:

* **Name:** the name or id of the Block. The name is used for registering and retrieving the Block from the `BlockRegistry`.
* **Shape:** the name or id of the shape of the Block. The shape specifies the form or outline. See the [Shape](#Shape) section for more information.
* **Type:** the name or id of the type of the Block. The type specifies the look and feel of the block. See the [Type](#Type) section for more information.
* **usingMultipleImages:** a flag indicating if the shape of the block should use multiple images in the texture. When enabled, the Shape should take care of proper UV mapping.
* **Transparent:** a flag indicating if the block is transparent.
* **Solid:** A flag indicating if the block should be part of the collision mesh of the chunk.

## API

Creating a block:

```java
Block grassBlock = Block.builder()
                .name("grass")
                .shape("cube")
                .type("grass")
                .usingMultipleImages(true)
                .transparent(false)
                .solid(true)
                .build();
```

## BlockRegistry

A block should be reused, and there should only be **one** instance of a block available at any time. Eg.if you want to place 2 grass blocks next to each other, the same grass block instance should be used.

To keep track of all the different block instances, the `BlockRegistry` is used. When initialising the Blocks framework (see [Getting started](Getting-Started)) the BlockRegistry is created and filled with the default blocks.

The BlockRegistry can be retrieved from the `BlocksConfig` instance:

```java
BlockRegistry blockRegistry = BlocksConfig.getInstance().getBlockRegistry();
```

Registering and retrieving blocks from the BlockRegistry is done with the name of the block:

```java
blockRegistry.register(grassBlock);
Block dirtBlock = blockRegistry.get("dirt");
```

All keys of the default available blocks are available as constants in the `BlockIds` interface. It's best practice to use these constants to retrieve the blocks from the registry instead of using the name.

```java
Block oakLog = blockRegistry.get(BlockIds.OAK_LOG);
Block grassBlock = blockRegistry.get(BlockIds.GRASS);
```

See [javadoc](https://rvandoosselaer.github.io/Blocks/1.0.0/javadoc/com/rvandoosselaer/blocks/BlockRegistry.html)

## Default blocks

An overview of the available blocks:

| Name | Shape | Type |
| --- | --- | --- |
| todo | todo | todo |

## Shape

The shape of the block defines the form or outline of the block. Same as with the blocks, shapes should be reused.

To keep track of all the different shape instances, the `ShapeRegistry` is used. When initialising the Blocks framework the ShapeRegistry is created and filled with the default block shapes.

The ShapeRegistry can be retrieved from the `BlocksConfig` instance:

```java
ShapeRegistry shapeRegistry = BlocksConfig.getInstance().getShapeRegistry();
```

Registering and retrieving shapes from the ShapeRegistry is done with the name of the shape and the associated shape implementation:

```java
shapeRegistry.register("cube", new Cube());
Shape cubeShape = shapeRegistry.get("cube");
```

All keys of the available shapes are available as constants in the `ShapeIds` interface. It's best practice to use these constants to retrieve the shapes from the registry instead of using the name.

```java
Shape cube = shapeRegistry.get(ShapeIds.CUBE);
Shape pyramid = shapeRegistry.get(ShapeIds.PYRAMID);
```

See [javadoc](https://rvandoosselaer.github.io/Blocks/1.0.0/javadoc/com/rvandoosselaer/blocks/ShapeRegistry.html)

## Default shapes

An overview of the available shapes:

| Shape |
| --- |
| todo |

## Type

The type of the block defines how the block should look like. Same as with the blocks and shapes, types should be reused.

To keep track of all the different type instances, the `TypeRegistry` is used. When initialising the Blocks framework the TypeRegistry is created and filled with the default block types.

When registering a block type, the TypeRegistry will create a new material instance from the material file and load the appropriate textures in the material.

The TypeRegistry can be retrieved from the `BlocksConfig` instance:

```java
TypeRegistry typeRegistry = BlocksConfig.getInstance().getTypeRegistry();
```

Registering and retrieving types from the TypeRegistry is done with the name of the type and the associated material:

```java
typeRegistry.register("grass", "Blocks/Materials/default-block.j3m");
Material grassMaterial = typeRegistry.get("grass");
```

All keys of the default available types are available as constants in the `TypeIds` interface. It's best practice to use these constants to retrieve the types from the registry instead of using the name.

> 💡 For creating new types, or changing textures see [Theming](Theming)

See [javadoc](https://rvandoosselaer.github.io/Blocks/1.0.0/javadoc/com/rvandoosselaer/blocks/TypeRegistry.html)

## Default types
An overview of the available types:

| type |
| --- |
| todo |