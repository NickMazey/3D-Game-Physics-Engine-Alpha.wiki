## Components:
- [Server](#Server)
- [World](#World)
- [Entities](#Entity)
- [Projectile Launchers](#ProjectileLauncher)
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

(updated [1](#12-2-22))

### What:

An interface for representing a game world.

### How: 

The World will achieve this by storing all Entities in the game in a list in its most primitive form.

### Variables:

- Objects - Set<Entity> - A list of all objects in the game world
- Controllers - Set<Controller> - A list of controllers that the world reads from
- gravity - int - default gravity of this world


### Methods:

- processControllers() - void - reads inputs from controllers and responds accordingly

- doTick() - void - performs an engine tick on each of the objects

- validatePositions() - void - checks all of the objects in the world are in valid positions and updates them to be valid

- addObject(Entity) - void - adds an Entity to the list of Objects

- addController(Controller) - void - adds a controller to the list of controllers

- removeController(Controller) - void - removes a controller from the list of controllers
 
- removeObject(Entity) - void - removed an Entity from the list of Objects

- getObjects() - Set<Entity> - returns the list of objects in this world.




## Entity

### What:
Represents a "thing" in the game world.

### How: 

Entities have a co-ordinate position (x,y,z) and hitbox that defines their position in 3D space.


### Variables:

- x - int - x position of entity
- y - int - y position of entity
- z - int - z position of entity
- hp - int - the health points of an entity ([1](#30-11-21))

- coordVector - list - values to update the x,y, and z co-ordinates by


- physics - boolean - do physics apply to this entity

- gravity - int - gravity of this entity, requires physics
- friction - float - coefficient of friction for entities colliding with this entity, requires physics

- solid - boolean - can this object collide with other objects

- lookAngX - double - angle to rotate look direction by in the x axis (updated [1](#8-11-21),[2](#16-11-21))
- lookAngY - double - angle to rotate look direction by in the y axis (locked between -PI/2 and PI / 2 (updated [1](#8-11-21),[2](#16-11-21) [3](29-1-22))
- fov - int - the number of degrees of this entity's field of view

- lookVector - list - values to update the x and y look angles by


- width - int - width of hitbox (x)
- height - int - height of hitbox (y)
- depth - int - depth of hitbox (z)

- chlidren - map(entity, offset) - map from child entities (entities that move with the entity) to their offsets (updated [1](#16-11-21))

- ghosts - list(entity) - list of entities that this entity cannot collide with

- dependent - list(entity) - list of entities that depend on this entity. (updated [1](#16-11-21))

### Methods:

- doMove(x,y,z) - void - update the x,y, and z co-ordinates by x,y, and z

- doLook(x,y) - void - update the x and y look angles by x and y ([updated](#8-11-21))

- doTick() - void - performs doLook() and doMove() of this entity and any other behaviour that should happen in a game tick ([updated](#27-1-22))

- distToOther{X,Y,Z}(other) - int - distance between this entity and another ([updated](#15-12-21))

- setPosRelativeTo(entity, x,y,z) - sets the position of this entity relative to the position of another entity + x,y, and z respectively 

- isColliding(other) - boolean - check whether or not this entity is colliding with another entity

- wouldCollide(other,x,y,z) - boolean - check whether or not this entity would collide with another entity after x,y, and z have been applied

- passesThrough(other,x,y,z) - boolean - check whether or not this entity would pass through another entity after x,y, and z have been applied (updated [1](#29-11-21))


## ProjectileLauncher
(updated [1](#5-1-22) [2](#13-1-22) [3](#14-1-22) [4](#27-1-22) [5](29-1-22))

### What:

an extension of entity that is capable of launching projectiles

### How:

Is the child of another entity and can create an entity with a velocity or cast a ray in a direction

### Variables:

- (Inherited from Entity)
- ammo - int - The amount of ammo this launcher has (if negative number is given then set to -1, if -1 then infinite ammo)
- damage - int - the amount of damage the projectile from this launcher would do if it hit an entity (can't be negative, if less than 0 set to 0)
- magazineSize - int - The size of one magazine for this launcher (can't be negative)
- loadedAmmo - int - The amount of ammo in the magazine for this launcher (should initialise to mag size)
- isHitScan - boolean - whether this should cast a ray or create an entity
- velocity - int[3] - the speed the projectile launched by this launcher should move at (all 0 if hitscan, the x,y, and z co-ords of the projectile otherwise)
- projectile - Entity - the projectile this projectile launcher should create, empty entity if hitscan
- activeProjectile - Entity* - the projectile this projectilelauncher has fired, set to itself if it hasn't fired or if the projectile has hit something
- shootOffX/Y/Z - int - the offset from the x,y and z co-ordiantes from this launcher that it should shoot from (should initialise to 0)
- lastHit - *Entity - the entity last hit by this projectile launcher (should initialise to this)

### Methods: 
- reload - void - reloads the magazine with ammo
- Fire(list(entity)) - boolean - "fires" the projectile or casts the ray for this launcher, returns if it successfully fired
- hasHit - boolean - whether or not the launched projectile has hit anything yet
- findFirstCollision(list(entity)) - entity - lists the first entity that the ray would collide with, requires hitscan
- findCollisions(list(entity)) - list(entity) - lists the entities that the ray would pass through, requires hitscan 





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

## 16-11-21
- change lookang x and y to doubles
- added dependents list to entity
- changed children to map with offsets

## 29-11-21
- added passesThrough method to entity

## 30-11-21
- added hp variable to entity

## 15-12-21
- added distance to method to entity

## 5-1-22
- added variables and methods for projectile launcher

## 13-1-22
- changed fire and find collisions to require being passed a list of entities rather than a world
- changed fire return to whether or not it fired rather than if it hit anything

## 14-1-22
- added some defaults for projectile launcher's values

## 27-1-22
- added doTick() method to Entity
- added activeProjectile variable to projectilelauncher

## 29-1-22
- changed hasHit() to change based on if the projectilelauncher hit anything when it was fired last
- changed lookAngY to be locked between +- 90 degrees

## 12-2-22
- changed World to be an interface
- added some default methods