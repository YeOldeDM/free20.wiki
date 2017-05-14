Some documentation on the game's code.  

RPG
=========
The [[RPG|code-RPG]] singleton provides all methods for global RPG-centric things.  

GLOBALS
=========
Many objects in the game will create a reference to itself in `Globals`. These objects used often, and from several areas of the scene.  
-----  
`Globals.active_actor`: Will return a reference to the current Actor node.  

[[Game|code-Globals-Game]]  
[[Board|code-Globals-Board]]  
[[ActionSensor|code-Globals-ActionSensor]]  
[[ActionController|code-Globals-ActionController]]  
[[InitManager|code-Globals-InitManager]]  
[[MessageBox|code-Globals-MessageBox]]  

_____

PLAYER CHARACTERS
=========
A PC (or any other creature) is a composite of nodes.  
----- 
[[Actor|code-PC-Actor]]  The ACTOR is responsible for creating the control between a character's entity in the world and the Creature node representing that character.  
[[AbilityScores|code-PC-AbilityScores]]  The root class of a Creature. Stores and manages a creature's ability scores.  
[[Creature|code-PC-Creature]]  The Creature node acts as the centerpeice of a character's data structure.  

