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

# Potential Languages:

***

## Requirements:

- Languages need to support rendering in the future and be reasonably fast.

## C++

### Pros:

- Fast

- Runs directly on hardware

- Very large amount of available information on how to use

- Pretty interesting

- Can be compiled for any desktop platform

- Has libraries for what I'd need in future

### Cons:

- needs manual memory management


## Java

### Pros:

- I am familiar with Java

- Large support base for development

- Large amount of packages available

- Good exception handling

- Automatic memory management

- Can be compiled for any desktop platform

### Cons:

- Runs in the JVM, rather than on base hardware, slowing it down somewhat (although future patches can speed it up)

## Language Choice:

For this project, I've chosen to use C++. This is because the language is very fast and I find learning about it interesting.
I'm also going to use Microsoft's Visual Studio Code as it is a very popular IDE and I am familiar with it.



