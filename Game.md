*Resource - api/v1/game*  
Method - GET  
Response Type - [Game[]](objectmodel/game)

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|nickname|string|a specific nickname to limit the query by|optional|

[Back to TOC](home)
- [Find Game by Id](#find-game-by-id)
- [Find Trainer In Game](#find-trainer-in-game)
- [Create New Game](#create-new-game)
- [Add New Trainer to Game](#add-new-trainer-to-game)
- [Create Wild Pokemon](#create-wild-pokemon)
- [Import Game](#import-game)
- [Add Trainer Stats](#add-trainer-stats)
- [Start Game](#start-game)
- [End Game](#end-game)
- [Add Npcs to Game](#add-npcs-to-game)
- [Remove Npcs from Game](#remove-npcs-from-game)
- [Reset Trainer password](#reset-trainer-password)
- [Delete Game](#delete-game)
- [Export Game](#export-game)

---

## Find Game by Id
Endpoint - {gameId}  
Method - GET  
Response Type - [Game](objectmodel/game)

---

## Find Trainer In Game
Endpoint - {gameId}/find/{trainerId}  
Method - GET  
Response Type - [Game](objectmodel/game)

---

## Create New Game
Endpoint - new  
Method - POST  
Response Type - [Game](objectmodel/game)  
Grants a ptaSessionAuth token  

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|nickname|string|a nickname for the game session|optional|
|gmUsername|string|GM's username|required|
|gmPassword|string|GM's password|required|
|gameSessionPassword|string|the password for the game session|required|

---

## Add New Trainer to Game
Endpoint - {gameId}/new  
Method - POST  
Response Type - [Trainer](objectmodel/trainer)  
Grants a ptaSessionAuth token

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|trainerName|string|Trainer's username|required|
|password|string|Trainer's password|required|


---

## Import Game
Endpoint - import  
Method - POST  
Content Type - application/octet-stream  
Response Type - null  
Expects a .json file matching the ExportedGame schema

---

## Create Wild Pokemon
Endpoint - {gameMasterId}/wild  
Method - POST  
Response Type - [Pokemon](objectmodel/pokemon)  
Requires a ptaSessionAuth token in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|pokemon|string|A pokemon's name|required|
|nature|string|A pokemon's nature|required|
|gender|string|A pokemon's gender|required|
|status|string|A pokemon's status|required|
|nickname|string|The pokemon's nickname|optional|

---

## Add trainer Stats
Endpoint - {trainerId}/addStats  
Method - PUT  
Response Type - [Trainer](objectmodel/trainer)  
Requires a ptaSessionAuth token in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|class|int|The trainer's class|required|
|origin|int|The trainer's origin|required|
|attack|int|The trainer's attack stat|required, between 1 and 10|
|defense|int|The trainer's defense stat|required, between 1 and 10|
|specialAttack|int|The trainer's special attack stat|required, between 1 and 10|
|specialDefense|int|The trainer's special defense stat|required, between 1 and 10|
|speed|int|The trainer's speed stat|required, between 1 and 10|

---

## Start Game
Endpoint - {gameId}/start  
Method - PUT  
Response Type - null  
Grants a ptaSessionAuth token

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameSessionPassword|string|Game's password|required
|gmUsername|string|Trainer's username|required|
|gmPassword|string|Trainer's password|required|

---

## End Game
Endpoint - {gameId}/end  
Method - PUT  
Response Type - null  
Requires a ptaSessionAuth token in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|

---

## Add Npcs to Game
Endpoint - {gameId}/addNpcs  
Method - PUT  
Response Type - null  
Requires a ptaSessionAuth token in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|
|npcIds|string[]|npcs to add to the game|required|

---

## Remove Npcs from Game
Endpoint - {gameId}/removeNpcs  
Method - PUT  
Response Type - null  
Requires a ptaSessionAuth token in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|
|npcIds|string[]|npcs to remove from the game|required|

---

## Reset Trainer password
Endpoint - reset  
Method - PUT  
Response Type - [Trainer](objectmodel/trainer)

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|trainerId|string|Trainer's id|required|
|password|string|Trainer's password|required|

---

## Delete Game
Endpoint - {gameId}  
Method - DELETE  
Response Type - [Game](objectmodel/game)  
Requires a ptaSessionAuth token in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|
|gameSessionPassword|string|Game's password|required|

---

## Export Game
Endpoint -{gameId}/export  
Method - Delete  
Response Type - [ExportedGame](objectmodel/exportedgame)  
Requires a ptaSessionAuth token in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|
|gameSessionPassword|string|Game's password|required|

---
