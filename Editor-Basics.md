Levels in Magic Carpet consist of approximately six different types of objects, or in Bullfrog parlance, Things:

* Scenery
* Creatures
* Players
* Effects
* Switches
* Spells

## Placing Creatures

Note: There is no way to script or control an enemy's behaviour in Magic Carpet. Once an enemy is placed, it will autonomously behave as the game's AI dictates for that enemy type. It's not possible e.g. make an enemy move to a certain point on the map other than spawning them directly there.

creatures are generally setup in two ways:

1) simply placed on the map. They will spawn on game start.
2) Placed on the map and then bound to a switch. This is achieved by setting their DisId AND SwiId variables to match the SwiId of the desired switch. When this is configured, the enemy will not spawn until the switch has been triggered, and they will then appear at the point they were positioned in the editor.

### Creatures and switches

Any switch type can be used to spawn an enemy, using the method outlined above. However, there are specific switch types to handle the player defeating different types of creatures. These are the switches named after an enemy type - they will trigger once all of that specific enemy type on the map has been defeated. Examples are the Dragon or Genie switches, which will trigger once all Dragons and all genies on the map have been killed, respectively. If none of those creatures existed on the map to begin with, they won't fire. See the Switches section for more detail
The Creature All switch goes further, and will trigger once ALL creatures on the map are killed, regardless of type.

### Special notes for Creatures

Trolls and Apes share the same Thing number. It's not possible to choose which of the two will be placed in-game, this is determined pseudo-randomly by the level's seed. There is a lower chance that an Ape will be spawned rather than a Troll.

Genies always teleport to the player's position on spawn. Therefore their position on the map in the editor is arbitrary


## Switches

Switches enable more complex level design by hiding elements of the game until a condition has been met. Broadly speaking, most switches trigger when either:
a) the player moves to a point on the map  
Or
b) the player kills certain creatures

Although there are more uncommon and specific switch types as well.

Creatures, Spells, and Effects can be spawned/triggered by switches.

A switch is defined by its SwiId value. This must be unique for all switches. All Things with this Id set in the requisite fields (usually SwiId and also DisId) will be hidden in the game until the linked switch is triggered. 
Switches can also be chained together, with other switches set as a pre-requisite to trigger. An example of this would be a switch to trigger when the player goes to one side of the map, and then a second switch that triggers when the player goes to the other side, with the second switch requiring the first switch to be triggered before it can be triggered itself. If a visible switch is configured in this way, it will not be visible until the pre-requisite switch has been triggered first.

To link switches together in this manner, the later switch in the chain needs to have its DisId field set to the Id of the first switch. In this way it's possible to have large numbers of switches relying on others first, to require the player to complete objectives in sequence. Multiple switches can all require the same initial switch to be triggered to function.

all switches are represented by a circular area on the map. This area determines where switches triggered by entering or exiting its area will fire. The Switch Size field determines the size of this circle of effect on the map. While a size can be set for e.g. Creature switches, this has no effect.

## Spells

As with Creatures, Spells can be placed on the map as-is to be available from the level's start, or they can be spawned in via a switch. Spells have an important difference from other Things in the game in that they come in two varieties, and the SwiId value is actually used to store this information.

A SwiId of 1 sets a normal red spell jar
A SwiId of 5 sets a non mana-limited blue spell jar

As the SwiId field is used up for the above, the DisId field only is used to mark the number of the switch that will spawn this Spell (if any).
