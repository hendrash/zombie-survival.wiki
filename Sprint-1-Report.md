## Introduction ##
Our group, team Zombie, aimed to create a responsive first person shooter zombie game through the Unreal Engine as part of a start up for GVSU Comuter Science Capstone, CIS 467. Our project is heavily dependent on the Unreal Engine, and the C++ / Blueprint code connecting everything together. Thus far, we have divided our tasks as follows: C++ project, AI spawn system, asset importation (Blake), and landscape design, asset importation (Ashley).

Please note that because we are creating a game through the Unreal Engine, commits and pushes may have minimal changes between files, as most of the initial work we will be doing includes landscape design and initial implementations.

## Intended Progress ##
### Player Character ###
The first, and arguably most important, task was to implement the character player; a first person shooter. The Unreal Engine allows developers to select from several base-project types, and a first person shooter is an option. This will allow very basic functionality to be achieved "out of the box". Further functionality can be built as the game develops further, but our first steps are verifying basic functionality and look of the player. We aim to import assets to be used by the player character, and also import and apply the asset for the player character itself.

### C++ Project ###
One of the initial goals for Sprint 1 was to create and link a Visual Studio C++ project to the Unreal project we had previously created. Implementing the code project early on would allow for time to research Unreal C++ and streamlined progress in creating custom behavioral C++ classes down the road.

### Landscape ###
The bulk of the first sprint was spent creating the landscape of the game map. The look and feel of the map will likely change throughout the entirety of the semester as we try and develop with different tools to create the landscape. While the landscape will be ever-changing, we have a general finish line in mind; we are creating an island surrounded by water. The island contains mountainous landscape, rivers, an abandoned factory, trees, and other out-buildings. This map helps build our storyline, which is: the factory put dangerous chemicals into the river and the drinking water, killing the inhabitants of the island and turning them into zombies. The player is the single survivor, and is to fight his way through the island.

### Zombies ###
Once a basic map with a playable user-character is implemented, the next step is creating the enemy players and spawn system. [Open World AI System Spawn](https://www.unrealengine.com/marketplace/en-US/product/open-world-ai-spawn-system) is an asset pack that is free this month (would normally be $14.99 USD) and can be utilized to spawn enemy AI characters. The system is heavily supported through discord and YouTube videos, so implementing the system should be of ease. The system can be used with the base characters, or developers can apply their own character asset to the AI system. A base implementation will be priority when we reach this step. Once there is a general understanding of the system and how the AI works, we can apply the custom character assets, attacks, and AI.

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
Below is the documentation for the changes made to the burndown chart for Sprint 2.

### Issues Moved to Sprint 2 ###
[Zombie Character](https://github.com/hendrash/zombie-survival/issues/12): Right now we are fighting a default enemy. We anticipated changing the enemy to be a zombie asset, but the functionality of the AI was deemed to be more important.

[Zombie AI](https://github.com/hendrash/zombie-survival/issues/7): We got a proof-of-concept for the zombie AI where they chase our character, but it was implemented on a separate branch as a proof of concept. We pushed this issue to sprint 2 so we can implement map-wide. Zombies are already set up to follow the character and deal damage, but the player health system must be set up for this to play an effect. 

### Issues Created for Spring 2 ###
[Guns](https://github.com/hendrash/zombie-survival/issues/10): Remove the default “ball gun” and use an imported gun to start. Allow the user to pick up different weapons.

[Gun & Health Spawn](https://github.com/hendrash/zombie-survival/issues/11): Going along with the previous, spawn guns and health around the map for a player to readily pick up. 

[Health System](https://github.com/hendrash/zombie-survival/issues/16): Set the users health level and display on the screen, update for damage, health gained, etcetera. 

[Player Death](https://github.com/hendrash/zombie-survival/issues/18): Implement the scene of a player losing all their health and dying. 

[Zombie Death](https://github.com/hendrash/zombie-survival/issues/28): Apply damage to a zombie and kill it. We have imported the necessary assets for the animation when a zombie dies.

Add more landscape structures: [Farm scene](https://github.com/hendrash/zombie-survival/issues/24), [small town](https://github.com/hendrash/zombie-survival/issues/26)

## Conclusion ##
We are very pleased with our overall progress from our first sprint. The biggest issue we faced was getting started and familiarizing ourselves with the Unreal software. While we are starting to grasp the large engine and navigate with ease throughout the IDE, we are almost certain that learning the Unreal Engine will continue throughout the course of the project. 

The main objectives for the second sprint are to continue building the map and further implementing the AI. We hope that by the end of the second sprint, the player character will be killing zombies and be able to take damage and die. 
