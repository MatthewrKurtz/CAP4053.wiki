# Project Proposal

## What our game is:
* Top-Down Dungeon Crawler Shooter
* Procedurally generated dungeon layout
* Traverse the dungeon, find the boss room and defeat him to descend further
* When the player loses all of their hearts, they go back to the beginning of the dungeon and the dungeon is regenerated
* Each dungeon has a BIG BOI boss at the end of the dungeon
* Beat all 7 of the seven deadly sins and the devil to win

## First Playable Presentation
1. Spawn in dungeon entrance
2. Go through door to next room
3. Encounter enemy
4. Next room holds enemies and hazards
5. Enemies drop an item and currency
6. Travel through the rooms until meeting dungeon boss
7. After defeating the dungeon boss, the player will move down into the next dungeon

_____________________________________________________________________________________________________________________
_____________________________________________________________________________________________________________________

# Week 1 (2/2 - 2/8)

### Matt
Made foundation to work off of, including base character class, player movement, weapon, projectile, an enemy that can move towards you and does damage to you, which is then recorded in your health bar UI element. A scoring system based on the enemies killed, implemented player walking animations and enemy running animations.

### Jordan
Completed prototypes for three basic enemy AI. These AI include a standard charger, a stand still turret, and a patrol enemy. The charger simply follows and melee attacks the player. The turret stays in one location and fires projectiles at the player. The patrol enemy move to randomly generated points on the map and fires projectiles at the player from those locations. In progress of incorporating these elements into working game. In the near future will be animating these enemies and their actions.

### Leehe
Created basic two rooms, still figuring out a way to transition between rooms. I will be looking into a way to create an anchor in each room, and once the main character steps into the next room, the camera will switch to that anchor. I am also looking into a way to block off the rooms exit until a switch is stepped on. This will make it easier to create the condition to open the door once all enemies in the room are killed. I will continue designing basic rooms with different kinds of exits.

_____________________________________________________________________________________________________________________
_____________________________________________________________________________________________________________________

# Week 2 (2/9 - 2/15)

### Matt
Implemented Interaction System, and extended it to make the Items and Inventory systems, allowing for objects to be detected by the Hero, picked up and stored in the inventory, and switch between items (currently implemented with two different guns the player can switch between) by accessing them through the inventory.

### Jordan
Finished the functionality of the patrol enemy. This enemy picks a random point to move to and shoots in a turret-like fashion from the point. See the implementation below.

[img](https://slack-files.com/TF8F3BQDD-FG5E1NSHF-4c1497838f)

Talked with Matt about making the Enemy Blueprint and the Projectile Blueprint more generic. Also discussed different behaviors that most enemies will have implemented (movement, rotation, speed, projectiles, etc). I will focus on creating this new base blueprint with functions that all enemies should have. Then, I will extend this base blueprint into the different types of enemies. I will also focus on making types for these enemies, so that they can have elemental damage.

### Leehe
Still struggling to work with the camera, but getting a hang of getting some transition to work. Need to have an event happen upon collision with a sort of trigger, so that when the player crosses to another room, the camera moves. Also trying to get a basic default class for rooms to make room spawning easier.

_____________________________________________________________________________________________________________________
_____________________________________________________________________________________________________________________

# Week 3 (2/16 - 2/22)

### Leehe
Worked on creating the rooms and doors as a blueprint class in order to make an easier implementation of spawning them. There is now a static mesh that is set up with all the walls, excluding the doors. Working on having the doors disappear when the enemies within the room die. Currently having an issue where I need the adjacent doors to also disappear. Also thanks to some help from Matt, I finally got the camera to work so that whenever the player hits a trigger box that is native to the room, the camera would switch into that room.

### Jordan
Completed the generic enemy and expanded on the capabilities of the original enemy. All functionality of enemies will be included in the generic enemy and will be tied to boolean or switch values. When implementing a specific enemy type, a child of the generic enemy can be made and the boolean/switches can be turned on or off. Also gave additional variables and rotating ability.

### Matthew
Started work on Boss Ai, Worked on UI to display which guns you can switch to. Planned out classes and structures to be used for data driven development implementation. 

_____________________________________________________________________________________________________________________
_____________________________________________________________________________________________________________________

# Week 3 (2/23 - 3/1)

### Leehe
Got the doors to destroy their adjacent doors whenever they get destroyed. Basically had them find the closest door actor and destroy the closest one that was also within range. Messed around with the room and doors more to try and streamline how they get destroyed, so that they can intuitively destroy the doors to any adjacent rooms when all the enemies in the room are dead. I tried using a similar implementation as what I did with the doors, where the current room would find the closest room actors that are within range of being adjacent. Then depending on whether or not the rooms' x or y components were negative or positive when subtracted from the current room location, that would determine the direction of the room relative to the current room and the current room would save an array of door actors to destroy later on. I ended up running into roadblocks and couldn't get it to work properly, so streamlining got scrapped for first playable :( Hopefully it will work better in C++.

On the other hand, I had a great fun experience with testing out meshes from Mixamo in Unreal Engine!
[Help me I'm scared](https://imgur.com/8NdS7kJ)

### Jordan
Completed 5 types of enemies which include:
Charger: Chases player down and does a melee attack

Patrol: Moves to random waypoints and begins to shoot from that location

Explosive: Chases player down and explodes

Swarm: Smaller, faster, and weaker version of charger who attacks in groups

Teleport: Teleports to random waypoints and begins to shoot from that location

We have decided that instead of creating different enemy types by making children of the parent class, an easier way to move forward was to make use of enums. Enemies would be created with certain abilities based on an EnemyType Enum. This allows for us to keep all the functionality of the enemy in one blueprint instead of spreading them across many children. This is useful for debugging purposes but also useful for playtesting purposes. ("_What if the patrol enemy also had a melee attack?_")

### Matthew
Completed 5 different weapons that have their own ways of firing, those being:
Charge Shot: fires after the trigger has been pulled for x amount of seconds, firing a big, high damage projectile
Homing Missile: Shoots pellet projectiles that go towards the nearest enemycharacter (by getting all actors of class)
Assault Rifle: Classic rapid fire 
Shotgun: Fires bullets in a cone, the size of the cone and the amount of bullets can be changed, currently picks                                  random points within the cone for each projectile, need to revise so that the spread is even
Trident: Fires 3 projectiles, one directly where aimed, and another 2 at an angle plus or minus an desired cone angle

Worked on the Boss Ai, making three phases that it goes through, based on the percentage of health that it has left. 
Phase 1) Sweep: Moves arm left and right across the screen
Phase 2) PointAndShoot: Aim at the player and fire a BIG projectile every x seconds
Phase 3) Jab: Aim at the player and move arm quickly in that direction, having a longer reset time than jab time so the player can react

