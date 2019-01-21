# alta de clientes 
## Descripcion
Insertar un nuevo usuario proporcionando su nombre completo `nombreCompleto` y opcionalmente el numero de horas `horasNevera` pendientes de facturar

## API
### POST /clients
#### Parámetros del cuerpo
- `nombreCompleto`: String (**requerido**)
- `horasNevera`: int
#### Respuesta
- 200 OK 
  - `id`: String
- 403 BAD_REQUEST
---