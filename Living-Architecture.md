# Thermal Engine 
#### (name to be used once the engine is feature-complete)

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

(updated [1](#12-2-22) [2](#25-11-22))

### What:

An interface for representing a game world.

### How: 

The World will achieve this by storing all Entities in the game in a list in its most primitive form.

### Variables:

- Objects - Set<Entity> - A list of all objects in the game world
- gravity - int - default gravity of this world


### Methods:

- processControllers() - void - reads inputs from controllers and responds accordingly

- doTick() - void - performs an engine tick on each of the objects

- validatePositions() - void - checks all of the objects in the world are in valid positions and updates them to be valid

- addObject(Entity) - void - adds an Entity to the list of Objects
 
- removeObject(Entity) - void - removed an Entity from the list of Objects

- getObjects() - Set(Entity) - returns the list of objects in this world.



## ShooterWorld

(updated [1](#16-2-22) [2](#2-3-22) [3](#23-11-22) [4](#25-11-22) [5](#19-2-22))

### What:

An implementation of World to represent a shooter game.

### How: 

The ShooterWorld will work by being a World that has teams, scores, a map, rounds, and logic for how these interact.


### Variables:

- Teams - Set(Team) - A list of the teams in the world

- ScoreLimit - int - the score that needs to be reached before the game is won. If <=0 then the game goes forever.

- RoundTimeLimit - uint64 - the maximum time that a round can take (in ms) if this is <=0 then the round goes until all players on a team are dead

- RoundTime - uint64 - how long the round has been going for (in ms)

- LastTick - uint64 - the time the last tick was, used to update the in game timer (update to current time if set to 0)

- Level - Set(Entity) - The level that the players are playing in, all of these objects should have no physics

- PlayerHP - int - how much hp each player starts with

- Map - Map - the map this world uses to reset

- MoveSpeed - int - the standard move speed for entities in this shooter world

- JumpSpeed - int - the standard jump speed for entities in this shooter world

- AirFriction - int - the amount to change each entity's x and z velocities towards zero every tick

- Gravity - int - the amount to change each entity's y velocity by each tick if airborne

### Methods:

- LoadMap(Map) - void - creates the world using the map as a template. To be used when starting a game or resetting after a round.

- roundOver() - boolean - checks if the round is over. A round can be over if a team wins the round (killing the enemy team) or the timer expires.

- roundWinner() - Team - returns the team that won the round, if it has been won. Returns nullptr if the round hasn't been won by either team.

- gameOver() - boolean - whether or not the game has ended. This happens if the score limit is reached by a team.

- gameWinner() - Team - returns the team that won the game, if the game has been won. Returns nullptr otherwise.

- newRound() - void - resets the game world and timer, setting all players to the start positions and resetting their HP. Should also reset controller inputs. 

- tickPlayers() - void - updates all of the players in the world. Starts by processing all of the controllers and updating their players, then firing any projectilelaunchers to be fired (checking for collisions as it does), then validating player movements, and performing player movement.

- UpdateMovement() - void - applies friction and gravity to entities' movement along with setting their look change to 0

- EquipPlayer(Player,int) - void - Equips the given player with the projectile launcher in the corresponding slot

### Method Implementations:

- processControllers() - void - reads the controllers and updates their corresponding players

- doTick() - void - performs an engine tick on each of the players. The objects in level won't need to tick. Updates the level time by adding the difference between the last tick and the current time to roundtime. 

- validatePositions() - void - checks all of the players in the world's positions are valid. If not, updates them. Entities in level are allowed to overlap as they are terrain.

- addObject(Entity) - void - adds an Entity to the list of Objects. (Unchanged)
 
- removeObject(Entity) - void - removed an Entity from the list of Objects. (Unchanged)

- getObjects() - Set(Entity) - returns the list of objects in this world. (Unchanged)


### Auxiliary Classes:

- Player - Struct - represents a player. This struct has a corresponding controller, entity (the player's character), a projectielauncher (active weapon), and a list (inventory) of projectilelaunchers(the player's weapons).

- Team - Class/Struct - represents a team. This class has a maximum team size, set of players (the team), a score, and methods for adding players to the team. NOTE: Players in the same team should have each other as ghosts.

- Map - Class/Struct - represents a map to be loaded. Contains all of the entities to be loaded, with entities for the floors, walls etc having no physics and players having physics and projectilelaunchers as children (projectilelaunchers should probably not be solid). Needs to have a variable for the dividing line (X or Z) to determine whether teams are grouped by their X or Z values.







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

(updated [1](#22-2-22))

[Useful](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getasynckeystate)

### What:

An interface for taking user input

### How: 

This interface will provide methods to get the user's input in the form of an enumerated value.

### Auxiliary Classes:

- Action - Enum - represents all of the actions the user can take. (kWalkForward,kWalkBackwards,kWalkLeft,kWalkRight,kJump, kLookLeft,kLookRight,kLookUp,kLookDown,kShoot,kReload,kSwapWeaponUp,kSwapWeaponDown) for some of these actions, scale is irrelevant. 

- ScaledAction - Struct - a struct that has an action and its scale.

### Variables:

- actions - Set(ScaledAction) - actions performed by this controller since it was last queried.

### Methods:

- update() - void - takes input and updates the controller

- getActions() - Set(ScaledAction) - returns the actions performed by this controller and their magnitude. This set should be emptied every time this method is called. 

- performAction(Action, scale) - void - makes this controller add the passed action to its list of actions

- reset() - void - empties this controller's set of actions





## MockController


### What:

An implementation of the controller interface for testing to fake a controller

### How: 

This class works by having the user call the performAction method on the controller to make it update.

### Variables:

- *inherited from controller*

### Methods:

- update() - void - does nothing

- getActions() - Set(ScaledAction) - (unchanged)

- performAction(Action, scale) - void - (unchanged)

- reset() - void - (unchanged)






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

## 16-2-22
- created ShooterWorld class, along with auxiliary classes

## 22-2-22
- changed definition of the Controller interface
- made MockController class

## 2-3-22
- changed the tickplayers method to read controller inputs
- changed the player class into a struct. The player makes more sense as a struct because it allows for input handling to be done entirely within the world, so that players aren't as implementation-dependent.

## 23-11-22
- Changed time in shooter world to use uint64 rather than ints and time_t

## 25-11-22
- Added move speed, jump speed, and air friction to shooter world
- Removed list of controllers from world and shooterworld

# 19-2-23
- Added gravity, UpdateMovement, and EquipPlayer to shooter world