In Blocks it's easy to change the default textures of the block elements, by simply creating a new theme and linking to a directory with textures.

As an example we'll be changing the default grass texture with this one:

![](https://i.imgur.com/tGinqY0.png)

> 💡 When using the `Cube` shape, you can use 3 images in the texture. The top, side and bottom images are all in the same texture file. The UV mapping is done so the top part of the texture is used for the top face of the cube, the middle part of the texture is used for the front, left, right and back faces of the cube, the bottom part of the texture is used for the bottom face of the cube.

The next step is to create a theme, and set it on the `TypeRegistry`. When creating a theme, give it a name and the folder where the textures are located.

```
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
* grass-normal.png (normal map image)
* grass-parallax.png (displacement or parallax map image)

The `normal` and `parallax` textures are optional.

Place the new textures of the block in the folder of the theme:

```
$ cd /Users/rvandoosselaer/.blocks/my-awesome-theme
$ ls -l
grass.png
```

When the chunk is rendered, the new textures will be used.

![](https://i.imgur.com/SLHv9SS.png)

---

**Full source code:**
```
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