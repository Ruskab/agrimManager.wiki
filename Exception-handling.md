# Exception handling

# Excepciones de la API
Se han implementado `ExceptionMappers` que gestionan el formato en el que se envian las excepciones producidas al cliente de la API, cuando se produce una excepción producida por una petición a la API, esta es capturada por uno de estos `ExceptionMappers` como por ejemplo `BadRequestExceptionMapper`. Este Mapper se encarga de crear generar una respuesta de la API con el mensaje que queremos que vea el cliente el cliente de la API junto de un estado de la peticion.