Created Health Potion Pickup that restores x amount of health to the player when interacted with.




_____________________________________________________________________________________________________________________
_____________________________________________________________________________________________________________________

# Week 4 (3/2 - 3/8)

### Leehe
Created a [Main Menu](https://imgur.com/0wXYhyi) and Pause Menu. Had to adjust the in game UI to appear when entering the level since it would appear on the main menu as well. Also had to work on fixing the game mode inputs whenever switching from the main menu (UI input mode) to the level1 (game input mode). Tried messing with Mixamo more but nothing fruitful was done that could be pulled into master. Finished created the basic Level 1 and got it to open the proper doors when the enemies in the room are destroyed, although it is still not fully streamlined: [Video](https://imgur.com/Zlrh6ti). Jordan found some great free assets on the Epic Games Marketplace that I plan to try using on the level map.

### Jordan
First Playable went great! Comments were made that our game looks fun and has lots of potential. This is great to hear as our game was not entirely polished. So, I am glad to see that the mechanics that we focused on have payed off.

Completed work on an additional enemy called Fast Horizontal, _at the moment...___
Fast horizontal works by swiping fast across the horizontal axis and moving slowly across the vertical axis. The idea is that the enemy would most likely not hit you, but if he does it is a large amount of damage.

Assisted with merging issues on gitHub.

### Matthew
Handled github merge conflicts, github doesn't like working with blueprints, so all casting nodes had to be manually replaced, as well as any variable defaults that are necessary. Created "Cheat Codes" to give the player health and switch to different weapons for testing and demonstration purposes.


_____________________________________________________________________________________________________________________
_____________________________________________________________________________________________________________________

# Week 5 (3/9 - 3/15)
SPRING BREAKKKK

### Leehe
Tried looking into tutorials on converting blueprints into C++, and writing C++ for the game, but didn't make progress due to lack of internet at home.

### Jordan
Looked into new methods for source control, including perforce and bitbucket.

### Matthew
Attempted to convert blueprint files into C++ equivalent. Learning C++ with the bloat of Unreal added difficulty. Also there is not a one-to-one translation between the functions used in blueprints to the functions that are available through C++. The documentation on utilizing C++ with Unreal was poor enough to where every time I tried to search for a function, I had to comb through many results of how to do it in blueprints before finding something relating to C++.

TL;DR: Attempted to convert to C++ to work, but didn't have the time or resources to make it happen.

_____________________________________________________________________________________________________________________
_____________________________________________________________________________________________________________________

# Week 6 (3/16 - 3/22)

### Leehe
Downloaded dungeons assets to use for the rooms, also looked for more assets for characters. Started messing around and trying to create the new dungeon static mesh.


### Jordan
Found new methodology for our source control that I believe will work for the rest of the class. GitHub Desktop allows for us to easily see which files we want to keep when merging, making that process much easier. Additionally, setting up Unreal's Source Control connection so that we can compare our local blueprint to the blueprint in the gitHub repository. This should help when we are not sure which blueprint is the most up to date, as we had lots of confusion with that.

### Matthew
Changed rooms from being all individual subclasses with each door combination into a single class which can change which doors open based on an enumeration. Also changed the weapon pickups, which had the same subclass implementation as rooms, into a single class whose properties change based on an enumeration of which type of weapon pickup it is (Shotgun, Assault Rifle, Charge Shot, etc.). 

_____________________________________________________________________________________________________________________
_____________________________________________________________________________________________________________________

# Week 7 (3/23 - 3/29)

### Leehe
Installed and linked Github Desktop, while also messing around more with assets.


### Jordan
Did lots of research into assets, including character models, animations, sounds, and images. Created a living document with links to assets that I thought would work well with our game. Great resources were found on [Kenney](https://www.kenney.nl/). 

Additionally learned if it is feasible to bring a mixamo character into Unreal. It is not intuitive, but after some testing and troubleshooting, I was able to find a method that would allow us to bring in any mixamo character with any amount of animations.



### Matthew

Rooms now have a "Grid" of points which are all the locations in which something can be spawned. Is currently an 11x11 grid (An odd number so we can put something exactly in the middle if desired). 
Rooms and Items are now data driven utilitizing Unreal's Data Tables. Relevant properties that can be changed for weapons are: Damage, Fire Rate, Spread, and Projectile Type. Items can be given a value, and specified which type of item they are (Either health potion or one of the various weapon pickups) can change their value (For health pickups, this changes the amount of health that is restored) and what the type of item they drop is.
_____________________________________________________________________________________________________________________
_____________________________________________________________________________________________________________________

# Week 8 (3/30 - 4/5)

### Leehe
Created a more visually pleasing static mesh for each room that also fits the whole camera sight. Used the dungeon assets pack. Also created the lose state UI and implemented it to appear when the player dies. Ran into a strange bug where when you use the pause menu, the health and score UI widget disappears.


### Jordan
Figured out how to take mixamo assets and complete an animation blueprint for each of the enemies. This means we can play animations on command (run when moving forward, fall back if dead, etc.) 

Created animation blueprints for all working characters.

Added a new enemy that is a turret, as per Matt's request. Just a simpler version of the patrol/teleport enemy.

Removed all magic numbers from enemy's behavior as much progress has been made to the rooms. Originally, I was using magic numbers because we did not have more than one room and we did not have a grid system to pull locations from the room. Need to test the enemies more with this new change to their behavior.

Testing day was awesome! Did not get to add all my changes, but was psyched to hear the feedback from everyone.

### Matthew
Implemented data driven rooms with data tables, we are now able to create an entire room through a JSON file. Created numerous room layouts for testing day in order to demonstrate the key points of the game. 
Created a grid in MS Paint to help visualize the room layout before being coded into the room layout JSON. Each room can select from a "Room Layout" Enumeration, allowing for quickly designing the level from room to room and control the pacing and difficulty of the game. Rooms can currently only spawn in the charger and turret types of enemies (Currently I made a temporary implementation of turret for testing day). Talked to Jordan about how to get information to enemies that require more information about the world (For example, the patrol enemy who navigates between a set of given points).
_____________________________________________________________________________________________________________________
_____________________________________________________________________________________________________________________

# Week 9 (4/6 - 4/12)

### Leehe
Looked into some tutorials for creating the pop-up weapon UI, and trying to figure out how to implement it for our third person perspective instead of first person. Also spending time to find assets for sound and for the visuals for our boss.

### Jordan
Merged in animation changes into the master branch. Spent lots of time on the AI presentation this week.

### Matthew
Added in obstacles and destructable obstacles that have a chance to drop health potions

_____________________________________________________________________________________________________________________
_____________________________________________________________________________________________________________________

# Week 9 (4/13 - 4/19)

### Leehe
Found super cool sword and FX assets, and ended up implementing them as the boss's visual. Updated the user interface with some general fixes (ex. making sure the pause menu doesn't remove the status HUD, and making sure the HUD isn't visible on the win or lose screen). Also added controller compatibility to the main menu and pause menu, so that now it is not accessible by only mouse. 
[New Boss Who Dis](https://imgur.com/y4YPTWh)

### Jordan
Created audio manager and loaded all sounds for various actions in the game.

### Matthew
Worked on bug fixes, started work on switching enemy ai to behavior trees.

# Week 9 (4/20 - 4/26)

### Leehe

### Jordan
Final game hot fixes. Fixed animation error, minimap addition, new room layouts, playtesting as well!

### Matthew
Added more room layouts, switched enemy ai logic to behavior trees, created a new level design that uses the new room layouts. General bug fixes, play testing and game balance.