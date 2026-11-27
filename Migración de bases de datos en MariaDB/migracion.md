# Instituto Tecnológico Nacional de México Tecnológico de Milpa Alta II 
# Alderete Morales Luis Ángel 241190079 
# ADMINISTRACION DE BASE DE DATOS 
# Migración de bases de datos en MariaDB
---
## Práctica 2: Migración de una base de datos en MariaDB
- ### Primero entraremos a mysql y crearemos una base nueva llamada biblioteca y asi mismo dos tablas, una de libros y una de autores

![alt text](image.png)

- ## posterior a eso insertamos informacion en cada tabla y crearemos una vista llamada v_libros_autor ayudandonos a mostrar informacion mas sencillamente

![imagen1](image-1.png)

colocando *SELECT * FROM v_libros_autor;* para que nos de la informacion de una forma mas practica

![alt text](image-2.png)


- ### Posterior a eso fuera de mariadb colocaremos el siguiente comando el cual nos ayudara a saber cuantos autores, libros y checksum para poder compararlos despues
````sql
mariadb -u root -p -e "
SELECT COUNT(*) AS autores FROM biblioteca.autores;
SELECT COUNT(*) AS libros FROM biblioteca.libros;
CHECKSUM TABLE biblioteca.autores, biblioteca.libros;"
````
![alt text](image-3.png)

- ### Seguido de eso lo que se hara es un respaldo para evitar perder datos (SIEMPRE RESPALDAR ANTES DE MIGRAR) con el comando *mariadb-dump -u root -p --databases biblioteca > respaldo_previo.sql* y comprobamos que se alla creado con el comando de *ls -lh respaldo_biblio.sql*

![alt text](image-4.png)

- ### Despues empezamos a exportar la base pero tenemos que quitar la opcion de --databases para evitar que no se cree ni use la base original y sea facil de exportar, para eso usamos el comando *mariadb-dump -u root -p --single-transaction --routines --triggers --events biblioteca > biblioteca_migracion.sql*

- ### Poserior a eso lo que se hace es crear una base de datos nueva donde se realizara la migracion de datos, para ello con el comando *mariadb -u root -p -e "create database bibioteca_new* y seguido de eso exportamos toda la base a la base nueva con el comando *mariadb -u root -p biblioteca_new < respaldo_biblio.sql*

![alt text](image-5.png)

- ### Despues de aver migrado los datos lo que se hara es comparar datos (autores, libros y checksum) mediante el siguiente comando con ello para poder comprar los datos que tenia la base antes de migrarla y vemos que siguen siendo igual
````sql
mariadb -u root -p -e "
SELECT COUNT(*) AS autores FROM biblioteca_nueva.autores;
SELECT COUNT(*) AS libros FROM biblioteca_nueva.libros;
CHECKSUM TABLE biblioteca_nueva.autores, biblioteca_nueva.libros;"
````

![alt text](image-6.png)

- ### Seguimos con las verificaciones la que sigue es ver si la vista que se creo sigue teniendo la misma salida que en la base pasada con el comando *mariadb -u root -p -e "SELECT * FROM biblioteca_nueva.v_libros_autor;"* en la cual vemos que sigue todo igual

![alt text](image-7.png)

- ### verificamos que las restricciones tambien se exportaran con el comando *mariadb -u root -p -e "INSERT INTO biblioteca_nueva.libros (titulo, anio, autor_id) VALUES ('Prueba', 2020, 999);"* en la cual como salida esperamos un error el cual fue

![alt text](image-8.png)

- ### Por ultimo verificamos que la estructura de la tabla siga igual con el comando *mariadb -u root -p -e "SHOW CREATE TABLE biblioteca_nueva.libros\G"*

![alt text](image-9.png)
## tabla de resultados

|Comprobación	|Origen	|Destino	|¿Coincide?|
|---------------|-------|-----------|----------|
|Filas en autores|	3   |	3       |      si  |
|Filas en libros |4	    | 4         |   si     |
|Checksum autores	|4192191419	|4192191419|si |
|Checksum libros	|1759993422|1759993422| si |
|Vista v_libros_autor funciona	|Sí	|	si| si |
|Clave foránea activa|	Sí		|  no |  si    |
------------------------------------------------

# CONCLUSION 
El exportar y importar son muy buenos mas para cuando se necesita cambiar de servisio o para cuando quieramos mover archivos de una base a otra base pero es muy importante hacer pasos  extras como el hacer un respaldo de la base para evitar perdidad de datos ala hora de hacer una exportacion o importacion a una base nueva 