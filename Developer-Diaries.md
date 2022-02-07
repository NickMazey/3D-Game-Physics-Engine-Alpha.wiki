# Developer Diary 2 : Entity Part 2
_31/1/22_

Hello hello! It's been a while (still working on the project), but I am finally back with another developer diary for this engine. In this diary, I'm going to discuss entities as they are, projectilelaunchers, and testing. Considering how long it's been, this will probably wind up being a long diary.

## Entities

As was mentioned in the last diary, Entities are the base unit of the game engine and, as such, will probably end up being the most complex component. Since the last sprint/DD, I have added rotation collision and collision prediction tests, a method to check if an entity would pass through another and tests for that, entity physics (gravity, friction), entity hp and methods to check for distance between entities.

This means that Entities are now at a reasonably mature stage in their development, and now don't need many changes going forward unless I want to add features to the engine (such as more complex hitboxes).

## Projectile Launchers

As a special type of Entity, Projectile Launchers are another important tool for the development of this engine. Projectile Launchers are the weapons of this engine, with variables for their ammunition, magazine size, projectile, damage, whether or not they're hitscan, shoot offsets, projectile velocities, and everything else derived from entities. With these variables, Projectile Launchers can either fire out a line (hitscan) or fire out a projectile (non-hitscan) and figure out what entities it would hit. 

At the moment, Projectile Launchers function as I want them to, but they probably aren't as efficient as they could be and will probably require optimisation in the future.

## Testing

As this was the longest and largest sprint so far, it shouldn't be much of a surprise that a lot has changed on the testing front. At the start of the sprint, I focussed on getting code coverage to work using the g++ profiling tools combined with visualisation tool gcovr (a python version of gcov). After, quite a bit of trial and error, I managed to get these code coverage reports to automatically generate and be uploaded to the action artefacts on GitHub.

<p align="center"> <img src = "https://github.com/NickMazey/3D-Game-Physics-Engine-Alpha/blob/main/diary_images/diary_2/diary2im0.PNG" /> </p>
<p align ="center"><i>Code coverage from latest action run, pretty neat</i></p>

With the code coverage reports working, I was able to find what parts of Entity I hadn't written tests for and diagnose exactly what parts of my code were actually being used, allowing me to make more tests (and better tests at that). And make more tests I did. Since the last sprint, the number of tests has exploded from 117 to 321, with 241 for Entity alone. With this volume of tests and the amount of data I have on why each test passes / fails, I am fairly confident that entity and projectile launcher function well enough to continue with the rest of the project.

And with that, I'm ending this sprint's developer diary! This sprint took a lot longer to complete than I had hoped and in future I'm going to make sprints with much lighter workloads so that I can strike a nice balance between having enough to do for it to be engaging without having so much to do that it takes me 2 months to get everything working. Also, with the code coverage tools and better established automated testing, I should hopefully be able to develop the next components faster. Thanks for reading, and I hope I get around to making the next dev diary sooner.





# Developer Diary 1 : Entity Part 1
_22/11/21_

Hello again! It's been a couple of weeks, so that must mean it's time for another developer diary. In this diary, I'm going to discuss the entity component of the engine and the progress that has been made on it so far.

## Entities

In this game engine, entities are the baseline unit for everything the player sees and interacts with. Whether that be the player themselves, projectiles, equipment or even terrain, all of these objects will be represented by entities. These entities all have coordinates in 3D space, width, height, depth, rotation, movement and rotation vectors, entities they can't collide with (ghosts), entities that move with them (children), friction and gravity.

## Progress

<p align="center"> <img src = "https://github.com/NickMazey/3D-Game-Physics-Engine-Alpha/blob/main/diary_images/diary_1/diary1im0.png" /> </p>
<p align ="center"><i>Diagram of an entity. red = width, blue = height, yellow = depth</i></p>

At the moment, entities are implemented is with their x,y, and z co-ordinates pointing to their centre as opposed to being in a corner. This implementation has the benefits of having rotation of the entity to be done with its x,y, and z co-ordinates as fixed points, making rotating entities easier. This also makes re-sizing entities easier as moving the x,y, and z co-ordinates is done by adding or removing to each co-ordinate half of the change in size.

## Actions

