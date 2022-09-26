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
This javaclass is the Same as the Json structure 1.0  
https://github.com/AceTheEldritchKing/tetratic_combat/blob/main/src/main/java/smartin/tetraticcombat/ItemResolver/JSONFormat.java

First the Version has to be classified.  
For the moment only Version 1.0 exists.  
After that the attribtemap has to be filled.  
This is a String-String Map.  
It checks for NBT key Value Combination.  
For Tetratic the norm is to use MajorModuleSlot and MajorModule as key and value.  

The Condition Object is explained here
https://github.com/AceTheEldritchKing/tetratic_combat/wiki/Condition-Object



