A `Block` is the basic building element of Blocks. The parameters specify the shape of the block, the look and feel and even the interactions with the physics engine.

See [javadoc](https://rvandoosselaer.github.io/Blocks/javadoc/com/rvandoosselaer/blocks/Block.html)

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

```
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

```
BlockRegistry blockRegistry = BlocksConfig.getInstance().getBlockRegistry();
```

Registering and retrieving blocks from the BlockRegistry is done with the name of the block:

```
blockRegistry.register(grassBlock);
Block dirtBlock = blockRegistry.get("dirt");
```

See [javadoc](https://rvandoosselaer.github.io/Blocks/javadoc/com/rvandoosselaer/blocks/BlockRegistry.html)

## Default blocks

An overview of the available blocks:

| Shape | Name |
| --- | --- |
| cube | dirt |
| cube | grass |
| cube | oak |
| cube | sand |
| cube | stone |
| cube | stonebrick |
| cube | water |
| cube | water-still |
| double-slab | double-dirt-slab |
| double-slab | double-grass-slab |
| double-slab | double-oak-slab |
| double-slab | double-sand-slab |
| double-slab | double-stone-slab |
| double-slab | double-stonebrick-slab |
| pyramid | stonebrick-merlon |
| slab | dirt-slab |
| slab | grass-slab |
| slab | oak-slab |
| slab | sand-slab |
| slab | stone-slab |
| slab | stonebrick-slab |
| stair-back | stone-stair-back |
| stair-front | stone-stair-front |
| stair-left | stone-stair-left |
| stair-right | stone-stair-right |
| wedge-back | stonebrick-wedge-back |
| wedge-front | stonebrick-wedge-front |
| wedge-left | stonebrick-wedge-left |
| wedge-right | stonebrick-wedge-right |

## Shape

The shape of the block defines the form or outline of the block. Same as with the blocks and types, shapes should be reused.

To keep track of all the different shape instances, the `ShapeRegistry` is used. When initialising the Blocks framework the ShapeRegistry is created and filled with the default block shapes.

The ShapeRegistry can be retrieved from the `BlocksConfig` instance:

```
ShapeRegistry shapeRegistry = BlocksConfig.getInstance().getShapeRegistry();
```

Registering and retrieving shapes from the ShapeRegistry is done with the name of the shape and the associated shape implementation:

```
shapeRegistry.register("cube", new Cube());
Shape cubeShape = shapeRegistry.get("cube");
```

See [javadoc](https://rvandoosselaer.github.io/Blocks/javadoc/com/rvandoosselaer/blocks/ShapeRegistry.html)

## Default shapes
An overview of the available shapes:
| Shape |
| --- |
| cube |
| double-slab |
| pyramid |
| slab |
| stair-back |
| stair-front |
| stair-left |
| stair-right |
| wedge-back |
| wedge-front |
| wedge-left |
| wedge-right |

## Type

The type of the block defines how the block should look like. Same as with the blocks, types should be reused.

To keep track of all the different type instances, the `TypeRegistry` is used. When initialising the Blocks framework the TypeRegistry is created and filled with the default block types.

When registering a block type, the TypeRegistry will create a new material instance from the material file and load the appropriate textures in the material.

The TypeRegistry can be retrieved from the `BlocksConfig` instance:

```
TypeRegistry typeRegistry = BlocksConfig.getInstance().getTypeRegistry();
```

Registering and retrieving types from the TypeRegistry is done with the name of the type and the associated material:

```
typeRegistry.register("grass", "Blocks/Materials/default-block.j3m");
Material grassMaterial = typeRegistry.get("grass");
```

> 💡 For creating new types, or changing textures see [Theming](Theming)

See [javadoc](https://rvandoosselaer.github.io/Blocks/javadoc/com/rvandoosselaer/blocks/TypeRegistry.html)

## Default types
An overview of the available types:

| type |
| --- |
| dirt |
| grass |
| oak |
| sand |
| stone |
| stonebrick |
| water |
| water-still |