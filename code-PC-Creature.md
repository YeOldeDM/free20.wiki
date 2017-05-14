Creature
=====
The Creature holds members and methods common to both Characters and Monsters.
____
**Signals**  
name_changed()  
hp_changed()  
max_hp_changed()  
____
**Members**  
name  
HD  (Hit Dice)  
base_movement  
size  
HP  (Hit Points)  
HP_log ( *maybe not?* )
status_effects  

____
**Public Methods**  
 
get_actor_name()  
set_actor_name( what )  
set_current_HP( what )  
set_max_HP( what )
set_base_movement( what )
get_current_HP()  
get_max_HP()  
get_HP_rate()  
get_base_movement()  
has_status_effect( what )  
add_status_effect( effect, duration=-1 )  
remove_status_effect( effect )  
process_status_effects()  
fill_HP()  

calculate_total_hitpoints()  
roll_HD()  
create_HP_log()  


