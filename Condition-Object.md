[Java Implementation](https://github.com/AceTheEldritchKing/tetratic_combat/blob/main/src/main/java/smartin/tetraticcombat/ItemResolver/Condition.java )    
The ConditionObject has the following Attributes:  
type,  
key,  
value,  
improvement,  
[config](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Config),   
conditions (this is a list of ConditionObjects).  

# Types
The Type of the Object dictates the use of key, value and improvement
## empty / no value
This Conditions is regarded as true no matter what
## "module"
### key is required  
It represents the Module Slot    
### value is required  
It represents the Module in the Slot  
## "improvement"

is true if a improvment is on the module slot and module of the key and value.
if the module slot or module (key and value) are not set they are not checked for.

If a improvement is true it checks its list of Condition Objects.
if one of these Objects returns true and has a valid config this config is used, otherwise the config of this Condition is used.
This allows for complex Conditions with all Module and Improvment combinations possible.  

[Config Object](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Config)