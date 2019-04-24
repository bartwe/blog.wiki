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
  - too large for cloudsaves and such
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
- database
  - tried sqlite, but too single threaded, no query pipelining
  - fighting with virusscanners, dropbox, nas and other disk weirdness
  - transactionality
  - compaction
- ui
  - moddability
  - avoid having the programmers make the ui..
  - cef/awesomium
    - didn't really allow for artists to build ui
    - extra dependencies
    - portability
    - resources
    - syncing textures
    - latency
    - async/desync 
- taking far too long
  - made the game a net loss
  - cycles of motivation
  - shifting vision
  - computers didn't get much faster, doubleedged blade
  - losing the audience
- beta builds, conventions, stepping stones
  - many intermediate versions that aren't the final vision
  - shortterm solutions with long term impact
  - iteration
  - having to break things that work 
- cutting features, keep cutting features
 - drain on vision
 - drain on motivation
 - user dissapointment
 - but hey.. you shipped something atleast.
- staxelnet
 - too much data, steam networking couldnt/wouldnt keep up
 - loads of engineering
 - risks
 - costs
 - monitoring
 - future obligations
- XNA
 - no source code (!)
 - FNA 
  - source code :)
  - goals not entirely aligned
  - black screen issues (opengl ?)
- crashes
 - bad nvidia driver
 - virusscanners
 - not following minspec requirements
- skills
 - trying to challenge myself at my expertice
 - instead of focussing on filling/compensating for gaps
 - hiring specialists did (mostly) not really work
- Why c#
 - really short buildtimes compared to c++
 - great ide
 - lots of developer ergonomics
 - great to debug

Interresting tech:

Server side lod
pathfinding hierarchy
original lighting
Staxelnet
Voxel corner combination meshes
Limiting how much geometry gets uploaded per frame
Mesh Buffer compating

Summed up:
- too many moving parts
- too incremental
- pushing too many technical fronts
- dont use cef
- dont do a staxelnet
- build on minspec
- motivation, vision, persistence, DIY attitude