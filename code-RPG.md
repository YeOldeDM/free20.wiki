RPG
=====
A singleton which provides methods for RPG-related functions, such as rolling dice.
 
----
**#CONSTANTS & ENUMS#**  
`cons`t ALIGNMENT = {
	'demeanor': [
		'lawful',
		'neutral',
		'chaotic',
		],
	'nature': [
		'good',
		'neutral',
		'evil']
	}  

`enum` GENDER {
	male,
	female,
	none
	}  

`enum` BOON {
	advantage,
	disadvantage,
	none
	}  


`enum` CRITICAL {
	hit,
	miss,
	none
	}  


`const` DIRECTIONS = {
	'N':	Vector2(0,-1),
	'NE':	Vector2(1,-1),
	'E':	Vector2(1,0),
	'SE':	Vector2(1,1),
	'S':	Vector2(0,1),
	'SW':	Vector2(-1,1),
	'W':	Vector2(-1,0),
	'NW':	Vector2(-1,-1)
	}

**#PUBLIC METHODS#**  

`Int` **roll_low_to_high**( low, high )  

`Int` **ndx**( n, x )  

`Int` **dx**( x )  

`Int` **d20**()  

`Int` **d20_advantage**()  

`Int` **d20_disadvantage**()  

`Dictionary` **check**( DC=9, mod=0, has_advantage=BOON.none )  

`Dictionary` **roll**( mod=0, dice1=[1,6], dice2=null, dice3=null, dice4=null, dice5=null, dice6=null )  

`String` **get_check_as_string**( data )  

`String` **get_roll_as_string**( data )  



Edit Message

Write a small message here explaining this change. (Optional)
Save Page
Contact GitHub API Training Shop Blog About
© 2017 GitHub, Inc. Terms Privacy Security Status Help