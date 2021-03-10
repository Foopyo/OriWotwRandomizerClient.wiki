# Seed generation

To generate a seed, you will need to download Java version 8 [here](https://www.java.com/en/download/manual.jsp). If you already have Java, make sure you have Java 8 since it won't work with another version of Java. After downloading Java, you will need to restart your computer.
When Java is fully installed, launch _SeedGen.jar_ from the randomizer installation folder.

## Main tabulation
This is where most options are. We will go through each of them.

### Logic groups
A logic group is basically the difficulty of the seed. By default, nothing will be checked which equal to moki logic. Moki logic is intended for players who finished the game at least once.
* Gorlek paths will add paths from the gorlek difficulty on top of the one from moki. Gorlek add more advanced movement option like weapon hovering and damage boosts.
* Glitched paths will add glitches to the logic. Each logic group have their own set of glitches, except for moki which doesn't have any glitches required. Please check the **logic guide** to learn more about what glitches are added to which difficulties.
* Unsafe paths added paths that have not been sorted in any difficulty group. A path can be in this group if it is using movement options that are not alowed in the currently defined logic groups. Even if it is unlikly, it is also possible that some paths can be softlockable since these paths are not verified by the paths validators.

### Goal Modes
Goal modes are restrictions which prevent you from entering the last Shriek's fight room before you completed your goal. If nothing is checked, you will be able to enter this room after destroying the corruption barrier, like in a normal playthrough.
You can press Alt+P to check your progress on goal modes.
* Force Trees adds the requirement to collect all pickups from the 14 ancestral trees. These trees are the 12 skills trees located in Marsh, Howl's Den, Kwolok Hollows, Wellspring, Waste, Pools, Baur, Depths and Weeping Ridge plus the 2 Ancestral Light trees located in Glades and above Burrows
* Force Wisps adds the requirement to collect all the wisps. These wisps are the Voice which Kwolok gives to you when you first meet him in Kwolok Hollow, the 3 wisps from Depths, Baur and Pools and the final one from Waste.
* Force Quests adds the requirement to finish every quest in the game. This include all main quests but also every side quests like hand to hand and rebuilding glades.
* World Tour adds one pickup called a relic in some areas. You need to collect the relic in every zone with one. The number of relics can vary greatly from one seed to another.

### Spawn Options
These options affects state from the game
* Spawn with Sword will gives you Spirit Edge from the start. If this option is unchecked, Sword will be in the item pools and, like every other pickups, will be placed on a random pickup lcoation.
* Rainy Marsh starts the game in the state just after the prologue. The big change of this option is that you will need to fight Howl.
* Remove KS doors starts the game with every keystone doors already opened.

### Spawn Area
Chose where you want to start your seed from. All seeds will start on a Spirit Well. Checking the Random spawn option will make you spawn at one of spirit well at random. If your starting point isn't Marsh, you will start with a couple skills.

### Miscellaneous options
These options change the item pools of the randomizer
* Launch on Seir places the skill Launch on the Seir pickup so you will need to get all wisps before getting Launch.
* Zone Hints replaces the pickup you get by buying the map from Lupo in each area by an hint which let you know how many key items are in the area. In Glades, Lupo will sell an hint for Burrow, Water Dash, Light Burst and Flap. Opher will also sell an hint for Bash, Glide, Clean Water and Bow after you finished the wellspring escape. 
* Items on Quests gives you items when progressing and completing quests. Without this option, quests won't give you anything beside quest's object like the wisps.
* Bonus Items adds rando exclusive items like an additional air dash and weapon upgrades. Weapon upgrades will be selled by Opher
* Teleporters add items in the item pool which unlock teleporters. The randomizer can ask you to activate a teleporter through one of these items and teleport to that newly unlocked teleporter to continue the seed.
* Race Mode generates a spoiler-free version of the seed.
* Enable Netcode activates the communication with the randomizer server, which is required for bingo autotracking and coop games.

## Headers tabulation
Headers are modification which can do a lot of things. By default, you will have these ones:
* 3-line bingo prints updates when you completed a line in bingo and set the game as completed when you 3 lines. Enable Netcode if you want to use this header
* Better random spawn opens some doors by default, making spawning from other teleporters than Marsh works better
* Launch from Bingo gives you the Launch skill when completing 2 bingo lines. Enable Netcode if you want this header to work.
* Quest heper adds a textbox which shows you which quests you are missing for the Force Quests goal mode when pressing Ctrl+Alt+1
* Skippable cutscenes skips several cutscenes which aren't skiped normally by the randomizer

You can also create a folder call _headers_ in your randomizer instalation folder. If you place randomizer header file (.wotwrh) in this folder, the seed generator will load them and you will be able to enable them from the header tabulation.

### Advanced tabs
This is the same thing as a header: you will be able to write your own header which will be used in the seed you generate. To learn how to write an header, check [this document](https://docs.google.com/document/d/1IR1DHnbtO8rydCLEgFh-yp3iRkzZbFAG-EmR5hxrfmU/edit#heading=h.2itjggdmfz7p)