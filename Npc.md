*Resource - api/v1/npc*  
[Back to Endpoints](endpoints)
- [Find Npc by Id](#find-npc-by-id)
- [Create new Npc](#create-new-npc)
- [Delete Npc](#delete-npc)

## Find Npc by Id
Endpoint - {npcId}  
Method - GET  
Response Type - [Npc](objectmodel/npc)

---

## Create New Npc
Endpoint - new  
Method - POST  
Response Type - [Npc](objectmodel/npc)

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|trainerName|string|Trainer's username|required|
|feats|string[]|comma separated list of feats|optional|
|classes|string[]|comma separated list of trainer classes|optional|

---

## Delete Npc
Endpoint - {npcId}  
Method - DELETE  
Response Type - null

---
