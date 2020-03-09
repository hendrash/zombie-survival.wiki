## Introduction ##
Our group, team Zombie, aimed to create a responsive first person shooter zombie game through the Unreal Engine as part of a start up for GVSU Comuter Science Capstone, CIS 467. Our project is heavily dependent on the Unreal Engine, and the C++ / Blueprint code connecting everything together. Thus far, we have divided our tasks as follows: C++ project, AI spawn system, asset importation (Blake), and landscape design, asset importation (Ashley).

## Intended Progress ##
### Player Character ###
player intended

### Landscape ###
landscape intended

### Zombies ###
zombie intended

## Progress Reflection ##
### Player Character ###
The base character was created and the base functionality was extended. The player can move around, jump, and shoot his gun. The assets to be used by the player character, and the player character asset itself, have all been imported. Nothing has been applied yet, but we determined this could be pushed to sprint 2, as the look of the player does not impede any upcoming development. 

### C++ Project ###
The C++ project was created after several hours of frustratingly tedious debugging. What should have been a simple task turned into several hours of researching error logs. After hours of research with no luck, a simple solution was realized; take the space out of the project name. The solution worked, and as anticipated, the C++ project was quickly linked to the Unreal project. 

### Landscape ###
As mentioned above, the landscape will continue to develop in parallel with the rest of the game. However, thus far, the landscape development has been moving forward as expected. The island has been formed with a vast landscape of grass covered hills, a mountain range, a river flowing into the ocean, and several warehouse buildings. There are assets implemented as obstacles (pipes, trees, wooden pallets, etcetera). The landscape is quickly taking form and there have been no major issues to date.

### Zombies ###
Implementation of the zombie AI spawning system (mentioned above) has come a long way in a short period of time. The system was successfully implemented in a proof-of-concept format, where zombies were set to spawn in a specific area when the player got within a specific range. This key research and implementation will allow for seamless integration throughout the map. Research was performed to spawn zombies randomly, in a specific spot, or to roam a specific area. Though the spawn system contained some AI logic, we were required to connect our own nodes through the blueprint of the Master AI asset. By tweaking the base AI, the zombies can now follow and attack the user player (though, the user does not have a health system yet, so the player does not feel the damage). Player and zombie damage interactions have been pushed to the Sprint 2. 

### Research ###
Research has been a key factor in our game development thus far. We have spent hours watching YouTube tutorials on building the map, spawning AI, and learning the blueprint and C++ aspects of the Unreal Engine. Our research helped us gain a more realistic expectation of where the game can go. Research will continue heavily throughout the course of the project since we, as a team, are new to the Engine. 

## Problems Encountered ##
### Player Character ###
The player character did not cause any problems. As mentioned above, the base functionality was built “out of the box” on the project creation. We had to tweak some aspects of the camera, but there were no problems to date. We anticipate the player character implementation to be rather smooth, with the only foreseeable issues coming in sprint 2, where we will implement the damage interaction between the player and zombie. 

### C++ Project ###
As mentioned above, the C++ project instantiation had a painful beginning. The initial Unreal project name was “Zombie Survival.uproj” (Why the project was allowed to have a space is non-trivial to us). After hours of research with no clear answer or direction, the project was renamed (without a space) and the C++ project instantiation ran without issue. The creation and linking of this project saves headaches later down the road, as initial research on extending a class and using that class in our Unreal project has been done. 

### Landscape ###
When we first started we used a platform globe with a background. However, this ended up not meeting our expectations, so we completely restarted the map with a new implementation. As the map began to come to shape, we were applying land mesh from textures to achieve realistic texture. However, because of some unforeseen issues, we had to hardcode the textures, which is not best practice but is a work-around fix to our issue. 

### Zombies ###
Though the zombie AI spawning system has come a long way in a short period of time, the implementation process was not as trivial as we thought it would be. Research through YouTube videos showed a rather simple implementation process with a lot of functionality built in, but working through the spawning system yielded different results. Initially, the zombie characters would be created and then instantly deleted by the engine. Luckily, the developer of the package runs a rather popular discord support channel for the package. When our issues were brought to the the developers attention, he quickly linked a video on how to fix the problem and gave further insight on how to best implement the package. Through his support and video documentation, we expect minimal problems with the spawning system moving forward. 

### Git Server ###
Merge conflicts have been a small issue so far. Initially, we were going to have small feature branches that we worked off and then merge those into “test”. However, we have determined it would be best to work on the same develop branch so we can push and pull regularly, hopefully avoiding merge conflicts. 

### Effort Evaluation ###
Our team was more than satisfied with the exceptional progress made through the first sprint. Two students going from not knowing anything about the Unreal Engine to having a large map with zombies able to spawn is a tremendous initial step. Throughout this sprint we have researched how to work with the Unreal editor. Now that we are more familiar with the Unreal IDE, we are more suitably prepared to set a game plan for sprint 2, and moving forward through the course. 

## Projected Progress ##
### Player Character ###
The player character is where we expected it to be by Sprint 2. The character holds base functionality for traveling the map and shooting a base weapon, which is all the functionality we planned for the first sprint. Sprint 2 will allow the player to both receive and give damage with a more realistic weapon arsenal (i.e., out with the ball gun). 

### C++ Project ###
The C++ project (eventually) came together as we expected. Though it has not yet been utilized to extend the function of specific classes or characters, the instantiation of the project taught us a lot about using C++ with Unreal. Though the project is set up and ready to be utilized, we do not have any planned C++ classes for Sprint 2, though, this could potentially change when we begin implementing the custom AI behavior. 

### Landscape ###
The landscape saw tremendous progress through the first sprint. For sprint 2, we aim to create more out buildings. Specifically, we have been looking into creating a small town and a farm area. Another goal for the second sprint is to expand on the river water to make it swimmable. We will also need to add barriers to the edges of the map, so players (and zombies) cannot fall into the deep abyss (off the map). 

### Zombies ###
The zombies progressed as expected. We aimed to create a system where zombies spawned and attacked our character and we were successful. The zombies are basic enemy characters right now with minimal zombie-movement, but the AI’s main goal is to attack our user character, which is a huge step. Sprint 2 will further the zombie-like feel, with the implementation of the zombie animations and assets. The zombie attacks and damage dealt to the player will be tweaked as we develop the character. The main goal for the zombies during sprint 2 will be the spawn location; we expect the spawn zones to look natural (i.e., the zombies do not just appear). 

## Update of Burn Down Chart ##
### Summary ###
Below is a screen capture of our burndown chart. 

![](https://github.com/hendrash/zombie-survival/blob/master/Sprint1_burndown.png)
_Figure 1, Sprint 1 Burndown Chart_

Starting the project, we had a pretty clear set of what the first steps were; build the map, get a base character and some base enemies started. Because we had a clear direction from the get-go, unfortunately, we initially did not utilize ZenHub as we should have been throughout the first sprint. Because there are only two of us and we have been in good communication, we knew what our separate tasks were. This lead to the creation of issues at the last minute simply for the purpose of this report. This is changing moving forward; we have created a multitude of issues to be achieved throughout the remainder of the project, and have set specific issues for sprint 2. Utilizing ZenHub is a goal we plan on focusing on moving forward.

## Changes to Burn Down Chart ##
burndown chart

### Issues Moved to Sprint 2 ###
issues moved

### Issues Created for Spring 2 ###
issues here

## Conclusion ##
conclusion here
