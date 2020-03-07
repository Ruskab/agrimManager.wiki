# Requisitos
## 1 Encontrar actores y casos de uso
### Entradas
#### Modelo de dominio
* [modelo de dominio](https://github.com/Ruskab/agrimManager/wiki/00-Modelado-del-dominio)
#### Lista de características
* Ecosistema Java EE
* Aplicación web
#### Requisitos no funcionales
* Pocos clicks
* fácil de usar
* Usable desde Ordenador y aplicación móvil
### Salidas
* [Modelo de casos de uso](https://docs.google.com/spreadsheets/d/1oV5wnmogPT0Dl2e4vmq_Z2tCWg-E7myujubSwzxhTO0/edit?usp=sharing)

#### Actores
* Mecánico
* Administrador
* Tiempo
* Developer

#### Glosario de términos
* Intervention
* Repairing Pack
* Caffe


#### Casos de uso
Especificación de secuencias de **interacciones** incluyendo **variaciones**, que el sistema puede realizar y que dan un resultado observable de interes a un actor particular.

##### Gestión de vehículos
![Casos de uso](https://user-images.githubusercontent.com/16058725/54843577-fe9d2500-4cd4-11e9-90c5-cf276b8abe64.png)

##### Developer
![image](https://user-images.githubusercontent.com/16058725/54883757-73a16380-4e69-11e9-9f22-ee08e4a16fa9.png)

#### Requisitos funcionales
1. Registrar usuarios al sistema
2. Consultar una ficha de vehículo existente.
3. Consultar listado de todas las fichas de vehículo existentes 
4. Filtrar por nombre de Cliente al consultar
5. Modificar información de fichas de vehículo existentes
6. Crear nueva ficha de vehículo
7. Eliminar ficha de vehículo

## 2 Priorizar casos de uso [Arquitecto]
* Se han priorizado los requisitos en función del riesgo, los mas prioritarios han sido los mas importantes para poder establecer una base de la arquitectura de la aplicación y aquellos que requirian de uso de tecnologias mas complejas, para ver como encajaba en el software final a desarrollar.

Los primeros requisitos priritarios han sido:
1. crear clientes en el sistema
2. leer cliente existente
3. actualizar informacion de un cliente
4. eliminar cliente

Basicamente el CRUD de la entidad cliente. Esto ha servido para poder establecer la arquitectura por capas de la aplicación, elegir la tecnologia utitilizada para persistencia (JPA hibernate) etc...

## 4 Detallar casos de uso

## 5 Prototipar interfaz de usuario [Diseñador de interfaz de usuario]
