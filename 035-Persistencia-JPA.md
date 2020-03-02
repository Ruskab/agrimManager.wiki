# Persistencia 
## JPA Clases entidad v1
![Clases de entidad](https://user-images.githubusercontent.com/16058725/51445736-d57a0b80-1d08-11e9-99a3-a16311319cd7.png)

## Decisiones sobre el diseño 

# Conceptos de JPA

![image](https://user-images.githubusercontent.com/16058725/57178497-2b665f80-6e71-11e9-9bfd-2ef11d2a3771.png)

**Persistance.xml**
Este fichero ubicado en la carpeta `META-iNF` se encarga de conectarnos con la base de datos, y definir un conjunto de propiedades que tendrá esa conexión, y entidades que vamos a gestionar.

**Entity Manager Factory**
Es único y con el gestionamos las entidades. Si gestionasemos varias bases de datos habría que definir un `PersistanceUnit`para tener varios `EntityManagerFactory`

**Entity Manager**
Mediante el entityManagerFactory se instancia un objeto EntityManager que se encarga de gestionar un conjunto de entidades y objetos. Mediante el EntityManager se podra realzar las operaciones CRUD para estas entidades. También mediante el EntityManager se establece conexión con la base de datos y se crean transacciones.

**Entity**
Son las clases java que mappean las diferentes tablas o vistas de la base de datos.

