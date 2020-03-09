## Introduction ##
Our group, team Zombie, aimed to create a responsive first person shooter zombie game through the Unreal Engine as part of a start up for GVSU Comuter Science Capstone, CIS 467. Our project is heavily dependent on the Unreal Engine, and the C++ / Blueprint code connecting everything together. Thus far, we have divided our tasks as follows: Blueprint creation and implementation, AI spawn system, player character / weapon logic (Blake), and landscape design, asset importation, performance optimization (Ashley).

## Intended Progress ##
This sprint, we have moved all of our smaller issues into large epics that will last the entirety of the semester. The Epics include Zombie AI, Landscape, Player Character, and performance. These have been moved to epics for simplicity in creating issues for each sprint and following a tighter plan, rather than just stating “work on zombie AI”. We think this will help us stay on a better track. There may still be the odd-off issue (for example, implementing a start screen does not fall into any of those categories), but we plan to create issues based on these epics moving forward. 

### Zombie AI ###
The zombie AI had a good start coming out of sprint two; the AI chased the player character, could die and could kill the player character. This sprint, the zombie AI was to be smoothed out, and add more logic. We aimed to implement specific zombie characters (specific assets with custom movements, which can be imported all-in-one from [mixamo.com](mixamo.com)), and spawn the zombies in waves. 

### Landscape ###
It was determined after sprint two that the lag issue (which is also part of the optimization epic) was closely tied to the landscape. The amount of objects being created and viewed during runtime is too much for our computers (and probably most computers) to handle / render. The goal this sprint was to reduce the amount of landscape rendering to make the game as smooth as possible. While the optimization took precedence, we also aimed to create more areas of the map, including a small town, a farm, and more buildings beyond the already-existing river. 

### Player Character ###
The player character was in a good place following the second sprint. The player had a new starting gun, the bullets were now small objects rather than large neon balls, and the weapons killed zombies. The goal of this sprint, in terms of the player character, was to improve weapon logic and implement weapons. Specifically, we wanted to allow the character to carry multiple weapons at a time and toggle between them, and basic weapon logic to pick up and drop weapons, display the amount of ammo, and get started on an ammunition system. 

### Optimization### 

Toward the end of sprint two and as the project became larger, we experienced heavy lag and optimization issues, with the CPU usage being off the charts. This was a huge issue, and was the most important part of sprint three. We aimed to reduce the number of objects being rendered at run time (meaning, remove any foliage or landscape pieces that were ‘overkill’), remove unused assets from the project itself, and clean the repository as a whole. 

## Progress Reflection ##
### Zombie AI ###
The zombie AI was improved this sprint, but not in the way that we had intended. The zombie spawns were placed more relatively and the spawn radius, zombie alerts (distance to when a zombie will be alerted a player is near), and number of zombies spawned were improved. The zombie wave logic was researched and is ready to be applied, but with the format of the sprint (spring break and sickness), the two explicitly defined issues were not yet addressed. 

### Landscape ###
The landscape did not progress as we predicted through sprint three. The main portion of the sprint was spent on optimizing the landscape and optimizing how the assets were used in the landscape itself. While the performance is substantially better and a lot was learned, we feel this took away from the general feel of the map. We were able to reduce the number of grass foliage from 15,000 to 433 and the flower foliage from 2,700 to 255  by changing scalability settings and density settings. The downside, however, is that it does not look as complex as we had before. The map ground is more bare than it was before, but we feel the look is still “wild” and overgrown, so this is serious progress and are pleased with how the performance has increased as a result. 

>It is also worth noting that after hours of research and tutorials, it was discovered that optimization and rendering could be customized. If we were a professional team set to deploy a game to market, there would be a seperate team in charge of rendering and optimization (i.e., how much should render based on how far away it is, movement from a distance, etcetera). However, we do not have the time or resources to write custom rendering classes, so this will continue to be an epic and be a work in progress moving forward. 

