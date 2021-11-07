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
I'm also going to use Microsoft's Visual Studio Code as it is a very popular IDE and I am familiar with it. [Install guide](https://code.visualstudio.com/docs/languages/cpp). I also plan on using [Google's C++ styling guide](https://google.github.io/styleguide/cppguide.html) as I want to have practice following a style guide.

# Initial System Architecture:

***

Initially, the system architecture will be comprised of the following components:

- [Server](#Server)
- [World](#World)
- [Entities](#Entity)
- [Projectile Lanchers](#ProjectileLauncher)
- [Controller](#Controller)
- [Renderer](#Renderer)

**Note:** I have removed the methods such as getX() as they are implicit and would clutter the list

## Server

### What:

The server will be responsible for handling the running of the game engine.

### How: 

The server will achieve this through handling the execution of each tick, updating the world as it goes. It achieves this by running the doTick method in the world, then "sleeping" until the next tick. It also is responsible for updating the renderer after each tick.

### Variables:

- TickRate - int - specifies the number of ticks (per second) the world should be running at.
- World - World - the game world that the server is responsible for managing
- renderer - Renderer - the renderer that the engine is using 


### Methods:

- main() - int - Runs the game engine




## World

### What:

The world will be responsible for managing all of the objects in the game.

### How: 

The world will achieve this by storing all of the objects in the game and applying their physics.

### Variables:

- Objects - BSPTree? - collection of all of the entities the game is working with at a given time.
- gravity - int - default gravity of this world


### Methods:

- doTick() - void - performs an engine tick on each of the objects
- validatePositions() - void - checks all of the objects in the world are in valid positions and updates them to be valid




## Entity

### What:
Represents a "thing" in the game world.

### How: 

Entities have a co-ordinate position (x,y,z) and hitbox that defines their position in 3D space.


### Variables:

- x - int - x position of entity
- y - int - y position of entity
- z - int - z position of entity

- coordVector - list - values to update the x,y, and z co-ordinates by


- physics - boolean - do physics apply to this entity

- gravity - int - gravity of this entity, requires physics
- friction - float - coefficient of friction for entities colliding with this entity, requires physics

- solid - boolean - can this object collide with other objects

- lookX - int - x co-ordinate the entity is looking at ([updated](#8-11-21))
- lookY - int - y co-ordinate the entity is looking at ([updated](#8-11-21))
- lookZ - int - z co-ordinate the entity is looking at ([updated](#8-11-21))
- fov - int - the number of degrees of this entity's field of view

- lookVector - list - values to update the x,y, and z look co-ordinates by


- width - int - width of hitbox (x)
- height - int - height of hitbox (y)
- depth - int - depth of hitbox (z)

- chlidren - list(entity) - list of all child entities (entities that move with the entity) 

- ghosts - list(entity) - list of entities that this entity cannot collide with

### Methods:

- doMove(x,y,z) - void - update the x,y, and z co-ordinates by x,y, and z

- doLook(x,y,z) - void - update the x,y, and z look co-ordinates by x,y, and z ([updated](#8-11-21))

- setPosRelativeTo(entity, x,y,z) - sets the position of this entity relative to the position of another entity + x,y, and z respectively 

- isColliding(other) - boolean - check whether or not this entity is colliding with another entity

- wouldCollide(other,x,y,z) - boolean - check whether or not this entity would collide with another entity after x,y, and z have been applied



## ProjectileLauncher

### What:

an extension of entity that is capable of launching projectiles

### How:

Is the child of another entity and can create an entity with a velocity or cast a ray in a direction

### Variables:

- <Inherited from Entity>
- isHitScan - boolean - whether this should cast a ray or create an entity
- projectile - Entity - the projectile this projectile launcher should create, null if hitscan

### Methods: 

- Fire - void - "fires" the projectile or casts the ray for this launcher
- findFirstCollision(world) - entity - lists the first entity that the ray would collide with, requires hitscan
- findCollisions(world) - list(entity) - lists the entities that the ray would pass through, requires hitscan 





## Controller

[Useful](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getasynckeystate)

### What:

An interface for creating controllers to update entities in the game world

### How: 

has an entity that it points to that it can update the vector of

### Variables:

- entity - Entity - the entity that is being controlled by this controller

### Methods:

- updateEntity(x,y,z) - void - updates the entity's movement vector

- updateEntityLook(x,y,z) - void - updates the entity's look vector




## Renderer


### What:

An interface for creating a renderer for the game world

### How: 

How it renders objects is outside of the scope at this stage and depends on the implementation.

### Variables:

- world - World - a pointer to the world to render

### Methods:

- updateWorld(world) - void - updates the stored world to the given world

# Architecture updates

## 8-11-21
- use x angle and y angle instead of look x,y,z 