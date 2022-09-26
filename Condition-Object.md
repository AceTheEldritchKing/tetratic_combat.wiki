[Java Implementation](https://github.com/AceTheEldritchKing/tetratic_combat/blob/main/src/main/java/smartin/tetraticcombat/ItemResolver/Condition.java )    
The ConditionObject has the following Attributes:  
type,  
key,  
value,  
improvement,  
[config](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Config),   
conditions (this is a list of ConditionObjects).  


A Condition Object Checks for Conditions and if the Condition is true applies the supplied [config](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Config) to the item.  

If other conditions are defined in this condition Object they have Priority.
This means they IF they have a valid config their config is used, not this config in this Condition Object.  

# Types
The Type of the Object dictates the use of key, value and improvement
## empty / no value
This Conditions is regarded as true no matter what
## "module"
**key** is required  
It represents the Module Slot    
**value** is required  
It represents the Module in the Slot  
**improvement** has no use for the type "module"  
It represents the Module in the Slot  
## "improvement"
**key** is optional 
It represents the Module Slot    
**value** is optional 
It represents the Module in the Slot  
**improvement** is required  
It represents the key of the improvement.  
If a slot or/and module are set it only checks on these conditions.  

[Config Object](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Config)