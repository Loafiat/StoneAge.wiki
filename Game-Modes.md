In Gorilla Tag, game modes are at the core of gameplay, whether you're tagging friends in infection, chucking them across the map in guardian, or even just talking with them in casual. Game modes are what specify the rules of play in the room you're in, so it's important for mods to know what goes on behind the scenes. Stone Age gives you easy access to the most common references to these game modes, along with easy access to each individual game mode manager.


### Table of Contents
- [What Are Game Mode Managers?](#what-are-game-mode-managers)
- [List of Game Mode Managers And Their Functions](#list-of-game-mode-managers-and-their-functions)
- [GameMode Class Reference](#gamemode-class-reference)


## What Are Game Mode Managers?
Game Mode managers are what controls the rules of the game mode you're in, they tell the game what material you should have, what speed you should be moving at, what sounds should be playing, and even sometimes what color you are. It's important to understand the game mode manager you're working with and how to interact with it.

## List of Game Mode Managers And Their Functions
Here's a list of every game mode manager in the game and it's functionality, the respective GameMode class references are listed in parethesis:
- CasualMode (Not listed)
  - A barebones game mode manager, only has a name and a game mode ID.
- GorillaTagManager (InfectionManager)
  - Keeps track of who touched who and compiles a list of all tagged players. If a tagged player touches a player who isn't on the list, that person gets added to the list. Depending on how many players are tagged, players' speed are set to balance things out. As more people are tagged, infected get slower, uninfected get faster, and vise versa. I will be comparing all further game modes to this as ultimately they are based on the original tag game mode.
- GorillaHuntManager (HuntManager)
  - Keeps track of who touched who like GorillaTagManager, but instead of a list of tagged players it contains a dictionary of people's targets. Upon touching someone, the game goes through a tree of conditions. If you're out, the player you touch gets slowed, if you're in and the player you touch is your target, you get their target and they're out, if you're in and the player you touch isn't your target, obviously nothing happens. If you have no target or are not in the dictionary the game treats you as out.
- GorillaPaintbrawlManager (PaintBrawlManager)
  - Keeps track of who gets hit by who, (unfinished while I get a better understanding of how paint brawl works)
- GorillaGuardianManager (GuardianManager)
  - Keeps track of how many time the guardian idol has been hit (unfinished while I get a better understanding of how the idol works)
- GorillaAmbushManager (GhostTagManager / AmbushManager)
  - Both ghost tag and ambush are grouped into the same class as they have the same functionality. A reskin of infection where instead of the usual infection material, tagged players instead go invisible and are only visible to each other. Tagged player's footstep sounds are amplified and particle effects are shown where they walk.

# Unfinished