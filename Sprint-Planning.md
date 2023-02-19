# Step 10:

This step will be focused on developing the networking portion of the project

# Sprint 9:

In past sprints, I have forgotten about making the world interface.
This sprint will be about making the world interface in conjunction with the shooterworld class.

# Sprint 8:

Now that the map and player structs have been made, it is time to work on the Team class. 

# Sprint 7:

The controller interface is usable, my project is reasonably formatted, now it's time to work on the Player class.

# Sprint 6:

The controller is now usable, but there are some issues with my project. This sprint will be focused on fixing them.

# Sprint 5:

The map is done, time to work on the controller interface

# Sprint 4:

Before making the ShooterWorld functional, what do I need?

- The map struct
- The player class
- The team class

Ok, what do these need?

- Map :
  - Nothing
- Player:
  - Controller
- Team:
  - Player

Ok, so the things I need to start on before I make the ShooterWorld are (in order):

- Map 
- Controller
- Player
- Team

Cool, this sprint can be dedicated to making the Map then.

# Sprint 3:

What can I do with a week of on and off work?

- I can probably finish making the style of the code from sprint 2 comply with google's guide
- I can probably plan out the World class

I'll leave it there, if this isn't enough work I can just finish the sprint early

# Sprint 2:

What do I need to do to finish the entity and projectile launcher?

1. Finish the base entity class
- Write all tests for the entity class (entity_test.cc)
- Write all methods for the entity class (entity.cc)
- Ensure significant code coverage (need to add code coverage)
- Figure out where to put health

2. Write the projectile launcher class
- Figure out how it's going to work with rays and launching entities
- Write the tests for rays and launching entities (projectilelauncher_test.cc)
- Write all methods for projectile launcher (projectilelauncher.h + projectilelauncher.cc)

Ok, so let's put these in an order of importance.

1. Finish base entity class
- 1. Add code coverage to tests
- 2. Figure out how to implement health
- 3. Write all tests for the entity class in entity_test
- 4. Write all methods for the entity class in entity (cc and h)

2. Write the projectile launcher class
- 1. Get a concrete understanding on how it's going to work
- 2. Write tests for how it should work in projectilelauncher_test
- 3. Write all methods for the projectile launcher class in projectilelauncher (c and h)

# Sprint 1:

What are the minimum components for each component?

## Server: 
- [World](#world)

## Renderer:
- [World](#world)

## Controller:
- [World](#world)



## World:
- [Entity](#Entity)

## Entity:
- Maybe world? Only for testing though, could do without initially


## Development order:
- Entity
- World
- Server
- Controller
- Renderer

For sprint 1, I'm going to focus on the entity and world.
