```javascript
{
  "Version": 1.0,
  "attributemap":{
    "module/slot": {
      "module/key": {
        ConditionObject
      }
    }
  }
}
```
First the Version has to be classified.  
For the moment only Version 1.0 exists.  
After that the attribtemap has to be filled.  
This is a String-String Map.  
It checks for NBT key Value Combination.  
For Tetratic the norm is to use MajorModuleSlot and MajorModule as key and value.  
Now inside the key the interesting part begins, the ConditionObject.  

The ConditionObject has the following Attributes:  
type,  
key,  
value,  
improvement,  
config,  
conditions ( this is a list).  

There are currently 3 values for the type.  
empty/no value supplied  
  This Conditions is regarded as true no matter what  
module  
  requires a key and a value to be defined as well.  
  checks if the Tool in question has the module on that slot  
improvement  
  requires improvement, key and value are optional  
  is true if a improvment is on the module slot and module of the key and value.  
  if the module slot or module (key and value) are not set they are not checked for.  


If a improvement is true it checks its list of Condition Objects.  
if one of these Objects returns true and has a valid config this config is used, otherwise the config of this Condition is used.  
This allows for complex Conditions with all Module and Improvment combinations possible.  

The config has 4 values at the Moment.  
scaleX  
scaleY  
scaleZ  
attributes  

the 3 Scale values are optional and used for tetratics custom Weaponscalling.  
the Attributes are the same as BetterCombats Attributes in its Json Files  
https://github.com/ZsoltMolnarrr/BetterCombat  



