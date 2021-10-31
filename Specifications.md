# Research:

***

## Game inspiration:

Something Counter-Strike / VALORANT like in nature, in that:

- The primary objects with physics are the player/s
- There are guns
- Characters have 3 dimensions of motion (x,y,z)
- Characters have friction and gravity with surfaces
- There is collision between physics objects


## Notes:


objects have 3 dimensional positions (x,y,z)

engine works using "ticks" (starting with 20/sec)
- acts as a "physics server", physics should be untied to framerate



vectors to represent motion 
- acceleration for these vectors in the form of:
- - vertical : gravity
- - horizontal : friction 

Using bounding boxes for collision
- separate models for rendering and collision
- disabled physics on inactive objects
- have physics-less objects

[space partitioning to speed up physics](https://en.wikipedia.org/wiki/Binary_space_partitioning)

[ray casting for bullets](https://en.wikipedia.org/wiki/Point_in_polygon#Ray_casting_algorithm)