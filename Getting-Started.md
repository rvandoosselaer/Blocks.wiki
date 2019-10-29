Let's start with an obvious statement: a block world isn't actually made up out of 3D cubes.

A block world is made up of quads that give the impression of looking like cubes. To accomplish this task, we need to organise the block data in a structured way: chunks. 
A chunk is a manner of bundling a number of adjacent blocks together. Then, based on the blocks of a chunk, a mesh of the chunk is generated and rendered.

The Blocks framework tries to facilitate this process as much as possible.

A `Block` is the basic building element of Blocks. A block has different parameters, but the most important are `Shape` and `Type`. The Shape specifies the form or outline of the block, while the Type specifies the look and feel of the block. For example, a grass block has a cube shape and a grassy look.