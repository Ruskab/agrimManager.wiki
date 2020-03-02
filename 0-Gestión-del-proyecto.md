# Artefactos
Pieza de información que es producida o modificada por un proceso.

Ejemplos:
* [modelo de dominio](https://user-images.githubusercontent.com/16058725/54955150-cc95f800-4f4c-11e9-9973-8e7d40df9c1a.png)
* [Casos de uso](https://user-images.githubusercontent.com/16058725/54843577-fe9d2500-4cd4-11e9-90c5-cf276b8abe64.png)
* [Diseño de la aplicación](https://user-images.githubusercontent.com/16058725/54881954-96c21800-4e55-11e9-93c9-259cd60353eb.png)
* [Diseño de la base de datos](https://user-images.githubusercontent.com/16058725/48664196-4ac42880-ea9b-11e8-860c-1c8610d95c49.png)
* [Diagrama de Integración continua y despliegue continuo](https://user-images.githubusercontent.com/16058725/55355842-b39bc280-54c9-11e9-8973-101f3d87758b.png)

# Roles
Define las responsabilidades y el comportamiento de un individuo o conjunto de individuos

* Developer
* DevOps
* Arquitecto
* Analista de requisitos

# Actividades / Issues
Una unidad de trabajo que puede ser realizada por un rol individual y que produce un resultado en el contexto del proyecto.

## Disciplina de analisis
* [Actividades](https://github.com/Ruskab/agrimManager/projects/1?card_filter_query=label%3Aanalisis)

## Disciplina de requisitos
* [Actividades](https://github.com/Ruskab/agrimManager/projects/1?card_filter_query=label%3Arequirements)

## Disciplina de diseño
* [Actividades](https://github.com/Ruskab/agrimManager/projects/1?card_filter_query=label%3Adesign)

## Disciplina de Implementación
* [Actividades/Issues](https://github.com/Ruskab/agrimManager/projects/1?card_filter_query=label%3Aissue)
* [Actividedes de configuracion/Sistemas](https://github.com/Ruskab/agrimManager/projects/1?card_filter_query=label%3Aconfig)


Ejemplos:
* [Implementar Authentificación para la API](https://github.com/Ruskab/agrimManager/issues/81)
* [Configuracion: integrar con Selenium para tests](https://github.com/Ruskab/agrimManager/issues/71)
* [requisitos: gestión de registro de usuarios](https://github.com/Ruskab/agrimManager/issues/63)
* [Analisis: gestion de registro de usuarios](https://github.com/Ruskab/agrimManager/issues/64)
* [Diseño : gestión de registro de usuarios](https://github.com/Ruskab/agrimManager/issues/65)
* [Implementación : login de usuarios](https://github.com/Ruskab/agrimManager/issues/66)

# Tablero kanban
Para organizar el trabajo se usa un [tablero kanban](https://github.com/Ruskab/agrimManager/projects/1) con tres columnas. Que representan el flujo que siguie cada actividad / issue que se realiza para este proyecto

## To do 
Aqui se encuentran tanto las anotaciones iniciales sobre ideas para realizar en el proyecto, como actividades identificadas y etiquetadas. En el momento en el que una actividad/issue se pone en desarrollo se mueve hacia la columna In progress.


## In Progress
En esta columna se encuentran las actividades que en ese momento estan siendo implementadas. Siempre van asignadas a un alguien y vienen etiquetadas segun el tipo de issue que se trata. Cuando se completa la implementación la actividad se pasa a la columna de Done. 
 
## Done
Contiene las actividades ya implementadas y una vez que se termine una issue esta pasa a estado de "Closed" 

![image](https://user-images.githubusercontent.com/16058725/74554088-04d56900-4f59-11ea-903c-aa521dc6aa8c.png)


## Github labels
Las labels de github se usan para clasificar el trabajo.

* **issue** Representan nuevas funcionalidades del software desarollado, 

* **config** para referiste a gestion de las dependencias, configuraciones necesarias para que la aplicación y el entorno
* **refactor** representan las actividades llevadas a cabo para mejorar la calidad del codigo
* **hotfix** identifican los tareas que solucionan errores ocurridos en una versión de la aplicación ya despliegada. funcione correctamete. 

![image](https://user-images.githubusercontent.com/16058725/74554288-744b5880-4f59-11ea-8c88-d853691bc010.png)

