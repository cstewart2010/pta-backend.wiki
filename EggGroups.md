[Back to Enums](enums)
* [Description](#description)
* [Example](#example)
* [Values](#values)
## Description
This enum is a flag, meaning you can combine them to get unique pairs.  
Two Pokemon are considered compatible for breeding if they share at least one EggGroup value in common.  
The *Ditto* EggGroup contains the value for all of the other enums, making it compatible with all other EggGroups except Undiscovered.

## Example
```
Muk is in the Amorphus EggGroup
Salamence is in the Dragon EggGroup
Dragapult is in the Amorphus/Dragon EggGroup
Muk and Salamence are incompatible
Muk and Dragapult are compatible
Salamence and Dragapult are compatible
```

## Values
|Name|Value|
|----|-----|
|Undiscovered|0|
|Amorphus|1|
|Bug|2|
|Dragon|4|
|Fairy|8|
|Field|16|
|Flying|32|
|Grass|64|
|Humanshape|128|
|Mineral|256|
|Monster|512|
|Water1|1024|
|Water2|2048|
|Water3|4096|
|Ditto|8191|