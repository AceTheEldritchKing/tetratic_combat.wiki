# Overview
   The Condition Object allows to set animation behind other conditions than just one major module.
   It is required. If no type is set the condition is regarded as true and only the subconditions and its own config play a role.
   If a subcondition has a valid config and is true the config of the subcondition takes priority.
   The [java implementation](https://github.com/AceTheEldritchKing/tetratic_combat/blob/main/src/main/java/smartin/tetraticcombat/ItemResolver/Condition.java) can be found here.
   
  
# Structure
The Condition Object has the following attributes:  
* [type](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Object#types), 
* key,  
* value,
* improvement, 
* [config](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Config), 
* conditions (this is a list of ConditionObjects). 
# Types
The Type dictates what kind of condition is checked against.
## Empty / no value / default handling
This conditions is regarded as true no matter what
## "module"
**key** is required  
It represents the module slot    
**value** is required  
It represents the Module in the Slot  
**improvement** has no use for the type "module"  
[Example](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Example-second-Module-based-Animations)  
## "improvement"
**key** is optional 
It represents the module slot key   
**value** is optional 
It represents key the actual module in the slot  
**improvement** is required  
It represents the key of the improvement.  
If a slot or/and module are set it only checks on these conditions.  
[Example](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Examples-Improvement-based-Animation)   

# [Config Object](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Config)