### Player Character ###
Much like the zombie AI, the player character portion of this sprint was under-performed. Optimization and storage reduction was a much higher priority, so everything else took a back seat. The player character goals for this sprint have begun to take place, but are not ready to be “shippable” as part of the sprint. 


## Problems Encountered ##
### Zombie AI ###
While the progress made on the zombie AI this sprint was relatively simple, the main problem encountered was the “waves” implementation. The spawn system was not created to spawn in waves, but after conversations and support with the creator of the system, he has provided necessarily support, documentations, and examples to be able to use the system for wave-spawning. 

### Landscape ###
I researched and played with different optimizations that I could use to reduce lag spending about 4 to 5 hours watching youtube videos and researching. I found a bunch of solutions you can import LOD rendering customized for your asset. You can build lod rendering for your asset however unfortunately a lot of these are extremely complicated solutions and need to be done either inside the unreal mesh editor or blender. So I was only able to implement simple solutions. I'm not sure how to update the foliage while it's on the board so I add to completely redo the foliage multiple times. I set up an invisible wall to stop the user from just walking off the side of the map but after playing with it i decided it didn't look right so I removed all the invisible walls and set up mountains and a river separating the mountains from the playable land. This was a way I could use up a lot of the land and reduce the total number of foliage I was using. Even after all of my research and attempts there still is an optimization issue but it's much better than it was. The texture streaming thread pool is over 315 MiB  

### Player Character ###
The player character logic is coming along smoothly. There has been no hindering problems to date, as there is a multitude of support for both first and third person Unreal documentation online. YouTube has been a key research tool when creating weapon logic and simple player logic. 

### Performance ###
(Ashley) All of the performance enhancing optimizations that I dealt with were in the landscape which I talked about in depth above  

### Effort Evaluation ###
Spring break greatly hindered our projected progress. We were able to work out some performance issues, work on the landscape, and work through some new implementations with the zombie AI and player character, but we did not come close to completing everything we set out for ourselves, as we bit off more than we could chew this sprint. While this may be the case, the game is still headed in a direction that we are pleased with. We have a base game; a player can walk around the leve, kill zombies, and die, while lag is kept to a minimum. Moving forward, we are going to continue building on this progress in a more organized manner through which we define via ZenHub issues. 

## Projected Progress ##
### Zombie AI ###
The zombie AI is not where we planned it to be by the end of sprint three. The location and rate at which the zombies spawn has improved, as has their logic for detecting the player character, but the progress we intended on making did not happen for the zombie AI. Sprint four will make the zombies a priority. We will smooth out zombie animation and implement the zombie characters (skins) themself. We will also be implementing the wave-spawning system, in which zombies will respawn when there is a set number (to be determined) left. Although the plan was initially to create very basic logic for both these tasks by the end of this sprint, it is a priority to implement these two features with heavier complexity by the end of sprint four. 

### Player Character ###
While the player character (weapon logic) is not completely where it should be for the beginning of sprint four, the research and first steps are. As mentioned, the weapon logic has been started but is not currently at a “shippable” state. For sprint four, the plan is to implement weapon ammo, and the ability for a player to carry multiple weapons on their person. 

### Landscape ####
The landscape is not complete for the whole map yet I think I have it to where I want it for a small portion of it. I researched to reduce the amount of threads that are being dedicated to the texture thread pool but the suggestions are so vague it's hard to pinpoint a solution. By the next sprint I hope to have the whole map complete then I can call the landscape complete and hopefully move on to some of the logic and lighting. I want to add more factory buildings and dead trees around those buildings without adding too much lag.   
 

## Update of Burn Down Chart ##
### Summary ###
Below is a screen capture of our burndown chart.

![](link to burndown chart)
_Figure 1, Sprint 3 Burndown Chart_

Details here

## Changes to Burn Down Chart ##
burndown chart

### Issues Moved to Sprint 2 ###
issues moved

### Issues Created for Spring 2 ###
issues here

## Conclusion ##
conclusion here


