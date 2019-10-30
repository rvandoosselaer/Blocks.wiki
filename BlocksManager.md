The BlocksManager takes care of the hassle of managing the chunks. Loading of chunks, generating of chunks, mesh construction, ...

Creating the BlocksManager:

```
BlocksManager blocksManager = BlocksManager.builder()
        .cacheSize(500)
        .meshGenerationPoolSize(2)
        .chunkPersistencePoolSize(1)
        .chunkGenerationPoolSize(1)
        .chunkRepository(new FileRepository())
        .chunkGenerator(new FlatTerrainGenerator(1, 1, grassBlock)
        .storeInterval(30000)
        .build();
```

| Parameter | Description | Default value |
| --- | --- | --- |
| cacheSize | The size of the internal chunk cache. | Based on the size of the chunk grid. For the default chunk grid size of (9, 5, 9) the size of cache will be 405. |
| meshGenerationPoolSize | The size of the thread pool for mesh generation tasks. Set to 0 to disable multithreading. | 0 |
| chunkPersistencePoolSize | The size of the thread pool for chunk loading and chunk storing. Set to 0 to disable multithreading. | 0 |
| chunkGenerationPoolSize | The size of the thread pool for chunk generation. Set to 0 to disable multithreading. | 0 |
| chunkRepository | The repository implementation to use for loading and storing chunks. | |
| chunkGenerator | The implementation to use for generating the block data of chunks. | |
| storeInterval | The interval in milliseconds when updated chunks are stored using the chunkRepository. | 10000 | 

## Chunk management

A chunk can be retrieved from the cache of the BlocksManager by using the `getChunk()` method. When the chunk isn't available in the cache, it can be requested with the `requestChunk()` method. 

The BlocksManager will first try to load the requested chunk using the `ChunkRepository`. When this is not successful, or there isn't a ChunkRepository set, the BlocksManager will try to generate the chunk using the `ChunkGenerator`. When this also fails, an empty chunk will be created. The requested chunk is placed in the cache and can be retrieved using the getChunk() method.

See [javadoc](https://rvandoosselaer.github.io/Blocks/javadoc/com/rvandoosselaer/blocks/BlocksManager.html)