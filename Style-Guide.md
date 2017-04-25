FREE20 STYLE GUIDE
======

Scripting
----
*Strings*  
Use `"double-quotes"` for all String primitives, unless the string itself is `'"in quotes"'`.  

*Methods*  
Method names are `snake_case`, and should have standard descriptive name; utilize `get_`, `set_`, `can_`, `is_` when relevant.  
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
Only use one-line arrays/dicts if they have very few short-name elements.  `var tinylist = [ "beep", "boop" ]`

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
**who**,**from** : reference to an Actor `Object`  
**from_name** : `String` name of an `Object`  
**cell**,**square** : `Vector2` position on a Board `TileMap`  
**data** : `Dictionary` of generic Data  
**list** : `Array` of generic Data  
**step** : The act of an Actor moving from its current cell into an adjacent cell  