As part of developing the entity, [I've made some changes to the workflow from the last diary](https://github.com/NickMazey/3D-Game-Physics-Engine-Alpha/blob/main/.github/workflows/c-cpp.yml) and [written some tests](https://github.com/NickMazey/3D-Game-Physics-Engine-Alpha/blob/main/test/entityTest/entity_test.cc). At the moment, [there are 117 tests being run with each commit](https://github.com/NickMazey/3D-Game-Physics-Engine-Alpha/runs/4280790527?check_suite_focus=true), testing (most) of the functionality of the entity component to ensure it does what it needs to. For these tests, I chose to use (googletest)[https://github.com/google/googletest] as it is a clean, straightforward and well documented testing suite similar to JUnit, which I'm familiar with.

That's all for this sprint's developer diary! It was a bit more light on content than I would've liked, but gives a decent follow up from the first diary. For the next sprint, I'll be working on finishing the entity component and improving unit testing. Thanks for reading, and I hope to see you again in the next diary!

# Developer Diary 0 : Project Setup
_5/11/21_

Hello and welcome to the first developer diary for the game engine. In this diary I'm going to discuss the process of scoping out and setting up this project.

## Scoping out the project

Earlier in the year, YouTube recommended me [this video](https://www.youtube.com/watch?v=p8u_k2LIZyo) on Quake III's fast inverse square root algorithm. After watching this video, I started thinking about how the games I play work and how I would build an engine of my own. From all of this thinking, the idea from this project was born, but I couldn't start on it due to university work. Now that university is over for the year, I finally have time to work on this project and get it started. 

To start this project, I wanted to make sure I had a reasonably good plan before getting into it, otherwise I would quickly abandon this project (like others I have attempted in the past). To do this, I started by writing up a (home page on the wiki)[https://github.com/NickMazey/3D-Game-Physics-Engine-Alpha/wiki] which gives an introduction to the project and a brief what/why. I also created a milestone for the sprint with issues I hoped to achieve in the sprint, as I plan to do going forward.

After this, (I did some brief research into tools and methods for creating a game engine)[https://github.com/NickMazey/3D-Game-Physics-Engine-Alpha/wiki/Specifications#research]. From this research, I chose to use C++ (mostly because I think it's a cool language).

With the language chosen, I then wrote up a (brief specification)[https://github.com/NickMazey/3D-Game-Physics-Engine-Alpha/wiki/Specifications#initial-system-architecture] of how the engine would work in code, so that my work was cut out for me.

## Setting it up

With the documentation out of the way, it was time for me to set up the tools I needed for the project. The first of these tools I setup was Visual Studio Code on my computer. To do this, I followed (this guide)[https://code.visualstudio.com/docs/languages/cpp] and ran the hello world program.
<p align="center"> <img src = "https://github.com/NickMazey/3D-Game-Physics-Engine-Alpha/blob/main/diary_images/diary_0/diary0im0.png" /> </p>
<p align ="center"><i>Crazy stuff, I know</i></p>

With the IDE working locally, I decided to work on experimenting with CI/CD on GitHub. As I had hoped, creating CI/CD workflows on GitHub is very similar to GitLab, which made it easy for me to set this pipeline up.

<p align="center"> <img src = "https://github.com/NickMazey/3D-Game-Physics-Engine-Alpha/blob/main/diary_images/diary_0/diary0im1.PNG" /> </p>
<p align ="center"><i>Not quite compatible with my project...</i></p>

Using the template workflow, the first time I ran the script failed. But this wasn't really because my project was wrong, more so because my project just wasn't set up to suit this template. After making some minor adjustments to the workflow, (changing the commands and the image) the workflow passed with every run.
<p align="center"> <img src = "https://github.com/NickMazey/3D-Game-Physics-Engine-Alpha/blob/main/diary_images/diary_0/diary0im2.PNG" /> </p>
<p align ="center"><i>That's more like it! Not like it does much though...</i></p>

While this workflow passes, it doesn't really do much outside of print the versions of g++ and make the image has. But this is ok as, at the moment, it's not like I have any code for the activity to actually test.

That concludes this developer diary! Sorry it wasn't the most interesting or well written dev diary, but I think it serves as a good start. Starting with the next sprint (which should hopefully be next week!) I will begin on actually coding the project, so the diaries should get more interesting from there (and have more cool pictures). Thanks for reading, and I hope to see you again in the next diary!





