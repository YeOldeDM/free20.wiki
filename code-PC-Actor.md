Actor
=====
The Actor links the Creature to its surrounding world. Actors act as controllers for character team, movement and placement, action management as well as their visual representations.
____
**Members**  
team  
max_movement  
movement_spent  
initiative  
move_history  
step_sprites  
action_states  
threatened_by  
____
**Components**  
creature  
weapon  
armor  
____
**Public Methods**  
**get_team**()  
**set_team**( *int* what )  
**get_actor_name**( *str* what )  
**set_actor_name**()  
**set_icon**( *Texture* texture )  
**get_icon**()  
**get_icon_outline_color**()  
**set_icon_outline_color**( *Color* color )  
**set_focus**( *bool* is_focused )  
**is_focus**()  
**set_target**( *bool* is_target )  
**is_target**()  

get_attack_mod()  
get_armor_class()  
get_initiative_mod()  
roll_init()  
take_damage( amount )  
heal_damage( amount )  
die()  
fill_hp()  

get_neighboring_actors()  
get_threat_squares()  
is_out_of_movement()  
has_movement( amount )  
can_step_to_cell( cell )  
can_finish_movement_in_cell( cell )  
can_react()  
can_reach( other_actor )  
can_provoke_opportunity()  

add_step_sprite( cell )  
clear_step_sprites()  
undo_step()  

set_map_pos( cell )  
get_map_pos()  
