Death
Death occurs when your Current Health drops to or below 0. When you die you have a pre-determined (see Death Constants) number of seconds as a Corpse until you are automatically transported to a Shrine. Within that period of time you can be resurrected by another player or NPC.

If you do not recover your corpse and it decays then all of the items are returned to your character and the gold cost of corpse retrieval is deducted from your Character (and/or your Player’s Bank if the Character does not have sufficient gold on it).

Up to Level N (see Death Constants) you have no penalty for death. You are simply transported with no penalty or cost and all of your belongings to the nearest (or bound) Shrine. If you are not bound to any Graveyard or Shrine then you are transported to the default game Shrine (see Death Constants).

After Level N (see Death Constants) you have a choice:

You choose to recover your corpse manually within the allotted time of corpse decay. Choosing this method you simply go get your corpse where you died. Removing all items from your corpse removes it from the game.
You choose to pay a Coroner to recover your things. This costs Gold, but all of your belongings are transported magically to you. The cost of corpse retrieval is a base cost (see defaultCoronerCostPercentage constant) multiplied a Corpse Retrieval Calculation.
Corpse Retrieval Cost
Retrieval Cost = (Base Cost x (Distance (in rooms) to Corpse from Coroner / 10)) x Vendor Markup Rate

Shrines
These are special Rooms that are flagged as Shrines (see Room Definition). You can bind to these Rooms and if you die you are transported to your bound Shrine (or the default if you are not bound anywhere).

Player Corpses
Player corpses are special containers that have no object or mouth size limit, are one-way (meaning items can be retrieved but not placed), have a duration after which they are destroyed by the system, and are locked to the player who's corpse it is

Monster Corpses
Monster corpses are special containers that are similar to player corpses in that they have no object or mouth size limit, are one-way, have a duration, and are locked. Unlike player corpses, however, monster corpses are locked to the player who issued the killing blow.

Death Constants
corpseDurationSecs – Duration (in seconds) that a corpse remains on the ground before expiring (being destroyed)
deathHybridLevel - Level at which the Hybrid Death System kicks in
defaultBindLocation - Default Room (Shrine) Id for binding
deathDurationSecs - Duration (in seconds) that you can remain dead before being transported to your bound Shrine (giving others a chance to resurrect you
defaultCoronerCostPercentage - Percentage of value of items a Coroner charges to retrieve items automatically by default.
Death Processing
During combat death can occur. When it does, outlined below is how it works in a non-grouped setting:

What died?
Monster
Create corpse on death
Lock Corpse to Player
Generate Loot (see Treasure)
XP Award to Player who dealt deathblow
Player-Character
Placed into incapacitated state for deathDurationSecs (constant)
Has duration expired?
No, can be resurrected by friends or can manually "recall" to binding point.
Yes, transported to bind point (or default).
Is level greater than deathHybridLevel (constant)?
No, all equipment and items in inventory included with recall
Yes, create corpse on ground at point of death.
Place equipment and items from inventory onto corpse
Corpse will decay in corpseDurationSecs (constants)
Lock corpse to player-character
If corpse expires before player returns
Contents are returned to player-character
Coin cost (defaultCoronerCostPercentage, constants) is deducted from player
alternatively, player can pay Coroner to retrieve contents of corpse (cost based on distance)