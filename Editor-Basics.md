Levels in Magic Carpet consist of approximately six different types of objects, or in Bullfrog parlance, Things:

* Scenery
* Creatures
* Players
* Effects
* Switches
* Spells

## Scenery

Scenery is a remarkably small and specific subtype of object in Magic Carpet. They are permanent landmarks that can't be spawned by a switch. They are used simply by directly placing them on the map in the editor. They don't have any special attributes to set beyond this.


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

</head>

<body link="#0563C1" vlink="#954F72">


Scenery   Thing | Notes
-- | --
Tree | There are two types of tree used   in the game. It's not possible to choose which is used where, they are set   pseudo-randomly (as they use a seed they will always be the same choice when   the level is loaded)
Standing   Stone | Purely decorational, they do   have a special property that is important: when placed inside any kind of   switch, they will flash on the map, drawing attention to the area. This   includes hidden switches, and ones that can't yet be triggered as a   pre-requisite switch has not been activated
Dolmen | The stonehenge-like healing   stones
Bad   Stone | These are the standing stones   with the witch creature statue carved into it. They behave exactly as   Standing Stones do, i.e. flash when placed inside a switch's area
Blue   Dome | A leftover from when the game  used 2D billboard textures for buildings. Not recommended for use in levels   due to how tiny the object is
Blue   Dome | Duplicate of above



</body>

</html>


## Placing Creatures

Creatures are generally setup in two ways:

1. Simply placed on the map. They will spawn on game start.
2. Placed on the map and then bound to a switch. This is achieved by setting their DisId AND SwiId variables to match the SwiId of the desired switch. When this is configured, the enemy will not spawn until the switch has been triggered, and they will then appear at the point they were positioned in the editor.

### Creatures and switches

Any switch type can be used to spawn an enemy, using the method outlined above. However, there are specific switch types to handle the player defeating different types of creatures. These are the switches named after an enemy type - they will trigger once all of that specific enemy type on the map has been defeated. Examples are the Dragon or Genie switches, which will trigger once all Dragons and all genies on the map have been killed, respectively. If none of those creatures existed on the map to begin with, they won't fire. See the Switches section for more detail.

The Creature All switch goes further, and will trigger once ALL creatures on the map are killed, regardless of type.

### Special notes for Creatures

Trolls and Apes share the same Thing number. It's not possible to choose which of the two will be placed in-game, this is determined pseudo-randomly by the level's seed. There is a lower chance that an Ape will be spawned rather than a Troll.

Genies always teleport to the player's position on spawn. Therefore their position on the map in the editor is arbitrary

Note: There is no way to script or control an enemy's behaviour in Magic Carpet. Once an enemy is placed, it will autonomously behave as the game's AI dictates for that enemy type. It's not possible to e.g. make an enemy move to a certain point on the map other than spawning them directly there.

## Switches

Switches enable more complex level design by hiding elements of the game until a condition has been met. Broadly speaking, most switches trigger when either:

a) the player moves to a point on the map  

Or

b) the player kills certain creatures

Although there are more uncommon and specific switch types as well.

Creatures, Spells, and Effects can be spawned/triggered by switches.

A switch is defined by its SwiId value. This must be unique for all switches. All Things with this Id set in the requisite fields (usually SwiId and also DisId) will be hidden in the game until the linked switch is triggered. 
Switches can also be chained together, with other switches set as a pre-requisite to trigger. An example of this would be a switch to trigger when the player goes to one side of the map, and then a second switch that triggers when the player goes to the other side, with the second switch requiring the first switch to be triggered before it can be triggered itself. If a visible switch is configured in this way, it will not be visible until the pre-requisite switch has been triggered first.

To link switches together in this manner, the later switch in the chain needs to have its DisId field set to the Id of the previous switch. In this way it's possible to have large numbers of switches relying on others first, to require the player to complete objectives in sequence. Multiple switches can all require the same initial switch to be triggered to function.

All switches are represented by a circular area on the map. This area determines where switches triggered by entering or exiting its area will fire. The Switch Size field determines the size of this circle of effect on the map. While a size can be set for e.g. Creature switches, this has no effect.

### Switch Types

<html><body>
<!--StartFragment--><p></p>

