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
Worked on creating

_____________________________________________________________________________________________________________________
_____________________________________________________________________________________________________________________

# Week 3 (2/16 - 2/22)