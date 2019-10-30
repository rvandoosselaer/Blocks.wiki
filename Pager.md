Using the Pager base class, Blocks has the ability to load and unload chunks around the player using a 3D grid. The size of the grid is set in the `BlocksConfig` object.

The Pager uses the BlocksManager to load, generate and request chunks.

The lifecycle of a Pager is similar to that of the BlocksManager. It is good practice to handle the lifecycle in the appropriate AppState's: ChunkPagerState, PhysicsChunkPagerState.

## ChunkPager
The ChunkPager 'pages' the chunks around a center location. Given the default grid size of (9, 5, 9), this means that from the center chunk, 4 chunks to the left, right, front and back and 2 chunks above and below are loaded.

## PhysicsChunkPager
The PhysicsChunkPager 'pages' the collision meshes around a center location. Given the default grid size of (5, 3, 5), this means that from the center, 2 chunk meshes to the left, right, front and back and 1 chunk mesh above and below are loaded.

See [javadoc](https://rvandoosselaer.github.io/Blocks/javadoc/com/rvandoosselaer/blocks/Pager.html)