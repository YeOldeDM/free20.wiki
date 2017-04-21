Game
=====
The root node of the main game scene.  
----
**#SIGNALS#**  
**active_actor_set**( _actor_ )  

**announce_check**( _who_, _check_, _blurb_ )  

**announce_roll**( _who_, _roll_, _blurb_ )  

***

**#PUBLIC METHODS#**

`Dictionary` **check**( _announcement_="rolls a check!", _from_name_="--", _DC_=9, _mod_=0, _has_advantage_=RPG.BOON.none )  
`Dictionary` **roll**( _announcement_="rolls some dice!", _from_name_="--", _roll_=[1,6], _mod_=0 )  
`Void` **set_active_actor**( _actor_ )  
`Void` **show_actorsheet**( _actor_ )  




