Team Zombie: Blake Lapum & Ashley Hendrickon

# Abstract #
The Unreal Engine is one of the most powerful and most popular gaming engines in the field today. Popular games that have been developed via Unreal Engine include Fortnite, Borderlands, Gears of War, Bioshock, and many more. With the video game market value being roughly 90 billion dollars, the gaming industry is not going anywhere, and neither is the Unreal Engine.

Team zombie created a first person shooter zombie game with the Unreal Engine. Titled “Zombie Survival”, the desktop game is a creation of the Unreal Editor using Blueprint classes to build logical, visual code to achieve the game's functionality. The assets used throughout the project were imported free of cost from various sources, including the Unreal Marketplace and [Mixamo](mixamo.com). The game takes place in a post-apocalyptic landscape covered with factory buildings, trees, and other various forms of foliage. The purpose of the Zombie Survival is to survive; roam the map to search for health and ammo and take out as many zombies as you can. 

# Introduction #
![](https://github.com/hendrash/zombie-survival/blob/master/GamePreview.png)
_Figure 1: Game preview screenshot_

_Imagine you are a worker at a remote manufacturing plant and the company you work for does testing with new chemical substances. Your company fails to properly dispose of these chemical substances and as a result they start to pollute the surrounding environment. This goes on for sometime until it starts to reach the water and before long, the water turns slightly red, life starts to die, the employees become infected with a mutated bacteria and turn into zombies. Luckily, you had an immunity to the bacteria. You wake up in an old out-building a bloody mess and the only thing laying next to you is an AK-47. With the zombies smelling your waking breath and growing a taste for your flesh, your new job is to try to kill as many as possible._

Upon opening "Zombie Survival", the user will be greeted with a main menu. On the main menu screen, the user can choose to _Enter Survival_, _About_, or _Exit_.

![](https://github.com/hendrash/zombie-survival/blob/master/MainMenu.png)
_Figure 2: Main Menu of Zombie Survival_

When the player selects _Enter Survival_, one of two instances will occur; if the user does not have any saved data, the game will start. If the user does have saved data from a previous game, another menu will appear asking if the user would like to _Resume_ or start a _New Game_. When _Resume_ is selected, the user will start the game with a previously saved set of data (kills, health, and ammunition) to start the game. If the player starts a new game, they will start with the default 100% health, no ammo, and no zombies killed.

![](https://github.com/hendrash/zombie-survival/blob/master/ResumeOrNewMenu.png)
_Figure 3: Menu that appears if a saved game is available_

If the player selects _About_, a new screen will appear with general information about the game; why it was developed, what the game is about, and how to play the game.

![](https://github.com/hendrash/zombie-survival/blob/master/AboutMenu.png)
_Figure 4: About Menu_

Upon selecting _Exit_ in the main menu, the game will close itself.

When the game is started, regardless of resumed or new, the player character will start in an out-building with the chance to grab one magazine of ammunition and one health pack containing 25% health (though, the player defaults to 100% health on a new game). From there on, the only ammunition and health available will be randomly glowing around the map before it resets and falls from the sky thirty seconds. The player must navigate the map to gather as many supplies as they can to kill as many zombies as they can. The user can pause the game at any point to save, return to the main menu, or quit out completely. When the player reaches zero health, a "game over" will be displayed with options to either _Return to Main Menu_ or _Quit_ the game completely.

![](https://github.com/hendrash/zombie-survival/blob/master/GameOver.png)
_Figure 5: Game Over Screen_

# Zombie Survival #
Those in the gaming community are always looking for a new game to invest their time in. With first person shooters (FPS) being among the most popular game types, Team Zombie sought out to create a FPS zombie survival game as a startup project using the Unreal Engine.

## Languages, Frameworks, and Libraries ##
When initially researching the Unreal Engine and how we were going to implement our game we thought we would be writing C++ code to connect to our Unreal assets. As we began project development, we found this to be quite incorrect. The majority of the examples for learning the Unreal Engine were done using Blueprint classes.

Blueprint classes are files used inside the Unreal Editor that visually represent code. Sets of nodes are strung together and essentially represent lines of code in a visual sense (see figure 6 below).

![](https://github.com/hendrash/zombie-survival/blob/master/ReloadBlueprint.png)
_Figure 6: Blueprint example of the function that is fired when collecting an ammunition asset_

Each Blueprint class is the equivalent to a class in Java or C++; programming via Blueprint classes is basically object oriented programming. For example, the Blueprint in figure 6 shows a very simple example of how a Blueprint function for the ammunition pickup asset works; On the event the asset fires an overlapping event (i.e., something is colliding with the asset), we want to get the current player character being used in the world. If getting the player character is successful (meaning it is the **player** overlapping), we check the variables for the maximum number of clips allowed and the clips remaining (both defined in the `BP_RU74_Character` Blueprint) against each other to ensure picking up another magazine is allowed to occur. If the condition is true (branch statement is an `if` statement), we increment the number of clips remaining and remove the asset from the map; `else`, do nothing.

## Landscape ##
The map is arguably the most important aspect of a video game and initially came blank and small. We aimed to create a verse landscape with hills, mountains, rivers, trees, and buildings and were able to achieve that goal. Because the Unreal Engine comes with built-in tools to add color, texture, and material design to the landscape, we were able to craft a landscaped map that encapsulated what we had set out to do.

The sculpting tool was used to smooth out river beds, rise mountains, and give general definition to the map. The landscape defined is important because it is what keeps the player, zombies, and random spawned supplies within the definition of the map.

### Asset Importation ###
Assets were imported freely from the Unreal Marketplace and were used throughout the map. The abandoned factory building, trees, grass, and other random foliage were all imported and carefully placed to create the creepy feel the game intended to capture.

### Lighting & Rain ###
The lighting was an aspect heavily wrestled with throughout the project. With different build settings and playing across multiple computers, there is a fine line to having the game dark enough to look as if it is night time but also to where the player can navigate the landscape.

The rain added aids the feel of the game while also keeping rendering to a minimum. We were able functionally render rain _only_ around the player character, saving processing power for rendering elsewhere.

### Rendering & Performance ###
In general, performance was a concern when creating the map; the struggle between having the landscape filled out enough versus lag and performance issues was a big one. Early on we were trying to render too many fine details and experienced performance drawbacks. As the project went on and settings became adjusted and the lighting changed, we found that scaling down the rendering was a necessity; the whole map does not need to be rendered when the player is only looking at a specific portion. After a semester of repositioning aspects of the landscape, using different assets, and pure trial and error, the landscape captures the vibe we aimed for from the beginning of the project while holding a mostly-steady performance.

## Player Character ##
When starting a project in the Unreal Editor, there is an option to start a First Person Shooter game out of the box. The base implementation features a basic first person character (mannequin arms) holding a weapon that shoots, what looks like, tennis balls. The base implementation allows the player to move around,jump, and fire the weapon.

Though the base implementation of the character is a good start, there was a lot of work to be done to achieve the functionality vision we had in mind. On top of the built in functionality, we envisioned the player character sprinting, aiming down it's sight, melee attacks, and reloading. The look of the character is also an important aspect of the project; we wanted the player character to have realistic arms and a modern weapon to match.

By the sheer luck of timing, we were able to achieve all the animated sequences and the look that we envisioned from the [FPS Assault Pack](https://www.unrealengine.com/marketplace/en-US/product/fps-assault-pack), a "free for the month" asset pack found on the Unreal Marketplace. With the pack came the choice from two rifles, a choice of arms, and the animations to match each. We were able to implement animations for sprinting, crouching, reloading, shooting with kickback, aiming down sight, and melee attack.

With the look and feel of the player character achieved, the next step was to create the logic for each animation to do what it should. With the sprinting, crouching, and aiming down sight logic already built into the animations themselves, we were left with creating game logic for dealing damage when firing the weapon, dealing damage via melee attack, and a reload system to go along with the reloading animations. To achieve this, we wrote on top of the existing FPS Blueprint class.

### Damage System ###
The weapon damage system was built on top of the existing weapon animation logic. Initially, the firing logic used a projectile object (an object rendered and fired) to physically collide with enemies; this implementation was removed due to performance issues with rendering quickly. Instead, on top of the built in logic for firing the weapon we used `line tracing` (a line traced from the barrel of the gun) to deal damage to zombie characters only. If the shot was traced to hit a zombie's head, the shot dealt 10 damage points, opposed to the five (5) dealt from a body shot.

The melee damage also built off existing logic that bound to the animation itself. When the melee event occurs, we execute a `sphere tracing` function that uses an imaginary sphere of _n_ radius to determine if an enemy was close enough to deal damage. On a melee collision, the zombie is dealt three (3) damage.

### Health System ###
The health system was a trivial implementation. The player has a default and maximum 100 health and each time the player is hit, five (5) damage is dealt. If the player reaches zero (0), the game is over. The health is displayed with a progress bar and text in the bottom left hand corner of the screen.

### Ammunition System ###
The ammunition system was also rather trivial to implement. The key binding that plays the reload animation came with the asset pack we used for our character and gave us a good place to build on the reloading logic.

We set the weapon to have a magazine capacity of 25 rounds and set the maximum number of magazines a player could carry to be five (not including the loaded magazine). A function was created to check that when a reload event occurs, the player has a magazine to reload with and only then is the weapon reloaded. An interesting twist added to the game (that most FPS do not implement) is when a magazine is reloaded, all bullets left in the prior magazine are lost. This enforces that the player only reloads when it is a necessity; a primary objective of the game is to search for supplies around the map.

The weapons magazine ammo count and remaining ammunition count is displayed on the bottom right corner of the screen. 

### Health & Ammo Pickup ###
A major aspect of the game is prowling the landscape in search of health and ammunition. We created a system to spawn both ammunition and health around the map in a random pattern every 30 seconds. This was achieved by creating an asset from an invisible box, getting the bounds of the box, and creating an object in a random range in said bounds. The health object is a glowing red "+" sign and the ammunition is a yellow glowing rifle magazine.

![](https://github.com/hendrash/zombie-survival/blob/master/HealthPickup.png)
_Figure 7: Health Pickup_

![](https://github.com/hendrash/zombie-survival/blob/master/AmmoPickup.png)
_Figure 8: Ammo Pickup_

When a collision event between the player and a health pack occurs, the player gains 25 health (which caps out at 100). When a collision event between the player and an ammunition object occurs, the player gains another magazine in their inventory.

### Scoring ###
For each zombie that is killed, the player's zombie kill count is incremented. 

The zombie kill count is displayed in bold red letters in the top-middle of the screen. 

### Save & Load ###
A stretch goal was to create a system to save and load the game. With the built in `Save Game` class, we were able to inherit the logic to `save to slot` specific pieces of data. When the game is saved from the pause screen, the player's health, ammunition, and zombie kill count are added to a `Save Game` structure and written to memory.

![](https://github.com/hendrash/zombie-survival/blob/master/PauseMenu.png)
_Figure 8: In-game pause menu_

If the game is saved and the player dies, the saved game is deleted from slot and the player is forced to begin the next game with default values. 
>Saved game data is only used if the player saves the game and either quits the game or returns to the main menu.

## Zombie Character & AI Spawn System ##
The zombie AI and spawning was initially thought to be the biggest challenge team zombie would encounter. Fortunately, lightning struck twice and we got lucky with another "free for the month" asset pack: [Open World AI Spawn System](https://www.unrealengine.com/marketplace/en-US/product/open-world-ai-spawn-system). The spawn system came with assets for randomly spawning players and came with built in zombie AI that could be easily built upon. With the system we were easily able to make adjustments for how many zombies should be spawned and in what radius, the amount of health each zombie has, what radius of zombies should be aware of a player, what the zombie looks like, and any animations the AI should perform at what times.

![](https://github.com/hendrash/zombie-survival/blob/master/Defult_Zombies.png)
_Figure 9: Initial FPS project template with base AI Spawn System imported_

The 3D zombie asset and animations came free from [Mixamo](mixamo.com) and were implemented with the zombie AI via the Unreal Editor. The Blender editor within the Unreal Editor was used to bind animation sequences to the zombie character and defined speeds that each animation would occur; for example, when a zombie is not moving, the zombie will be idle and scream. The Blender editor also made it easy to match up how fast the zombies legs should move for different speeds, and at what points in a sequence the zombie should perform its’ attack animation. 

### Health, Damage, and Death ###
Each zombie character has 15 points for health and deals five (5) damage points when an attack hits the player.

When a zombie reaches zero health, the death function is called. The function checks to see if the lethal shot was to the head and if so, explodes the head. Regardless, the zombie falls to the ground and is dissolved (slowly removed from the screen) in five (5) seconds and a zombie kill is added to the players count.  

![](https://github.com/hendrash/zombie-survival/blob/master/Zombie_midanim.png)

_Figure 10: Animated zombie implementation in animation editor_

## UI ##
The graphical user interfaces used for the main menu, pause menu, and game over menu were created via UI Blueprints in the Unreal Editor. Within the editor, these special Blueprint classes allow drag and dropping of predefined components (buttons, progress bars, text, photos, etcetera) to build a user interface. The buttons on each UI fire an event when pressed and execute an action.

The interfaces for the pause menu and game over menu are called to creation from the player characters Blueprint class, while the default screen when opening the game is the main menu.

>See Figures 2, 3, 4, 5, and 8 for UI screenshots.

## Areas of Technical Growth ##
**Blake**: Coming into this project, I had no experience in game design or the Unreal Engine. I had a strong understanding of the general design that needed implemented just from my years of program design (event driven, key bound; when an event is triggered, execute an action), but I did not have knowledge of how to do that with visual "code" contained in a 3D object.

Through research, trial and error, and discord support chats, I was able to build a working knowledge of both game design and building a game through the Unreal Engine. The process of importing assets, creating animation sequences, and binding everything together via a Blueprint class is a skill I am proud to have learned.

Prior to the semester, I also had never run into such complex git issues and merge conflicts. I have become more skillful using git from the command line and learned how to solve merge conflicts without seeing any code (accepting either `--theirs` or `--ours` changes). Because of the issues with git (see conclusion below), I learned that communication is absolutely **key** when in both designing and building a game.

I am mostly proud of proving to myself I can learn a completely new domain. I am proud to have gained a moderate knowledge for the Unreal Engine that I can use in the future confidently.

**Ashley**: Prior to this semester, I did not know how much planning and careful design went into game development. I have gained an appreciation and general sense of how game development is done.

I learned about optimizing performance when adding to a landscape. I also gained patience and understanding of the time and complexity involved in developing a mold, texture and material for an asset. I learned the different steps in animation creation and implementing different tasks in the Unreal Engine.

Through this project and semester I have learned an immense amount about the Unreal Engine and have become comfortable enough with the engine to use it in the future. There is still an incredible amount of learning to be done, but I have gained a general idea of the flow of game development with the Unreal Editor.

# Software Engineering Code of Ethics & Professional Practice #
_1.3 Be honest and trustworthy_

As a team, we were honest and trustworthy with each other. We had our own separate tasks and trusted each other to achieve said tasks. If we were unable to complete a task (for any reason), we were honest and up-front about it.

_1.5 Respect the work required to produce new ideas, inventions, creative works, and computing artifacts._

We, as a team, have gained a new respect for game design and creating a game with the Unreal Engine. The creativity of new ideas has been constantly thought about throughout the project.

_2.1 Strive to achieve high quality in both the processes and products of professional work._

We agreed that we wanted a responsive, high quality product and did not want to settle on a “finished product” just to suffice the basic idea of the project. We met that expectation. 

_2.2 Maintain high standards of professional competence, conduct, and ethical practice._

We held each other accountable for professional conduct. We spoke to one another respectfully and only imported assets that were free to do so. 

_2.4 Accept and provide appropriate professional review._

When reviewing progress made, we did so in a professional manner and managed to be respectful while also staying honest. Feedback given drove new issues to be created and more work to be done.

_2.8 Access computing and communication resources only when authorized or when compelled by the public good._

Resources imported were free to do so and given written consent via either [Mixamo](mixamo.com) or the Unreal Marketplace. No assets or information was stolen, ripped off, or profited on. 

_3.3 Manage personnel and resources to enhance the quality of working life._

Tasks were split up well to resource personal interests while keeping the project progressing as anticipated.

_3.5 Create opportunities for members of the organization or group to grow as professionals._

The project, in general, forced us to grow as a group and professionals. We were in this alone with no sponsor and no prior knowledge of the Unreal Engine. We took the opportunity to come together as a group and grow our professional skills.


# Team Reflection #
Because it was just the two of us working on the project, communication was extremely proficient. It was easy to get a hold of one another and we knew our responsibilities, but were not afraid to ask each other for help. It was key that we separated work as much as possible; I took on the bulk of the game logic, spawn system (both zombie & random supply spawning), Blueprint design while Ashley wrestled the creation of the landscape and feel of the game.

Each sprint had lofty goals. Because we were our own guides in a domain neither of us had experience in, we oftentimes bit off more than we could chew. What we thought would be simple tasks would often time turn into hours of work. Through these struggles, however, we learned the most; we learned that we could lean on more than just ourselves for support.

# Conclusion #
A semester later and we have developed and designed a responsive FPS zombie game built with the Unreal Engine. We are very happy with the progress we were able to make on the project considering having started with simple goals in mind and having no sponsor or experience. The skills learned from this project extended beyond that of learning a new domain, but also learning to work through a difficult problem with only a small team.

## Major Challenges Encountered ##
### Learning Curves ###
The largest obstacle for both Ashley & Blake was the learning curve of game development through the Unreal Engine. Working with the landscape and using tools to blend animations, logic, and functionality together is not a simple task. On top of the learning curve of design and implementation was game optimization. When building a desktop game, it is extremely important to optimize performance; not every person who will play is going to have a super computer. We found that we started trying to make _too_ high quality of a game, and had to scale back the graphics a bit; it was a fine line between having too much rendering and not having enough.

## Repository Organization & Management ##
Git was a continuous struggle throughout the entirety of the project. Initially, we planned on creating a public Github repository to store all the Unreal code. We quickly learned this could not and would not be the case when the basic FPS starter project took up nearly all the free storage for the repository. As a solution, we created a git server on an old laptop and hosted the repository on the server itself. While the benefit was unlimited storage, network performance and laptop maintenance caused for project downtime and lost time.

The issues with the git repository did not stop with storage. Unreal projects generate binaries behind the scene that are closely coupled to anything on the map or Blueprint. This meant that if we both tried to change the same file, there would be a conflict every time.

Using ZenHub for project management was also harder than initially thought. Because we were our own bosses, it was easy to get off track when trying to implement a new feature; this heavily impeded the moving around of issues and also impacted our burndown charts.

## Future Work ##
### Performance ###
Performance and optimization are a work in progress. We made the game look good and also able to function well across a multitude of desktop hardware. Long term, we would like to see performance improve. There are nitty-gritty solutions to rendering that could be implemented but took too much time to make worthwhile during the semester.

### Player Character ###
We ran into issues attempting to implement the player using multiple weapons; the animations did not add up, and most of the weapons we imported needed custom support in Blender. Given more time, more weapons with different uses and skill sets could be added to the game.

### Multiplayer ###
Another key feature that could viablely be added in the future is multiplayer support; the same developer who created the spawn system has also created a multiple player spawn system that detects multiple player characters. Using the spawn system (though does cost money) would streamline creating multiplayer support in “Zombie Survival”.

### Database ###
One feature that we wanted to implement but was on the backlog was a database. The database could be used to track high scores and give players motivation to beat the highest score and compete against one another.

## Keys to Success ##
Though the Grand Valley State University did not teach the domain, we feel as if the GVSU CIS department gave us the skills necessary to learn a new technology on the fly. Because we knew the general flow of how to design a system, we took this idea and were able to create a zombie game with the Unreal Engine. The ideas of using git and using agile programming methodologies were familiar from past experiences in both the work environment and the classroom environment. We were able to adapt to a difficult environment and stay motivated without a sponsor looking over our shoulder. Our biggest keys to success while working in a small team was communication; we learned that communicating every step of the way is pivotal. 
