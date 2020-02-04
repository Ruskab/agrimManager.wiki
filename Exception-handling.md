# Excepciones
[Poner mi diagrama de excepciones]

![image](https://user-images.githubusercontent.com/16058725/73779239-ba036680-478c-11ea-8056-f5cf844c9cb5.png)

![image](https://user-images.githubusercontent.com/16058725/73779311-d7383500-478c-11ea-8532-7951d0683381.png)

# Exception handling


# Excepciones de la API
Se han implementado `ExceptionMappers` que gestionan el formato en el que se envian las excepciones producidas al cliente de la API, cuando se produce una excepción producida por una petición a la API, esta es capturada por uno de estos `ExceptionMappers` como por ejemplo `BadRequestExceptionMapper`. Este Mapper se encarga de crear generar una respuesta de la API con el mensaje que queremos que vea el cliente el cliente de la API junto de un estado de la peticion.

