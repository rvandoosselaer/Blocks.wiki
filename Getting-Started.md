Let's start with an obvious statement: a block world isn't actually made up out of 3D cubes.

A block world is made up of quads that give the impression of looking like cubes. To accomplish this task, we need to organise the block data in a structured way: chunks. 
A chunk is a manner of bundling a number of adjacent blocks together. Then, based on the blocks of a chunk, a mesh of the chunk is generated and rendered.

The Blocks framework tries to facilitate this process as much as possible.

## Let's draw a block!

### 1. Retrieve Blocks
The library is available on [jcenter](https://bintray.com/bintray/jcenter) and can be included in your build tool.

Gradle dependency snippet:
```

compile 'com.rvandoosselaer:blocks:1.0.0'
```

Maven dependency snippet:
```
<dependency>
  <groupId>com.rvandoosselaer</groupId>
  <artifactId>blocks</artifactId>
  <version>1.0.0</version>
</dependency>
```

### 2. Initialize Blocks
Before we can use Blocks, we should initialize it first. This can be done with a single line of code:

```
BlocksConfig.initialize(assetManager);
```

### 3. Add a block
As said before, blocks are arranged in chunks. The default size of a chunk is 32x32x32 blocks. So let's create a chunk and add a block to it.

```
Chunk chunk = Chunk.createAt(new Vec3i(0, 0, 0));

BlockRegistry blockRegistry = BlocksConfig.getInstance().getBlockRegistry();
Block grass = blockRegistry.get(Block.GRASS);
chunk.addBlock(0, 0, 0, grass);
```

The above code creates an empty Chunk at the center (0, 0, 0) coordinate. The grass block is retrieved from the `BlockRegistry` and placed in the chunk at 0, 0, 0.

### 4. Generate the node of the chunk and render it
Now that we have block in the chunk, we can generate the mesh of the chunk.

```
MeshGenerationStrategy meshGenerator = BlocksConfig.getInstance().getMeshGenerationStrategy();
chunk.createNode(meshGenerator);

rootNode.attachChild(chunk.getNode());
```

The above code generates the mesh of the chunk and attaches it to the rootnode. 

> Don't forget to add a light to the scene!

