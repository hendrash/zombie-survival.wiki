## Introduction ##
Our group, team Zombie, aimed to create a responsive first person shooter zombie game through the Unreal Engine as part of a start up for GVSU Comuter Science Capstone, CIS 467. Our project is heavily dependent on the Unreal Engine and Blueprint code connecting everything together. Thus far, we have divided our tasks as follows: Blueprint creation and implementation, AI spawn system, player character / weapon logic (Blake), and landscape design, asset importation, performance optimization (Ashley).

## Intended Progress ##
This sprint, we have moved all of our smaller issues into large epics that will last the entirety of the semester. The Epics include Zombie AI, Landscape, Player Character, and performance. These have been moved to epics for simplicity in creating issues for each sprint and following a tighter plan, rather than just stating “work on zombie AI”. We think this will help us stay on a better track. There may still be the odd-off issue (for example, implementing a start screen does not fall into any of those categories), but we plan to create issues based on these epics moving forward. 

### Zombie AI ###
The zombie AI had a good start coming out of sprint two; the AI chased the player character, could die and could kill the player character. This sprint, the zombie AI was to be smoothed out, and add more logic. We aimed to implement specific zombie characters (specific assets with custom movements, which can be imported all-in-one from [mixamo.com](https://www.mixamo.com/#/)), and spawn the zombies in waves. We also aimed to spawn health, ammo and weapons throughout the map. 

### Landscape ###
It was determined after sprint two that the lag issue (which is also part of the optimization epic) was closely tied to the landscape. The amount of objects being created and viewed during run-time is too much for our computers (and probably most computers) to handle / render. The goal this sprint was to reduce the amount of landscape rendering to make the game as smooth as possible. While the optimization took precedence, we also aimed to create more areas of the map, including a small town, a farm, and more buildings beyond the already-existing river. 

### Player Character ###
The player character was in a good place following the second sprint. The player had a new starting gun, the bullets were now small objects rather than large neon balls, and the weapons killed zombies. The goal of this sprint, in terms of the player character, was to improve weapon logic and implement weapons. Specifically, we wanted to allow the character to carry multiple weapons at a time and toggle between them, and basic weapon logic to pick up and drop weapons, display the amount of ammo, and get started on an ammunition system. 

### Optimization ### 
Toward the end of sprint two and as the project became larger, we experienced heavy lag and optimization issues, with the CPU usage being off the charts. This was a huge issue, and was the most important part of sprint three. We aimed to reduce the number of objects being rendered at run time (meaning, remove any foliage or landscape pieces that were ‘overkill’), remove unused assets from the project itself, and clean the repository as a whole. 

## Progress Reflection ##
### Zombie AI ###
The zombie AI was improved this sprint, but not in the way that we had intended. The zombie spawns were placed more relatively and the spawn radius, zombie alerts (distance to when a zombie will be alerted a player is near), and number of zombies spawned were improved. The zombie wave logic was researched and is ready to be applied, but with the format of the sprint (spring break and sickness), the explicitly defined issues were not yet addressed. 

### Landscape ###
The landscape did not progress as we predicted through sprint three. The main portion of the sprint was spent on optimizing the landscape and optimizing how the assets were used in the landscape itself. While the performance is substantially better and a lot was learned, we feel this took away from the general feel of the map. We were able to reduce the number of grass foliage from 15,000 to 433 and the flower foliage from 2,700 to 255  by changing scalability settings and density settings. The downside, however, is that it does not look as complex as we had before. The map ground is more bare than it was before, but we feel the look is still “wild” and overgrown, so this is serious progress and are pleased with how the performance has increased as a result. 

>It is also worth noting that after hours of research and tutorials, it was discovered that optimization and rendering could be customized. If we were a professional team set to deploy a game to market, there would be a seperate team in charge of rendering and optimization (i.e., how much should render based on how far away it is, movement from a distance, etcetera). However, we do not have the time or resources to write custom rendering classes, so this will continue to be an epic and be a work in progress moving forward. 

### Player Character ###
Much like the zombie AI, the player character portion of this sprint was under-performed. Optimization and storage reduction was a much higher priority, so everything else took a back seat. The player character goals for this sprint have begun to take place, but are not ready to be “shippable” as part of the sprint. The spawning of resources around the map did not get implemented, primarily because we do not have an ammo system yet. The logic is easily adaptable, as it is much like the zombie spawning. 

### Optimization ###
We are happy with the progress we made with the optimization, as the game is much smoother to play. The main solution is described via the landscape portion above. However, as discussed, we also removed large assets that were not being used in the project (for example, when we imported asset bundles, they had maps included, which were large and redundant). We also spent time cleaning the repository in general, as storage was becoming an issue. 

## Problems Encountered ##
### Zombie AI ###
While the progress made on the zombie AI this sprint was relatively simple, the main problem encountered was the “waves” implementation. The spawn system was not created to spawn in waves, but after conversations and support with the creator of the system, he has provided necessarily support, documentations, and examples to be able to use the system for wave-spawning. 

### Landscape ###
There was several hours spent researching and watching tutorials on how to optimize the landscape. We found LOD rendering, which is customized rendering for each asset. This can be done in the Unreal Mesh editor or Blender, but is much too complicated for our purpose. This forced our hand to use a more simplistic solution, which was resetting the foliage with more basic settings. The foliage was added and removed several times due to update errors, which took time. 

Aside from performance issues related to the landscape, we also ran into issues when creating borders to the map (so the player cannot fall off the map). At first, we implemented an invisible wall. However, this solution looked rough, as the player was just forced to stop. Instead, we created mountain ranges so the player physically could not navigate off the map. 

### Player Character ###
The player character logic is coming along smoothly. There has been no hindering problems to date, as there is a multitude of support for both first and third person Unreal documentation online. YouTube has been a key research tool when creating weapon logic and simple player logic. 

### Performance ###
Fixing performance issues was the highest priority for this sprint, and took much more time than we had anticipated. The issues pertaining to performance are talked about above in the landscape section. Apart from the landscape, there was no issue removing unused assets and reworking the repository, as a whole. However, with all these changes to the project, the compilation time of the project (and the opening of the project) has been impacted greatly. When updating the project, opening and compiling the project takes a substantial amount of time. 

### Effort Evaluation ###
Spring break greatly hindered our projected progress. We were able to work out some performance issues, work on the landscape, and work through some new implementations with the zombie AI and player character, but we did not come close to completing everything we set out for ourselves. We bit off more than we could chew this sprint. While this may be the case, the game is still headed in a direction that we are pleased with. We have a base game; a player can walk around the leve, kill zombies, and die, while lag is kept to a minimum. Moving forward, we are going to continue building on this progress in a more organized manner through which we define via ZenHub issues. 

## Projected Progress ##
### Zombie AI ###
The zombie AI is not where we planned it to be by the end of sprint three. The location and rate at which the zombies spawn has improved, as has their logic for detecting the player character, but the progress we intended on making did not happen for the zombie AI. Sprint four will make the zombies a priority. We will smooth out zombie animation and implement the zombie characters (skins) themself. We will also be implementing the wave-spawning system, in which zombies will respawn when there is a set number (to be determined) left. Although the plan was initially to create very basic logic for both these tasks by the end of this sprint, it is a priority to implement these two features with heavier complexity by the end of sprint four. 

### Player Character ###
While the player character (weapon logic) is not completely where it should be for the beginning of sprint four, the research and first steps are. As mentioned, the weapon logic has been started but is not currently at a “shippable” state. For sprint four, the plan is to implement weapon ammo, and the ability for a player to carry multiple weapons on their person. 

### Landscape ####
The landscape is still a steady work in progress, and likely will be the entirety of the course. For sprint four, the plan is to add more factory buildings, dead trees, and continue to build on the creepy feel of the game. While we plan on adding a substantial amount to the landscape this sprint, we also have to fight ourselves to keep performance and optimization high. 

## Update of Burn Down Chart ##
### Summary ###
Below is a screen capture of our burndown chart.

![](https://github.com/hendrash/zombie-survival/blob/master/Sprint3_burndown.png)
_Figure 1, Sprint 3 Burndown Chart_

Sprint three produced underwhelming progress due to spring break and schedules. That aside, ZenHub has been a problem to date. Because we do not necessarily know what implementing specific features entail, we have been overly broad with creating issues. We aimed to change that this sprint; we created more specific issues and assigned them to more broad Epics. With simplifying the issues to be more specific came a more narrowed scope for each issue, which is a good thing moving forward. However, our burndown chart and general progress this sprint is very underwhelming due to dealing with performance issues and spring break. To be completely honest, we defined more issues for this sprint than we should have anticipated completing. We aimed at taking on too much this sprint. 

## Changes to Burn Down Chart ##
Below is the documentation for the changes made to the burndown chart for Sprint 4.

### Issues Moved to the Icebox ###
We moved [building a small farm](https://github.com/hendrash/zombie-survival/issues/24) and [a small town](https://github.com/hendrash/zombie-survival/issues/26) to the icebox for potential future implementation. We deemed adding massive areas of buildings like this could be done later on when we have time, and we are more worried about the game aspects as of now. 

We also moved the creation of the [start screen](https://github.com/hendrash/zombie-survival/issues/15) to the icebox for future implementation. This will be a necessity before the project is finished, but is not as important as other things we need to focus on for sprint 4. 

[Adjusting lighting](https://github.com/hendrash/zombie-survival/issues/36) to make the map a darker, night-time feel has been deemed important, but not important enough to prioritize on sprint 4. 

### Issues Moved to Sprint 4 ###
[Zombie Waves](https://github.com/hendrash/zombie-survival/issues/8) - Implement a basic "wave" spawning system for zombies.

[Implement a simple, realistic looking zombie character with imported animations](https://github.com/hendrash/zombie-survival/issues/12)

[Allow User to Toggle / Use Multiple Weapons](https://github.com/hendrash/zombie-survival/issues/17) - Allow the user to carry a secondary weapon. 

[Create weapon logic to cycle through a set amount of ammo, deal different damages for different bullets](https://github.com/hendrash/zombie-survival/issues/37)

[Basic Spawn of Health & Guns](https://github.com/hendrash/zombie-survival/issues/11) - Part of the weapon logic to be done this sprint is picking up / dropping weapons, so when we are creating the logic we will create static spots on the map where specific things spawn, for a simplistic, first version (easily achievable through the spawn system). 

### Issues Created for Sprint 4 ###
[Pick-up / Drop Weapons](https://github.com/hendrash/zombie-survival/issues/44) - Split off of weapon logic (ammo) issue described above. Initially, this was going to be part of that issue, but it was decided that this could be its own separate entity. 

[Add dead trees throughout the map to add to the creepy vibe](https://github.com/hendrash/zombie-survival/issues/45)

[Add more factory buildings to fill out the map more](https://github.com/hendrash/zombie-survival/issues/46)

## Conclusion ##
Though the sprint was not our best one to date, the progress of the project is still propelling forward and we believe we are on good pace to have a responsive, in depth game come finals week. We have our work cut out for us, but we have a solid foundation and now we just have to build off it. Our ZenHub use has still be lacking, but this **will** change for sprint four. We have defined more specific issues that we can “cross off” without being too broad, we have communicated as to which aspects we will each be focusing on, and we agreed to make sprint four our best sprint yet. Overall, sprint three was not our best one, but we will really be keying in moving forward and believe that the game will be much more developed come sprint 4 presentations. 
