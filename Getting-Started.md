A block world isn't actually made up out of 3D cubes. It's made up of quads that give the impression of looking like cubes.

To accomplish this task, we need to organise the block data in a structured way: chunks. 
A chunk is a manner of bundling a number of adjacent blocks together. Then, based on the blocks of a chunk, a mesh of the chunk is generated and rendered.

The Blocks framework tries to facilitate this process as much as possible.

## Let's draw a block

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

### 1. Initialize Blocks
Before we can use Blocks, we should initialize it first. This can be done with a single line of code:

```
BlocksConfig.initialize(assetManager);
```

### 2. Add a block
As said before, blocks are arranged in chunks. The default size of a chunk is 32x32x32 blocks. So let's create a chunk and add a block to it.

```
Chunk chunk = Chunk.createAt(new Vec3i(0, 0, 0));

BlockRegistry blockRegistry = BlocksConfig.getInstance().getBlockRegistry();
Block grass = blockRegistry.get(Block.GRASS);
chunk.addBlock(0, 0, 0, grass);
```

The above code creates an empty Chunk at the center (0, 0, 0) coordinate. The grass block is retrieved from the `BlockRegistry` and placed in the chunk at 0, 0, 0.

### 3. Generate the node of the chunk and render it
Now that we have block in the chunk, we can generate the mesh of the chunk.

```
MeshGenerationStrategy meshGenerator = BlocksConfig.getInstance().getMeshGenerationStrategy();
chunk.createNode(meshGenerator);

rootNode.attachChild(chunk.getNode());
```

The above code generates the mesh of the chunk and attaches it to the rootnode. 

> Don't forget to add a light to the scene!

**full source code:**
```
public class BlockTest extends SimpleApplication {

    public static void main(String[] args) {
        BlockTest blockTest = new BlockTest();
        blockTest.start();
    }

    @Override
    public void simpleInitApp() {
        BlocksConfig.initialize(assetManager);

        Chunk chunk = Chunk.createAt(new Vec3i(0, 0, 0));

        BlockRegistry blockRegistry = BlocksConfig.getInstance().getBlockRegistry();
        Block grass = blockRegistry.get(Block.GRASS);
        chunk.addBlock(0, 0 ,0, grass);

        MeshGenerationStrategy meshGenerator = BlocksConfig.getInstance().getMeshGenerationStrategy();
        chunk.createNode(meshGenerator);

        rootNode.attachChild(chunk.getNode());

        rootNode.addLight(new AmbientLight(new ColorRGBA(0.2f, 0.2f, 0.2f, 1f)));
        rootNode.addLight(new DirectionalLight(new Vector3f(-0.1f, -1f, -0.1f).normalizeLocal(), new ColorRGBA(2f, 2f, 2f, 1f)));
    }
    
}
```

## Let's draw a block, the better way
Ideally we don't want the hassle of managing the chunks ourselves. The `BlocksManager` can take care of this for us. When adding or removing a block, the BlocksManager will calculate the chunk where the block belongs to. Afterwards the chunk can be fetched from the BlocksManager.

```
BlocksConfig.initialize(assetManager);

blocksManager = new BlocksManager();
blocksManager.initialize();

BlockRegistry blockRegistry = BlocksConfig.getInstance().getBlockRegistry();
Block grass = blockRegistry.get(Block.GRASS);
blocksManager.addBlock(new Vec3i(0, 0, 0), grass);

blocksManager.update();

Vec3i chunkLocation = BlocksManager.getChunkLocation(new Vector3f(0, 0, 0));
Chunk chunk = blocksManager.getChunk(chunkLocation);
rootNode.attachChild(chunk.getNode());
```

The above code initializes the the Blocks framework, creates a BlocksManager and initializes it. The grass block is added at to the chunk that contains the (0, 0, 0) location.
The BlocksManager is updated to trigger the loading, generation and mesh construction process.
The chunk that contains the block is retrieved from the BlocksManager and added to the scenegraph.

**full source code:**
```
public class BlockTest extends SimpleApplication {

    private BlocksManager blocksManager;

    public static void main(String[] args) {
        BlockTest blockTest = new BlockTest();
        blockTest.start();
    }

    @Override
    public void simpleInitApp() {
        BlocksConfig.initialize(assetManager);

        blocksManager = new BlocksManager();
        blocksManager.initialize();

        BlockRegistry blockRegistry = BlocksConfig.getInstance().getBlockRegistry();
        Block grass = blockRegistry.get(Block.GRASS);
        blocksManager.addBlock(new Vec3i(0, 0, 0), grass);

        blocksManager.update();

        Vec3i chunkLocation = BlocksManager.getChunkLocation(new Vector3f(0, 0, 0));
        Chunk chunk = blocksManager.getChunk(chunkLocation);
        rootNode.attachChild(chunk.getNode());

        rootNode.addLight(new AmbientLight(new ColorRGBA(0.2f, 0.2f, 0.2f, 1f)));
        rootNode.addLight(new DirectionalLight(new Vector3f(-0.1f, -1f, -0.1f).normalizeLocal(), new ColorRGBA(2f, 2f, 2f, 1f)));
    }

    @Override
    public void destroy() {
        super.destroy();
        blocksManager.cleanup();
    }
}
```