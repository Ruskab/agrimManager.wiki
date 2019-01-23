# Api services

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
#### Parámetros del cuerpo
#### Respuesta
- 200 OK 
- 404 NOT_FOUND
--- 

