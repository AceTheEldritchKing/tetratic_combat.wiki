# Overview
  This page explains the basic structure of the Json file.
  The [java implementation](https://github.com/AceTheEldritchKing/tetratic_combat/blob/main/src/main/java/smartin/tetraticcombat/ItemResolver/JSONFormat.java) can be found here.     
**Version**:  
&nbsp; A version needs to specified to allow future changes.  
&nbsp; Currently just put 1.0 in there as no other handler exists.  
**Attributemap**:  
&nbsp; This map is a String(Slot) String(Module) [Condition Object](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Object) map.  
&nbsp; In practice this means the major module slot comes first, then the minor module slot and then the [Condition Object](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Object).  
&nbsp; Here is a good [example](https://github.com/AceTheEldritchKing/tetratic_combat/blob/main/src/main/resources/data/tetratic/configs/aof.json) of the AoF config.
```javascript
{
  "Version": 1.0,
  "attributemap":{
    "module/slot": {
      "module/key": {
        [ConditionObject](https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Object)
      }
    }
  }
}
```
