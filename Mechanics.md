# Mechanics
##Notes for as we're going(someone should set this up pretty just putting stuff while coding)
Need to make clear that player 0 places traps on left side of map and thieves on right, vice versa for player 1. 

Also Note that roundTurnNumber includes both players turns, so Turn 0 is player 0 turn 1, Turn 1 is player 1 turn 1, Turn 2 is player 0 turn 2, etc.

Might want to note that tiles are accessed in 1 dimensional array, most will expect a 2d array.
## Basics

Round based dual AI game. Every game is first to win 3 rounds. On each player's first turn of each round each player is give 500 (in game money is called scarabs). With that 500 scarabs they can buy and place traps  and move their sarcophagus (for free) in their pyramid,. After their first turn their money is reset back to $500 and they can now buy only Thieves in the enemies pyramid with the goal of pathing to the enemy's sarcophagus. Traps placed by the enemy are not sent to the player until they are discovered. When a thief ends a turn on the enemy sarcophagus without dying that player wins that round. After 150 turns, or if all players' thieves are dead, the winner of the round will be the player who had a thief that got the closest.

## Map
50x25 tiles. The first player has the left half of the map (so a 25x25 square) as their "pyramid" and the second player has the right half.

The view is top down, like most games. Every tile is either an open tile or, a Wall. Walls prevent [most] units from pathing through them.

Each round a 25x25 pyramid of Walls and open tiles is procedurally generated. There should be no obvious long hallways or "best" tile that is the hardest to get to. 4 spawn points will be on the perimeter of the map that are where new theives are spawned, and traps cannot be placed on that tile. This pyramid scheme is used for each player's layout, and each of their sarcophagus are placed on the same location.

Although we will display the two pyramids side by side, game objects can not cross from one pyramid to the other.

## Tiles
Tiles have types for determining whether they are walls, spawn points, or normal tiles.
* 0 = normal tile
* 1 = spawn tile
* 2 = wall tile

Adjacent tiles are those tiles immediately to the left, to the right, above and below of the tile under consideration. Diagonal tiles **don't** count as adjacent. 

