*Resource - api/v1/pokemon*  
[Back to Endpoints](endpoints)
- [Find Pokemon By Id](#find-pokemon-by-id)
- [Trade Pokemon](#trade-pokemon)
- [Evolve Pokemon](#evolve-pokemon)
- [Caught Pokemon](#caught-pokemon)
- [Saw Pokemon](#saw-pokemon)
- [Delete Pokemon by Id](#delete-pokemon-by-id)

---

## Find Pokemon By Id
Endpoint - {pokemonId}  
Method - GET  
Response Type - [Pokemon](objectmodel/pokemon)

---

## Trade Pokemon
Endpoint - trade  
Method - PUT  
Response Type - { leftPokemon: [Pokemon](objectmodel/pokemon), rightPokemon: [Pokemon](objectmodel/pokemon) }  
Requires both tokens in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|
|leftPokemonId|string|A pokemonId|required|
|rightPokemonId|string|A pokemonId|required|

---

## Evolve Pokemon
Endpoint - {pokemonId}/evolve  
Method - PUT  
Response Type - [Pokemon](objectmodel/pokemon)  
Requires both tokens in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|trainerId|string|Trainer Id|required|
|nextForm|string|Evolution species name|required|

---

## Caught Pokemon
Endpoint - {trainerId}/caught  
Method - PUT  
Response Type - null  
Requires both tokens in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|
|dexNo|int|The pokemon's dex number|required|

---

## Saw Pokemon
Endpoint - {trainerId}/saw  
Method - PUT  
Response Type - null  
Requires both tokens in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|
|dexNo|int|The pokemon's dex number|required|

---

## Delete Pokemon by Id
Endpoint - {pokemonId}  
Method - DELETE  
Response Type - null  
Requires a ptaSessionAuth token in header

|Parameter|Type|Expected Value|Required|
|---------|----|--------------|--------|
|gameMasterId|string|GameMaster's id|required|

---
