# Overview
  The config object is supposed to tell the what type of configuration is applied
  It supplies a BetterCombat configuration and some additional optional values.
  The [java Implementation](https://github.com/AceTheEldritchKing/tetratic_combat/blob/main/src/main/java/smartin/tetraticcombat/ItemResolver/ExpandedContainer.java) can be found here.  

# Structure
* scaleX
* scaleY
* scaleZ
* attributes
## Scale
The scale values are optional to apply a scale on top of the ItemRenderer so the weapon apears bigger.  
This was implemented so bigger weapons like spears did not look too out of place.  
This is compatible with 32x32 Tetra Texturepacks
## Attributes  
The attributes are the same as BetterCombats attributes in its Json files  
https://github.com/ZsoltMolnarrr/BetterCombat#custom-attributes