## Thieves
* Any number of thieves of any type can stack on the same tile.
* Thieves can move N number of times per turn (N being determined by their type) or do an action if their class has one, but not both. (This is accomplished by making actions require maxMovements movementsLeft)
* Thieves do not die till the end of the players turn, when the server determines if they triggered any traps
* Every thief type can be purchased at most 10 times per round.
* Types [(Discussion)](http://r99acm.device.mst.edu:8000/t/different-thief-types-decided/62/2)
  * **Bomber**: Crazed man, comes with a stick of dynamite.
    * Cost: $250
    * 4 moves per turn
    * 1 `specialsLeft`
    * Action: chooses an adjacent tile and destroys anything on that tile. Walls can be destroyed, traps can be destroyed, and allied thieves can be destroyed this way.
  * **Digger**: Dirty curmudgeon, comes with a shovel
    * Cost: $200
    * 3 moves per turn
    * 1 `specialsLeft`
    * Can pass through a wall tile once per life. If they end their turn in a wall they die.
  * **Ninja**: Hot from Japan! Has ninja reflexes to survive attempts on it's life (includes bombs thrown by bombers, but does not include the mummy - see the Mummy section within the Traps section).
    * Cost: $150
    * 5 moves per turn
    * has 1 `specialsLeft` upon spawning. When it should die that is decremented and upon 0 it will die like normal.
  * **Guide**: A bribed laborer from the other pharaoh. Comes with a torch that reveals traps
    * Cost: $100
    * 3 moves per turn
    * At the beginning of the owner's turn any unrevealed traps adjacent to guides are automatically revealed, even if not activated yet. Note: This is a passive ability - traps will be _automatically_ revealed. AIs do not need to do anything. These revealed traps remain revealed for the rest of the round, just like any other revealed traps.
  * **Slave**: A forced slave that has no useful skills.
    * Cost: $25
    * 2 moves per turn


## Traps
* Can only be placed on each player's first turn of each round.
* Cannot stack
* When revealed, remain revealed for the rest of the round.
* Have a cost, and only 10 of each type can be purchased per round.
* Are either lethal or not, there is no concept of damage.
* Some traps activate automatically, others the trapper must activate on their turn.
* Traps have the following flags/variables (could have better names)
  * `cost`: how much the trap costs to place
  * `startsVisible`: Whether this trap is immediately visible to its opponent (like the sarcophagus).
  * `activatesOnWalkedThrough`: kills/freezes units automatically that land on this tile then walk off it during the same turn. default to `false` (0 in the server)
  * `turnsToActivateOnTile`: kills/freezes units that end X turn on the same tile as the trap, with X being this value. Default to `0` meaning it does not kill. `1` means it kills at then end of 1 turn (most common).
  * `canPlaceOnOpenTiles`: can place on open tiles. defaults to `true`
  * `canPlaceOnWalls`: can place on walls (blocked tiles). defaults to `false`
  * `activationsRemaining`: how many more times the trap can be activated before being permanently deactivated. defaults to infinite.
  * `maxActivations`: Maximum number of times a trap type can activate
  * `cooldown`: how many turns remain before the turn can be re-activated. 0 means it is activated or can be activated
  * `hasAction`: Whether or not this trap can call the act(x, y) function
  * `act(x, y)`: special function some traps can use to act in that direction
  * `deactivatable`: if the trap can be deactivated so it doesn't automatically kill on the enemy's turn. defaults to false.
  * `freezesForTurns`: how many turns affected thieves are frozen (receive no moves) for. defaults to 0.
  * `explosive`: when destroyed via dynamite kills adjacent thieves. defaults to `false`.
  * `unpassable`: can not be passed through, nullifying moves into this trap. defaults to false (so most traps can be passed through)
* Types [(Discussion)](http://r99acm.device.mst.edu:8000/t/what-traps-should-we-use-decided/79/1)
  * **Sarcophagus**: Stepping on it wins the round 
	   * `cost`: $0
           * `maxInstances` = 1
   * **Spike Pit**: kills the first person to walk across it (their body can then be used as a gruesome bridge)
	   * `cost`: $25
       * `killsWhenPathedThrough`, `killsWhenEndedOn` = true
       * `activationsRemaining` = 1
       * `deactivatable`: true
   * **Swinging Blade**: A blade that alternates between "on" and "off" the tile each other turn. If a thief walks onto the tile while the blade is "on" they die.
	   * `cost`: $40
	   * `killsWhenPathedThrough` = true
       * `cooldown` = 3 turns after activated
  * **Boulder**: Boulder placed on a wall, when `act()`ed in a direction kill all thieves in that hallway.
       * `cost`: $100
       * `act(x, y)`: the direction to roll in (+/-1 x or y for N, E, S, W). All tiles in that direction of the trap till you hit a wall are hit and kills all thieves.
       * `canPlaceOnWalls`: true
       * `canPlaceOnOpenTiles`: false
  * **Spider Web**: cheap, once activated freezes that thief for 3 turns.
      * `cost`: $10
      * `turnsFrozenFor`: 3
      * `deactivatable`: true
 * **Quicksand**: cheap, kills thieves that stay on it for more than 1 turn.
     * `cost`: $15
     * `killsWhenEndedOn`:  2 (so you have to end your turn on it twice in a row)
     * `deactivatable`: true
 * **Oil Vases**: placed in walls, dynamite used on that wall burns the oil which catches nearby thieves on fire (killing them).
	 * `cost`: $50
	 * `explosive`: true
	 * `canPlaceInWalls`: true
	 * `canPlaceOnOpenTiles`: false
	 * `deactivatable`: true
 * **Arrow Wall**: Shoots poisonous arrows at thieves that land on it. Thieves must run past it.
	 * `cost`: $75
	 * `killsWhenEndedOn`: 1
	 * `deactivatable`: true
 * **Head Wire**: A thin blade placed at roughly neck level. Thieves that pass through a tile with this trap are beheaded. They must land ON the tile, then walk past the next turn to avoid.
     * `cost`: $75
     * `killsWhenPathedThrough`: true
     * `deactivatable`: true
 * **Mercury Pit**: A pit of mercury, toxic to those that swim through it. Dynamite must be used to destroy. Might be too overpowered to have an always lethal trap like this.
	 * `cost`: $300
     * `killsWhenPathedThrough`: true
     * `activationsRemaining`: 5
 * **Mummy**: A "trap" that is actually a unit. The trapper can control them in their pyramid during their turns. They are slower (move less tiles per turn) than thieves but instantly kill thieves (including ninjas) they walk on/through. Mummies can be blown up, or outrun (but hopefully not into dead ends...).
     * `cost`: $250
     * `act(x, y)`: basically move to that tile. must be adjacent. can move (act) once per turn. 
 * **Fake/Rotating Wall**: This is a trap that trappers place and it blocks movement through it. Enemy thieves must try to `move()` through (thus "activating") it 5 times to destroy it, or throw dynamite on it. By tying it's health to thieves movement number, weaker units (like Slaves) are harder to rush with (because they can't move as much).
     * `cost`: $60
     * `unpassable`: true
     * `activationsRemaining`: 5
