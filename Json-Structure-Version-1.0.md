# Overview
  This Page explains the basic Structure of the Json File.
  The [java Implementation](https://github.com/AceTheEldritchKing/tetratic_combat/blob/main/src/main/java/smartin/tetraticcombat/ItemResolver/JSONFormat.java) can be found here.     
**Version**:  
&nbsp; A Version needs to specified to allow future changes.  
&nbsp; Currently just put 1.0 in there as no other handler exists.  
**Attributemap**:  
&nbsp; This map is a String(Slot) String(Module) [Condition Object](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Object) Map.  
&nbsp; In Practice this means the MajorModule slot comes first, then the minor module Slot and then the Condition Object.  
&nbsp; Here is a good [example](https://github.com/AceTheEldritchKing/tetratic_combat/blob/main/src/main/resources/data/tetratic/configs/aof.json) of the AoF config.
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
