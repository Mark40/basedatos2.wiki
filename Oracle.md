Nota de la clase anterior 
En oracle cuando no exita en la informacion de la entidad un primary key natural, deberas incluir uno auto generado por oracle 

Ejercicio: Generar una secuencia en oracle para que la enlacemos a la tabla pelicula y asi poder un primary key automatico 

Una secuencia en oracle un objeto de base de datos que sirve para enlazar una tabla a un primary key auto-incrementado

El siguiente paso es enlazar la recien creada secuencia con la tabla pelicula 

Nota: solamente se puede asociar una secuencia a una sola tabla

Para asociarla se necesita un nuevo objeto de base de datos, este objeto va a ser el que insertara el o los nuevos registros en la tabla pelicula: EN resumen JAMAS se usa un iser into . . . en oracle cuando tienen un primary key auto-generado



SQL INJECTION
ESTE ES EL HACKING MAS DIFICIL DE ERRADICAR  