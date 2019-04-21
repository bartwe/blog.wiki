Things we did wrong

Keeping people around too long when they're conflicting with the team

Not developing on minspec hardware

- maxing out the gpu
  - very many vertices, no textures
  - very vertex shader heavy, not a common load pattern
  - 8bit packed vertex positions
- maxing out the cpu
  - two processes
  - main client thread, main server thread, chunk building, worldgen, lod, lighting, io, networking
- maxing out ram
  - voxel data is large, meshes of voxeldata are large too
- maxing out the network
  - serverside lighting and lod mens far more data per tile
- maxing out disk (size and speed)
  - chunks too small make for lots of access and reduced compression
- flaws in c#/.net
  - stelemref
  - gc
  - mono bugs

- garbage collection
  - framedrops
  - many months of coding to get most everything to use allocatots and pools
   - causes inefficient use due to no reuse due to typesafety
   - don't work with built in types
  - increased overhead due to gc
Database
-tried sqlite, but too single threaded, no query pipelining