Value | Type | Notes
-- | -- | --
0 | Hidden Inside | A hidden switch activated once by the player moving inside its area
1 | Hidden outside | A hidden switch activated once by the player moving outside its area
2 | Hidden Inside re | A recurring/repeatable hidden switch activated by the player moving inside its area.
3 | Hidden outside re | A recurring/repeatable hidden switch activated by the player moving outside its area.
4 | On victory | This switch type triggers when the player completes the level (i.e. hit mana target). Levels 20 and 22 use this.
5 | Death Inside | The "Death" switch types don't actually do anything special. They  work exactly the same as regular hidden switches. The intention is that  these are two be used when the outcome of the switch will be bad for the  player (i.e. can make them dead!) so that it is obvious that is what  the switch is for in the editor. An example of this is LEV00025 - lots  of Death traps that trigger lethal meteor storms.
6 | Death Outside |  
7 | Death inside re |  
8 | Death Outside re |  
9 | Obvious Inside | A visible switch that triggers by the player moving inside its area.  Note, this and all obvious type switches shows a small X at its centre
0A | Obvious outside | A visible switch that triggers by the player moving outside its area
0B | Obvious Inside re | A repeatable visible switch that triggers by the player moving inside its area
0C | Obvious outside re | A repeatable visible switch that triggers by the player moving outside its area
0D | Dragon | These "creature" switches trigger once all creatures of their respective type on the map have been killed. Naturally this one triggers once all Dragons in a level are killed
0E | Vulture |  
0F | Bee |  
10 | Worm |  
11 | Archer |  
12 | Crab |  
13 | Kraken |  
14 | Troll |  
15 | Griffon |  
18 | Genie |  
1D | Wyvern |  
1E | Creature all | Triggers once all creatures of **all types** on the map have been killed
1F | Exit Level | LEV000049 Uses this switch type, it marks the final level of the game

<!--EndFragment-->
</body>
</html>

## Spells

As with Creatures, Spells can be placed on the map as-is to be available from the level's start, or they can be spawned in via a switch. Spells have an important difference from other Things in the game in that they come in two varieties, and the SwiId value is actually used to store this information.

* A SwiId of 1 sets a normal red spell jar
* A SwiId of 5 sets a non mana-limited blue spell jar

As the SwiId field is used up for the above, the DisId field only is used to mark the number of the switch that will spawn this Spell (if any).


## Effects

Effects are a broad church. The easiest way to think of them is they comprise everything visible in the game that is not a Creature, Spell, Player or Scenery (and the landscape itself). This includes things like volcanos, meteor traps, walls, teleports and even buildings.

Individual effects sometimes work in different ways, but they generally work in the same way as Spells and Creatures, in that they can nearly all be set to spawn only when a switch has been triggered by setting their DisId and SwiId values to that of the desired switch.

Note that Effects have an important role in defining a level's landscape. While a level's basic shape can only be determined by the seed used, Effects allow more landscape elements to layered on top of the unchangeable base. These include craters, canyons, mountain ridges, walls, and pathways. A good example of this is the game's final level (LEV00049.DAT). The map is in fact mostly barren and non-descript, and the above elements are used to instead create a complex landscape on top of this base.

Effect | Notes
-- | --
Explosion | An explosion that will damage   any creatures at its location
Big   explosion | A bigger explosion that will   damage any creatures at its location
Splash | A splash of water
Fire |  A small flame will burn for a while
Mini   Volcano | A small volcano that will erupt   lava
Volcano | A larger volcano that will erupt   lava
Mini   crater | A small crater in the landscape
Crater | A large crater in the landscape
White   smoke | A plume of white smoke that will   quickly disperse
Black   smoke | A plume of black smoke that will   quickly disperse
Earthquake | The earthquake spell will   trigger here towards the player
Meteor | A meteor trap will strike this   point, damaging any creatures or players here
Steal   Mana | Any wizard at this location will   have their mana stolen
Lightning | A lightning trap will strike   this point, damaging any creatures or players here
Rain of   Fire |  
Wall | An impassable wall. They work by   having a minimum of two points (wall effects) defined in the level and linked   via the Parent and Child values (based on their Thing number in the list) to   draw the wall to fit between the points. If only one wall is needed, both put   the next wall Thing in their parent field. For more complex walls, they chain   one end to Parent, the other in the Child field.
Path | A footpath drawn on the   landscape surface. Works exactly the same as Walls above, with segments   defined between each Thing acting as a node in the path connecting via   Parent/Child
Canyon | A canyon in the landscape.   Again, works exactly the same as Walls do, the canyon path is drawn between   each Thing acting as a node
Teleport | Uses the Parent field to store   the X coordinate of its destination, and the Child field for its   destination's Y coordinate
Mana   Ball | Loose mana. These start as a   single small ball with a value of 512 mana. To get bigger values, more small   balls are placed on the same point, and they will auto-merge into a larger   size on level start.
Villager   Building | The Parent field value   determines building type. 1 = Tent, various other values determine other   building types
Ridge   Node | A mountain ridge. Again, works   exactly the same as Walls do
Crab Egg | A crab egg. Once spawned, will   release a crab enemy into the level.


