In Blocks it's easy to change the default textures of the block elements. You can either overwrite the material of an existing type or you can create a theme that links to a directory with textures or material files.

As an example we'll be changing the default grass texture in 3 different ways.

## Overriding the grass material

The easiest way of changing the look and feel of a block is by simply overriding the material of that type.

```java
Material myGrassMaterial = new Material(assetManager, "Common/MatDefs/Misc/Unshaded.j3md");
myGrassMaterial.setColor("Color", ColorRGBA.Green);

TypeRegistry typeRegistry = BlocksConfig.getInstance().getTypeRegistry();
typeRegistry.register(TypeIds.GRASS, myGrassMaterial);
```

result:

![](https://i.imgur.com/PpIaujy.png)

**full source code:**
```java
public class BlocksThemeTest extends SimpleApplication {

    public static void main(String[] args) {
        BlocksThemeTest blocksThemeTest = new BlocksThemeTest();
        blocksThemeTest.start();
    }

    @Override
    public void simpleInitApp() {
        BlocksConfig.initialize(assetManager);

        Material myGrassMaterial = new Material(assetManager, "Common/MatDefs/Misc/Unshaded.j3md");
        myGrassMaterial.setColor("Color", ColorRGBA.Green);

        TypeRegistry typeRegistry = BlocksConfig.getInstance().getTypeRegistry();
        typeRegistry.register(TypeIds.GRASS, myGrassMaterial);

        BlockRegistry blockRegistry = BlocksConfig.getInstance().getBlockRegistry();

        Chunk chunk = Chunk.createAt(new Vec3i());
        chunk.addBlock(0, 0, 0, blockRegistry.get(BlockIds.GRASS));

        chunk.update();
        chunk.createNode(BlocksConfig.getInstance().getChunkMeshGenerator());

        rootNode.attachChild(chunk.getNode());
    }

}
```

## Using a material in a theme

## Using textures in a theme

## Legacy 

As an example we'll be changing the default grass texture with this one:

![](https://i.imgur.com/tGinqY0.png)

> 💡 When using the `Cube` shape, you can use 3 images in the texture. The top, side and bottom images are all in the same texture file. The UV mapping is done so the top part of the texture is used for the top face of the cube, the middle part of the texture is used for the front, left, right and back faces of the cube, the bottom part of the texture is used for the bottom face of the cube.

The next step is to create a theme, and set it on the `TypeRegistry`. When creating a theme, give it a name and the folder where the textures are located.

```java
BlocksTheme myNewTheme = BlocksTheme.builder()
                .name("My awesome theme")
                .path("/my-awesome-theme/")
                .build();

TypeRegistry typeRegistry = BlocksConfig.getInstance().getTypeRegistry();
typeRegistry.setTheme(myNewTheme);
```

> ❗️ Make sure the asset manager can access the path where the textures are located!

The textures that are loaded into the material are retrieved from the name of the type used when registering the type to the TypeRegistry. In this case, we want to change the textures of the `grass` type. The TypeRegistry will try to load the following 3 textures from the given theme path:
* grass.png (diffuse image)
* grass-normal.png (optional normal map image)
* grass-parallax.png (optional displacement or parallax map image)

> 💡 When creating a new theme, it is not necessary to supply textures for all available types. When a texture for a type can not be found in your theme, the default texture will be used. This way you can easily overwrite one or more textures of a block.

The `normal` and `parallax` textures are optional.

> ❗️ Make sure that the name of the type complies with the filename of the texture. The name of all available types can be found as constants in the `TypeIds` interface. E.g. the filenames of the textures for the type `TypeIds.PALM_TREE_PLANKS` with name 'palm_tree_planks' should be: `palm_tree_planks.png`, `palm_tree_planks-normal.png` and `palm_tree_planks-parallax.png`. If the filenames don't match the TypeRegistry will not be able to load the textures.

Place the new textures of the block in the folder of the theme:

```bash
$ cd /Users/rvandoosselaer/.blocks/my-awesome-theme
$ ls -l
grass.png
```

When the chunk is rendered, the new textures will be used.

![](https://i.imgur.com/SLHv9SS.png)

> 💡 When you notice that a block still has the default texture, it will probably mean that the TypeRegistry couldn't locate the supplied texture. Check the log of the application for more clues as a warning is written to the log for all textures that couldn't be located.

---

**Full source code:**
```java
public class BlocksThemeTest extends SimpleApplication {

    public static void main(String[] args) {
        BlocksThemeTest blocksThemeTest = new BlocksThemeTest();
        blocksThemeTest.start();
    }

    @Override
    public void simpleInitApp() {
        BlocksConfig.initialize(assetManager);

        assetManager.registerLocator("/Users/rvandoosselaer/.blocks", FileLocator.class);

        BlocksTheme myNewTheme = BlocksTheme.builder()
                .name("My awesome theme")
                .path("/my-awesome-theme/")
                .build();

        TypeRegistry typeRegistry = BlocksConfig.getInstance().getTypeRegistry();
        typeRegistry.setTheme(myNewTheme);

        BlockRegistry blockRegistry = BlocksConfig.getInstance().getBlockRegistry();

        Chunk chunk = Chunk.createAt(new Vec3i());
        chunk.addBlock(0, 0, 0, blockRegistry.get("grass"));

        chunk.createNode(BlocksConfig.getInstance().getMeshGenerationStrategy());

        rootNode.attachChild(chunk.getNode());

        rootNode.addLight(new AmbientLight(new ColorRGBA(0.2f, 0.2f, 0.2f, 1.0f)));
        rootNode.addLight(new DirectionalLight(new Vector3f(-0.1f, -1f, -0.1f).normalizeLocal(), ColorRGBA.White));
    }

}
```
