# Api services

## Flujo de datos (modificar)
![image](https://user-images.githubusercontent.com/16058725/66719414-b15adf00-edef-11e9-8507-85613a8d57ec.png)
[link diapo](https://drive.google.com/open?id=1q439feFtlE4i-LvgIfHqh_NyZcd1gBo3&disco=AAAADki0fKY)

1. [Clients](../wiki/Api-services#clients)
2. [Vehicles](../wiki/Api-services#vehicles)
3. [Interventions](../wiki/Api-services#Interventions)
3. [Mechanics](../wiki/Api-services#Mechanics)


## Clients

### POST /clients
#### Parámetros del cuerpo
- `nombreCompleto`: String (**requerido**)
- `horasNevera`: int
#### Respuesta
- 200 OK 
  - `id`: String
- 403 BAD_REQUEST
---

### GET /clients
#### Parámetros del cuerpo
#### Respuesta
- 200 OK 
- 403 BAD_REQUEST
- 404 NOT_FOUND
---

### GET /clients/{id}
#### Respuesta
- 200 OK
- 403 BAD_REQUEST 
- 404 NOT_FOUND
--- 

### GET /clients/{id}/vehicles
#### Respuesta
- 200 OK 
- 403 BAD_REQUEST
- 404 NOT_FOUND
--- 
 
### PUT /clients/{id}
#### Parámetros del cuerpo
- `nombreCompleto`: String (**requerido**)
- `horasNevera`: int
#### Respuesta
- 200 OK 
- 403 BAD_REQUEST
- 404 NOT_FOUND
--- 

### DELETE /clients/{id}
#### Respuesta
- 200 OK 
- 404 NOT_FOUND
--- 

## Vehicles
### POST /vehicles
#### Parámetros del cuerpo
- `registrationPlate`: String (**requerido**)
- `clientId`: int (**requerido**)
- `brand`: String
- `KMS`: String
- `BodyOnFrame`: String
- `lastRevisionDate`: String
- `ItvDate`: String
- `nextItvDate`: String
- `airFilterReference`: String
- `oilFilterReference`: String
- `fuelFilter`: String
- `motorOil`: String


#### Respuesta
- 200 OK 
  - `id`: String
- 403 BAD_REQUEST
---

### GET /vehicles
#### Parámetros del cuerpo
#### Respuesta
- 200 OK 
- 403 BAD_REQUEST
- 404 NOT_FOUND
---

### DELETE /vehicles/{id}
#### Respuesta
- 200 OK 
- 404 NOT_FOUND
--- 

## Interventions
### POST /Interventions
#### Parámetros del cuerpo
- `title`: String (**requerido**)
- `State`: String
- `vehicleId`: int
- `workId`: int
#### Respuesta
- 200 OK 
  - `id`: String
- 403 BAD_REQUEST
---

### GET /Interventions
#### Parámetros del cuerpo
- `vehicleId`: int
- `mechanicId`: int
#### Respuesta
- 200 OK 
- 403 BAD_REQUEST
- 404 NOT_FOUND
---

### DELETE /interventions/{id}
#### Respuesta
- 200 OK 
- 404 NOT_FOUND
--- 

### PATCH /Interventions/{id}/reparating-pack
#### Parámetros del cuerpo
- `reparating-pack`: String 
#### Respuesta
- 200 OK 
- 403 BAD_REQUEST
- 404 NOT_FOUND
---

## Mechanics
### POST /Mechanics
#### Parámetros del cuerpo
- `name`: String (**requerido**)
- `password`: String
#### Respuesta
- 200 OK 
  - `id`: String
- 403 BAD_REQUEST
---

### POST /Mechanics/{id}/Interventions
#### Parámetros del cuerpo
- `title`: String 
- `state`: String (**requerido**)
- `vehicleId`: String 
- `startPeriod`: String
- `endPeriod`: String  
- `workId`: String 
#### Respuesta
- 200 OK 
  - `id`: String
- 403 BAD_REQUEST
---

