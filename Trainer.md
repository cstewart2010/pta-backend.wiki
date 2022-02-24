*Resource - api/v1/trainer*  
[Back to Endpoints](endpoints)
- [Refresh GameMaster](#refresh-gamemaster)
- [Refresh Trainer](#refresh-trainer)
- [Find Trainers](#find-trainers)
- [Find Trainer](#find-trainer)
- [Find Trainer Pokemon](#find-trainer-pokemon)
- [Verify Login](#verify-login)
- [Verify Logout](#verify-logout)
- [Add Trainer Pokemon](#add-trainer-pokemon)
- [Add Items](#add-items)
- [Remove Items](#remove-items)
- [Delete Trainer](#delete-trainer)

---

## Refresh GameMaster
Endpoint - refreshGM
Method - GET  
Response Type - [Trainer](objectmodel/trainer)  
Requires both tokens in header  
Refreshes activity token

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|

---

## Refresh Trainer
Endpoint - refreshTrainer
Method - GET  
Response Type - [Trainer](objectmodel/trainer)  
Requires both tokens in header  
Refreshes activity token

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|trainerId|string|Trainer Id|required|

---

## Find Trainers
Endpoint - trainers
Method - GET  
Response Type - [Trainer[]](objectmodel/trainer)

---

## Find Trainer
Endpoint - trainers/{trainerName}
Method - GET  
Response Type - [Trainer](objectmodel/trainer)

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameId|string|The game id for the relevant game|required|

---

## Find Trainer Pokemon
Endpoint - {trainerId}/{pokemonId}  
Method - GET  
Response Type - [Pokemon](objectmodel/pokemon)

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|trainerId|string|Trainer Id|required|
|pokemonId|string|Pokemon Id|required|

---

## Add Trainer Pokemon
Endpoint - {trainerId}  
Method - POST  
Response Type - [Pokemon](objectmodel/pokemon)  
Requires a ptaSessionAuth token in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|
|pokemon|string|A pokemon's name|required|
|nature|string|A pokemon's nature|required|
|gender|string|A pokemon's gender|required|
|status|string|A pokemon's status|required|
|nickname|string|The pokemon's nickname|optional|

---

## Verify Login
Endpoint - login  
Method - PUT  
Response Type - [Trainer](objectmodel/trainer)  
Grant a ptaSessionAuth token

---

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|trainerName|string|Trainer's username|required|
|password|string|Trainer's password|required|
|gameId|string|The game id for the relevant game|required|

---

## Verify Logout
Endpoint - login  
Method - PUT  
Response Type - null  
Requires a ptaSessionAuth token in header

---

## Add Items
Endpoint - {trainerId}/addItems  
Method - PUT  
Response Type - [Trainer](objectmodel/trainer)  
Requires a ptaSessionAuth token in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|
|{itemName}|int|>0|at least one item|

---

## Remove Items
Endpoint - {trainerId}/addItems  
Method - PUT  
Response Type - [Trainer](objectmodel/trainer)  
Requires a ptaSessionAuth token in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|{itemName}|int|>0|at least one item|

---

## Delete Trainer
Endpoint - {trainerId}  
Method - DELETE  
Response Type - null  
Requires a ptaSessionAuth token in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|

---
