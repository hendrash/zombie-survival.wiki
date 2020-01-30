## Team Zombie ##
Blake Lapum and Ashley Hendrickon

_(Link to Presentation Slides [here.](https://docs.google.com/presentation/d/1nAA5iORHvNixK6BeUdpp7A9cleNVODpvYLIwuCuGDzo/edit?usp=sharing))_

## Overview ##
Team zombie is set to create a responsive game using the Unreal Engine with Unreal C++. The game, "Zombie Survival", is set in modern day. The game map will be verse with both buildings and landscape, with lighting and assets creating a creepy feel to the game. The purpose of the game is, as the title suggests, survive as long as possible; pick up weapons and other assets along the way to help push your way through hoards of zombies. 

## Languages ##
The primary asset definition will be done via Blueprint; Unreal Engine's user interface to append traits to an object. When implementing more advanced aspects of the game where Blueprint will not serve as well, Unreal Engine has API documentation for custom implementation not offered 'out of the box'. There is documentation for both Python and C++, but because C++ is more common with Unreal projects, there is a wider array of resources available. The setup of a C++ code project is taken care of via the Engine, so we will be writing out project code in C++. 

C++ will also be used to connect to a Firebase database, in the case we are able to implement the stretch goal. 

## Frameworks, Libraries, and API's ##
The Unreal Engine and the C++ Unreal API are the two primary technologies our team will be using. The Unreal Engine has an extensive and responsive User Interface for compiling and designing your game in real-time. There is a multitude of classes that can be extended with the Unreal C++ API for custom behavior. 

As stated earlier, creating and interfacing a back-end real-time database via Firebase is a stretch goal. In the event that this is a realistic goal, the C++ Firebase API will be implemented for storing and retrieving user scores. This is a REST API sending and receiving data via HTTP request. 

## Code Repository Organization ##
The code repository has been the primary issue we have been facing thus far. Unreal projects can get very large very quickly, which is a problem for GitHub's storage. GitHub allows 1GB of storage per repository for free, and the base project we pushed (with a generated .gitignore) was upward to about 750MB. Because we could quickly see the storage becoming an issue, we decided to set up a Git server on a local machine that is constantly connected to LAN via Ethernet connection. The custom Git server will allow the repository to grow as large as needed, resolving the storage issue. The current architecture we have is as follows: custom Git server for code, asset, general project commits and pushing, and the public GitHub page for the Wiki pages, and any other documents. 

The Git server will contain the following:
- Config: any configuration files, created by Unreal
- Content: Assets, meshes, and other imported / created content
- Source: C++ header and class definitions
- 'Zombie Survival.uproject': The project build
- .gitignore: ignore files generated at run-time


## Database (Stretch Goal) ##
Team Zombie will implement the Firebase C++ API, using the Realtime Database with RESTful HTTP requests to POST and GET database objects. The database will primarily store user data (games played, time playing, kills, other game statistics), and global high scores. The schema will include two tables, one for the users, and one for high scores. If time allows, we will also implement Firebase authentication, for secure user login and data storage. The requests will look something along the lines of below:

Append Data to some JSON object:
* `CkJsonObject object;`
* `object.AppendString("username", playerName);` 
* `object.AppendInt("games-played", numGamesPlayed);` 
* `object.AppendInt("hours-played", hoursPlayed);` 
* `object.AppendInt("zombies-killed",zombiesKilled);` 
* `object.AppendInt("player-rank", playerRank);` 

POST JSON:
* `const char *jsonResponse = rest.fullRequestString("POST","/path/object.json",object.emit());` 

Append Data to some JSON Object: 
* `CkJsonObject object;`
* `object.AppendString("username", playerName);`
* `object.AppendInt("high-score", highScore);`

POST JSON:
* `const char *jsonResponse = rest.fullRequestString("POST","/path/object.json",object.emit());` 

![](https://github.com/hendrash/zombie-survival/blob/master/tables.png)
_Figure 1, Database Table Concept_

## System Organization ##
The system organization will be straight forward, as our game is all integrated through the Unreal Engine. There will be C++ classes that extend Unreal objects. Should we reach this point, the game will communicate with the Firebase API at several points during the program; when a user logs in, after a user plays a game, and when a user views high scores. 

The Firebase API requests will utilize RESTful API practices. 

![](https://github.com/hendrash/zombie-survival/blob/master/architecture.png)
_Figure 2, System Architecture_

## Development ##
The development will be completed in both the Unreal Engine Editor and Visual Studio. The Unreal Engine editor will allow for the team to visually place, set, and customize assets and attributes on the map. There are multiple editors within the main editor (mesh editor, material editor, collisions, etcetera) which will all be utilized. Because Visual Studio can be launched with specific plugins for the Unreal Engine, Visual Studio will be used to create C++ classes that aid in customization of the game itself and develop game logic. The Firebase Database will be hosted through the Firebase online console, where rules and functions can be instantiated, and data can be viewed. The game will be tested and played through the Unreal Engine IDE throughout the development of the project and the Firebase database connection will be tested via the Firebase Console. 

## Non-Trivial Requirements ##
### Git Repository ###
The largest non-trivial requirement so far is the GitHub repository. As mentioned earlier, the repository is growing very quickly as assets and other project files are added. Our solution as of now is to host our own Git server via an old laptop Ashley has that can be run 24/7 and connected to the internet via Ethernet connection. While this is sustainable for now, we are quickly realizing the slow speed of the server, and connection issues with being constantly running with several people accessing the machine remotely. 

A potential solution is to host our Git repository via Google Drive. This will require a local install on each machine of Google Drive Desktop, and some configuration, but could improve both speed and usability. 
>Note: Regardless of how the repository is hosted, a UI can be seen for log history. When in the project directory, run `gitk` to display a nice UI popup of the repository. 

### Database ###
The database could potentially be non-trivial. Because the Unreal project does not give a `Main` program driver, the placement of the database reference will have to be thought out. As of now, the plan is to instantiate the database via a class tied to a "Start" screen. The connection will be referenced through various classes and portions throughout the C++ code. For example, once instantiated, the user will be validated; when the game ends, the user / game data will be POSTed, and when a high-score page is selected, the score data will be retrieved and displayed. 

## Wireframes ##
The primary goal of the project is to develop the game itself; the following mock ups are stretch goals. 

![](https://github.com/hendrash/zombie-survival/blob/master/start.PNG)

_Figure 3, Start Screen Concept_


![](https://github.com/hendrash/zombie-survival/blob/master/highscores.PNG)

_Figure 4, High Scores Screen Concept_


![](https://github.com/hendrash/zombie-survival/blob/master/login.PNG)

_Figure 5, Log In Popup Concept_


## Division of Labor ##
Both members of the team will be responsible for game design and game logic. Player, enemy, and other asset logic will be split up throughout the project. However, roles will be _roughly_ split up according to the following:

**Blake Lapum**: Because he has been working through tutorials connecting C++ code to Unreal objects, Blake will focus on character and game logic through C++ classes for camera affect, health system, player operations. Blake also has a verse of experience with RESTful API calls, so he will also focus on the database connection and REST API requests, start screen, and high scores page, should we get that far.

**Ashley Hendrickon**: Ashley has a keen interest in game development practices and has been researching world design through tutorials, so his primary goals are to begin to work with the landscape and primary design, lighting, and background. Ashley will also focus on asset imports, controls, and enemy players. 

## Work Policies ##
As a team, it is important for us to have small commits. Because we are creating a game in an engine where a lot of files are generated, making small commits and keeping up to date with the repository is crucial. 

The git repository will be managed as followed: 
- A master branch for tested, working code and asset design
- A develop (or Test) branch for completed features currently being tested
- Individual feature / implementation branches for design and writing logic

## Test Plan ##
Functional testing will be completed throughout the development process. Unit testing is possible through Unreal Engine's Automation System Overview framework, which is built on top of unit testing. However, we view the most relevant testing to be functional. In the event of complicated logic we can implement the Unreal testing framework, but that is likely to be very minimal. 

## Deliverables and Sprint Plan ##
### Sprint 1 ###
- Improve game landscape; add trees, hills, boulders, ditches, etc. with some basic motion logic
- Apply continuous research to character development and logic
- Add most of the assets we think we will need for the project

### Sprint 2 ###
**Our team expects to compile a more extensive list of Sprint 2 components as we**
**progress through Sprint 1.**
- Implement assets; traps, ammo, guns, restrictions, resources
- Implement logic for interacting with the newly instantiated assets
- Build health and damage system for destroying enemies or getting destroyed
- Hunt for any bugs

### Sprint 3 ###
**Our team expects to compile a more extensive list of Sprint 3 components as we**
**progress through Sprints 1 and 2.**
- Improve general feel of the game
- Make adjustments as needed to the look of the game
- Implement database communication for users and / or scores