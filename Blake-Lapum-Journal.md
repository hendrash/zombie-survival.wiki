### 1/9/2020 (0.5 Hours) ###
Team meeting to set up repository, wiki, general project ideas.

### 1/13/2020 (2.5 Hours) ###
Worked through tutorial, reviewed base project.

### 1/16/2020 (3.5 Hours) ###
Met with Ashley to discuss further project details, find a solution to repository storage: the repository is going to get very large very quickly, and GitHub only allows so much space to be allocated. This is still an issue. 


### 1/17/2020 (2.0 Hours) ###
Added my portions to the prospectus report (was initially a Google Doc), and edited what currently existed.


### 1/16/2019 (1.0 Hours) ###
Polished and finish the prospectus report. 


### 1/17/2020 (2.5 Hours) ###
Researched and worked through a tutorial on connecting C++ code to Unreal objects.

### 1/26/2020 (1.5 Hours) ###
Started research and documentation for feasibility report.

### 1/27/2020 (4.5 Hours) ###
Continued research for feasibility, nearly finished report, started and finished presentation.

### 1/29/2020 (1.5 Hours) ###
Made mock ups of potential pages for the feasibility report, proof read, and finished report.

### 2/3/2020 (2.0 Hours) ###
Generated and linked C++ project. What should have been very simple took hours of digging through forums for a link / compile error. It came down to being the fact that there was a space in the project name. Removing the space cleared up the issues. 

### 2/6/2020 (3.0 Hours) ###
Imported AI spawning system, weapon assets, researched free zombie assets online (mixamo.com). Tried to implement the spawning system, but ran into issues where the AI would spawn, but immediately delete itself. 

### 2/6/2020 (3.5 Hours) ###
Joined the discord AI spawning system channel and reached out for answers, and quickly received a response. I tweaked a few things and ended up getting the spawn system to work. The system spawned the characters, but they did not do anything. After more research, I got the AI to act like enemies and chase my character.

### 2/9/2020 (2.0 Hours) ###
Created issues for that were completed during the first sprint and added issues for the foreseeable future. Researched different places to get free assets, as the Unreal marketplace does not have any free zombie packages. 

### 2/10/2020 (6.0 Hours) ###
Ashley and I met up and nearly completed the first sprint report. After class, I finished up the sprint report. I proof read, generated the burndown chart, and finished up any loose ends that were contained in the sprint 1 issues. I added zombie assets and animations, along with a new character asset. 

### 2/17/2020 (2.5 Hours) ###
Spawning zombies in an area on the map, changed the default zombie to an imported asset, changed starting gun from the default gun to an AK-47. 

### 2/20/2020 (2.0 Hours) ###
Worked on logic to deal damage to zombies, death scenes, implementing my own zombie AI and animations.

### 2/24/2020 (8.5 Hours) ###
Completed health system, can now kill zombies, deal and take damage, and when the player is killed, a "game over" screen is shown, where the user can choose to play again. I also worked on the presentation, created the burndown chart, new issues for sprint 3, and spent the last few hours trying to improve my Unreal editor experience. The editor is **excruciatingly** slow and playing the game / debugging is laggy and unbearable. I believe the project is way too large, and assets that are unused should be purged. There is no reason the engine should take up >90% of my CPU, nor should the folder be north of 30GB in which our project lives. This has made the engine extremely frustrating to use and has been extremely discouraging. Because the project is going to continue to grow, we need a solution **ASAP**. 

### 3/05/2020 (2.5 Hours) ###
Removed unused assets taking up space in the repository (i.e., maps that were imported when we imported certain asset bundles). I also tried to clean my .git folder, as it was over 20GB. I ran `git gc --aggressive -prune=now`, and the folder shrunk in size. 

### 3/08/2020 (4.5 Hours) ###
Trouble shooting the Unreal Editor. It will not open the project, now. Very frustrating. 

### 3/09/2020 (4.5 hours) ###
Finally got the Unreal editor to work; turns out, I was not being "patient" enough (in this case, patient means waiting over two hours for the project to build before the editor started up). I also worked on and polished the sprint 3 report and created / moved issues around for sprint 4. 

### 3/11/2020 (3.0 Hours) ###
Worked on using different weapons with the player character. HEAVILY improved the player character by importing a new asset package that included a player character with new weapons and animations for using said weapons [(free this month on the UE4 marketplace)](https://www.unrealengine.com/marketplace/en-US/product/fps-assault-pack)

### 3/23/2020 (9.0 Hours) ###
Worked on the implementation of the new player character (shooting, reloading logic, weapon pickup / drop, etcetera) and added animations and sounds to better the game experience. Also proof read and finished the report for sprint four. 

### 4/2/2020 (2.0 Hours) ###
Research how to implement zombie waves through spawn system, ask questions to system admin.

### 4/6/2020 (8.0 Hours) ###
Implemented zombie waves, remove secondary weapon due to animation / complications, improved ammo / health pickup system, started presentation, demo. 

### 4/7/2020 (2.0 Hours) ###
Finishing commits to the sprint, finished report and demo.

### 4/14/2020 (3.0 Hours) ###
Started the poster, finished lightning slides. 

### 4/15/2020 (4.0 Hours) ###
Finished poster, video. Submitted. 

### 4/18/2020 (6.0 Hours) ###
* Pause menu (.5 Hours)
* Main menu (1 Hour)
* Save and Load game(4.5 Hours)

### 4/19/2020 (5.5 Hours) ###
* Save & load game completed (2.0 Hours)
* Improved UI look (could still be better) (1.0 Hours)
* Zombie headshot logic, explosion animation (.5 Hours)
* Found large bug in random ammo/health spawning where some objects fall through the map, trying to fix (3.0 Hours)

### 4/20/2020 (2.0 Hours) ###
* Found a workaround to the bug for spawning ammo/health 
* Finishing touches (debug modes off, etcetera)

### 4/21/2020 (7.0 Hours) ###
* Starting & finishing final report compilation
* Presentation planning, communication wish Ashley

### 4/22/2020 (4.0 Hours) ###
* Made final changes 
* Attempted to build a portable executable but ran into low-storage issues
* Created & finalized demo video

## **Total: 117.0 Hours**