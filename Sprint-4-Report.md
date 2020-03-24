## Introduction ##
Our group, team Zombie, aimed to create a responsive first person shooter zombie game through the Unreal Engine as part of a start up for GVSU Comuter Science Capstone, CIS 467. Our project is heavily dependent on the Unreal Engine and Blueprint code connecting everything together. Thus far, we have divided our tasks as follows: Blueprint creation and implementation, AI spawn system, player character / weapon logic (Blake), and landscape design, asset importation, performance optimization (Ashley).

## Intended Progress ##
### Zombie AI ###
Coming out of sprint three, our progress for the zombie AI seemed to come to a halt. For sprint four, the zombie AI was a main point. We were to implement a simplistic zombie wave system, and implement different zombie characters with animations. 

### Landscape ###
The landscape design has been a semester-long process for the project, so a primary focus for this sprint was to ‘finish’ the landscape for the game map by filling it with trees, desbree, and more factories and houses spanning across the map. 

### Player Character ###
The player character has been in a good place to date, but could be improved on; the look and feel, itself, worked but did not look up to par with our vision. During sprint four, we intended on heavily improving the player character by allowing the user to switch to a secondary weapon, implement an ammunition system, and allow a user to pick up / drop a weapon. It was also planned to create static (though, ‘random’) locations where ammo and health spawned. 

## Progress Reflection ##
### Zombie AI ###
The zombie AI progress did not completely meet our expectation, but is well on its way. While the changes are not “shippable” for this sprint, the issues are in progress and will be further worked on in sprint five. The importation of zombie animations and characters was not as trivial as we had once thought, and was deemed lower priority than what we did achieve this sprint. 

### Landscape ###
The landscape came together extremely well this sprint. Because of previous sprints and performance issues due to landscape, we were reluctant to continue manipulation of the landscape. However, when keeping performance in mind, we were able to create an optimized landscape by taking advantage of rendering and user-illusion (rendering only part of buildings). This sprint went so well that we deemed that, unless we have excess time, the landscape for the game is complete. The landscape is now filled with trees, desbree, houses and factories. 

### Player Character ###
The player character improved immensely this sprint, as we achieved all of what we set out to. With the help of [a free assault asset package this month](https://www.unrealengine.com/marketplace/en-US/product/fps-assault-pack), we were able to achieve a much smoother, much more complex player character, as the pack came with out-of-the-box animations to sprint, melee, reload, aim down sight, shoot, crouch, and throw a grenade. With much leg work out of the way, we were able to implement complex blueprint logic to kill zombies more efficiently (i.e., we do not spawn a physical shot anymore and have cleaner mathematics), create an ammunition system and display it on the screen, switch weapons, and pick up / drop another weapon (which implies that we did create simple spawn beacons for health, ammunition). 

## Problems Encountered ##
### Zombie AI ###
The zombie AI did not experience any issues, as the majority of the work done with the AI came toward the end of the sprint on a more research basis, where simple implementations were attempted but were not deemed “shippable”. 

### Landscape ###
Because the map is not flat and contains dips, divots and hills, placing some buildings in some spots became difficult; portions would float while other portions sunk into the ground. While this was frustrating at first glance, using the Unreal sculpting tool to flatten spots before placing buildings was key in obtaining an attractive landscape. 

### Player Character ###
The player character experienced no more than bumps in the road. The implementation of the new character was simple and intuitive, and no issues worth reporting were run into. 

### Effort Evaluation ###
We are extremely pleased with the effort for this sprint. Even though we faced extreme obstacles (COVID-19, switching to online learning, etcetera), we were able to achieve a substantial amount of what we set out to achieve during this sprint. Though the zombie AI still needs improvements and implementations, the player character has been improved immensely and more complex logic has been implemented, and the landscape is “done” as of now. We are extremely proud of what we achieved during this sprint under the circumstances and obstacles faced. 

## Projected Progress ##
### Zombie AI ###
In terms of sprint five, the plan is to implement the issues moved from sprint four in a more complex manner; instead of adding a single zombie character and animation, focus will be shifted to add several different characters with a multitude of animations. 

### Player Character ###
The player character will sit on the backburner during sprint five. Unless quick changes or implementations are needed, the zombie AI and character are a higher priority. 

### Lighting / Landscape ####
Due to simplicity when developing the game, we left the game in a day-time setting. For sprint five, this will change to nighttime, giving creepier feel to the game. Another feature to be added is the appearance that the player is using a flashlight to navigate the nightly landscape, giving another creepy edge to the game. Aside from the lighting, there are a few basic landscape needs, including making the water swimmable, and continuing rendering optimization. 

## Update of Burn Down Chart ##
### Summary ###
Below is a screen capture of our burndown chart.

![](https://github.com/hendrash/zombie-survival/blob/master/sprint4_burndown.png)
_Figure 1, Sprint 4 Burndown Chart_

Sprint four produced tremendous progress. We have a base game with a complete landscape, an ammunition system, a health system, and a death / kill system. Sprint five will primarily be building upon the progress so far, with the primary focus of the zombie AI. Overall, sprint four was a success. 

## Changes to Burn Down Chart ##
Below is the documentation for the changes made to the burndown chart for Sprint 4.

### Issues Moved to Sprint 5 ###
[Zombie Waves](https://github.com/hendrash/zombie-survival/issues/8) - Implement a "wave" spawning system for zombies.

[Implement several simple, realistic looking zombie characters with imported animations](https://github.com/hendrash/zombie-survival/issues/12)

### Issues Created for Sprint 5 ###
[Transition from daytime to nighttime](https://github.com/hendrash/zombie-survival/issues/47)

[Give the appearance the player character is holding a flashlight in the night](https://github.com/hendrash/zombie-survival/issues/48) (blocked by the implementation of [Transition from daytime to nighttime](https://github.com/hendrash/zombie-survival/issues/47)

[Make the river swimmable](https://github.com/hendrash/zombie-survival/issues/49) 

## Conclusion ##
Sprint four was our best sprint to date. With the world seemingly falling apart, we were able to hit most of our projected progress and really build upon our game. Sprint five will bring to light potential issues as we continue to implement more complex features and implementations, but our goals are set and because of the way sprint five is structured, we should achieve our goals (and then some, hopefully).
