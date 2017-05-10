FREE20 STYLE GUIDE
======

Scripting
----
*Spacing*  
All indents are tabs. No space indentation.  
Anything encased in brackets should have a space of padding between opening and closing brackets:  
`get_node( "This Node" ).set_pos( pos )`  
Put spaces between all operators: `var A = B + ( C / R )`  
Except when concatonating strings and string vars:  `var name = "Mr. " +lastname+ " Jr."`  

*Strings*  
Use `"double-quotes"` for all String primitives, unless the string itself is `'"in quotes"'`.  

*Members*  
Utilize `self.` when refering to global members. This sets them apart from members in the local scope, and ensures that any setget written for that member is called.  

*Methods*  
Method names are `snake_case`, and should have standard descriptive name; utilize `get_`, `set_`, `can_`, `is_`, `has_`,  when relevant.  
Signal callback methods should follow a rough `_on_[emittername]_[signalname]( args ):`

*Arrays/Dictionaries*  
Use nested-stack style for large arrays/dicts.  

    var nest = [
            [
            "birds",
            "eggs",
            ],
            [
            "names",
            "values",
            ],
        ];
    var nestdict = {
        "birds": {
            "chirpy": 0,
            "chappy": 0,
            "moe": 0,
            },
        "eggs": {
            "blue": 0,
            "white": 0,
            "speckled": 0,
            },
        };

Leave a comma at the end of the last element in a list so elements can be manipulated easily later.  
Only use one-line arrays/dicts if they have very few short-name elements.  
`var tinylist = [ "beep", "boop" ]`

*Vars & Names*  
**Constants** are in `SCREAM_CASE`  
**Scene/Script names** are in `CamelCase`  
**Singletons** are in `CamelCase`  
**MAJOR/Instanced Nodes** are in `CamelCase`  
**MINOR Nodes** are in `lowercase`  
**Methods & members** are in `snake_case`  
**when in doubt** use `snake_case`  

*Common Args & Terms*  
Try to use `who`, `what`, `from`, `to` where possible.  
**what** : a generic value, usually `int`, `bool` or `float`  
**who**,**from** : reference to an Actor `Object`  
**from_name** : `String` name of an `Object`  
**cell**,**square** : `Vector2` position on a Board `TileMap`  
**data** : `Dictionary` of generic Data  
**list** : `Array` of generic Data  
**step** : The act of an Actor moving from its current cell into an adjacent cell  
____
Script Structure
----
Try to organize your script according to the template below. A copy of this script is in the project under `res://resources/ScriptTemplate.gd`.  

	extends Node
	
	# SIGNALS #
	
	
	# MEMBERS #
		# ONREADY VARS #
	
		# EXPORT VARS #
	
		# DEFINED MEMBERS #
		
		# NULL/EMPTY MEMBERS #
		
		# PRIVATE MEMBERS #
	
	
	# PUBLIC METHODS
		# PUBLIC SETTER/GETTER FUNCS #
		
		# OTHER PUBLIC FUNCS #
	
	
	
	# _PRIVATE METHODS #
		# _INIT ( _ready(), _enter_tree() ) #
		
		# _PROCESS CALLBACKS ( _process(), _input( ev ) ) #
		
		# _PRIVATE SETGETTERS ( _set_foo( what ), _get_foo() ) #
		
		# _SIGNAL CALLBACKS ( _on_Button_pressed() ) #
		
		# _OTHER PRIVATE FUNCS ( _foo( bar ) ) #
	


