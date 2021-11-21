# Developer Diary 1 : Entity Part 1
_22/11/21_

Hello again! It's been a couple of weeks, so that must mean it's time for another developer diary. In this diary, I'm going to discuss the entity component of the engine and the progress that has been made on it so far.

## Entities

In this game engine, entities are the baseline unit for everything the player sees and interacts with. Whether that be the player themselves, projectiles, equipment or even terrain, all of these objects will be represented by entities. These entities all have coordinates in 3D space, width, height, depth, rotation, movement and rotation vectors, entities they can't collide with (ghosts), entities that move with them (children), friction and gravity.

## Progress

At the moment, entities have most of the above functionality but are missing physics and proper collision with rotation.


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





