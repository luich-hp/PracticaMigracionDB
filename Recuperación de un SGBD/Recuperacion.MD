# Instituto Tecnológico Nacional de México
# Tecnológico de Milpa Alta II

# Alderete Morales Luis Ángel 241190079

# ADMINISTRACION DE BASE DE DATOS
# PRACTICA Recuperación de un SGBD

---
# PARTE A
- ### Para realizar la practica primero se creo una carpeta  en la cual trabajaremos y posteriormente entraremos ala carpeta recien reada y abrieremos mariaDB 

![alt text](image.png)

- ### Una vez dentro de mysql lo que se hizo fue crear una nueva base llamada tienda, tambien creamos una tabla llamada cliente en la cual tendra 3 columnas nombre, id_cliente y correo y insertamos informacion en la tabla

![imagen1](image-1.png)

- ### Posterior a eso salimos de mysql y dentro de la carpeta de prac1 haremos el respaldo.
#### -Primero con *mariadb-dump -u root -p --databases tienda > tienda_backup.sql* crearemos un respaldo backup donde vendra la base de datos completa y guardandola en el nuevo archivo llamado tienda_backup.sql
#### -Una vez creado el respaldo con ls -lh tienda_backup.sql confirmaremos que se creo el respaldo

![imagen2](image-2.png)

- ### Una vez echo el respaldo vamos a simular un caso donde se borra la base de datos, primero entramos a mysql, con el *comando drop databases tienda* borraremos la base y posterior a eso con *SHOW DATABASES*  podremos ver las bases creadas y ahi nos daremos cuenta que la base de tienda fue borrada

![imagen 3](image-3.png)

- ### Para restaurar la base que se borro anteirormente.
#### -primero con el comando *mariadb -u root -p < tienda_backup.sql* para poder restaurarla
#### -Para poder verificar que nuestra base se restauro de forma correcta usamos el comando *mysql -u root -p -e "SELECT * FROM tienda.cliente;"* el cual nos dara la imformacion de la tabla de cliente donde vemos que si fue correctamente restaurada a el mostar los datos de los clientes

![alt text](image-5.png)
---
# PARTE B

## En esta parte lo que se hara es realizar un respaldo en binlog el cual registra todos los cambios y nos permite recuperarlos

- ### Primero lo que se realizo fue con el comando *sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf* el cual nos dejara acceder ala configuracion de mariadb

![alt text](image-6.png)

### -Una vez dentro de de la configuracion debajo de mariadb colocaremos *log_bin = /var/lib/mysql/mariadb-bin server_id = 1* y guardaremos los cambios y saldremos

![alt text](image-4.png)

- ### Posteriormente vamos a reiniciar mariadb con *sudo systemctl restart mariadb* y verificamos con *mariadb -u root -p -e "SHOW VARIABLES LIKE 'LOG_BIN';* mostrandonos el valor de log_bin el cual nos indica simlos registros binarios estan habilitados en este casi dice **ON**

![alt text](image-7.png)

- ### Seguido de ver los cambios lo que haremos es un respaldo que guarde la posicion del blinlog.
### -Con el comando *mariadb-dump -u root -p --databases tienda --flush-logs --master-data=2 > tienda_pitr.sql* nos creara un respaldo avanzado de la base el cual nos podra ayudar a realizar una recuperacion en un momento exacto
### -Con el comando *grep "CHANGE MASTER" tienda.pitr.sql* el cual nos dara la imformacion sobre el archivo y la posicion del bin_log

![imagen8](image-8.png)

- ### Seguido de eso volveremos a entrar a mysql donde lo que vamos a hacer es entrar ala base de tienda y dentro de ella vamos a insertar dos nuevos datos y a el hacer un count(*) veremos que de estar en 5 paso a 7, por ultimo con select now() nos devolvera la hora y fecha actuales

![alt text](image-10.png)

- ### Simulamos un problema el cual fue la eliminacin de la tabla de cliente y a el volver a colocar *SELECT COUNT() FROM CLIENTE* nos dara como salida 0 verificando que se borraron los datos

![imagen11](image-11.png)

- ### Para realizar el respaldo:
### -primero con el comando *mariadb -u root -p < Tienda_pitr.sql* nos ayudara a restaurar los datos de la base
### - seguido de eso ya tendremos los 5 datos que teniamos a ek inicio pero aun faltan los dos ultimos, con el comando *sudo mariadb-binlog --start-position=385 --stop-datetime="2026-11-26 16:45:37" /var/lib/mariadb/mysql-bin.000029 | mariadb -u root -p* para poder restaurar los dos ultimos datos
### -Por ultimo con *mariadb -u root -p -e "SELECT * FROM tienda.cliente;"* entraremos a mysql para hacer la lectura de datos de la tabla de cliente y regresandonos los 7 datos 

![alt text](image-13.png)


# CONCLUSION 
## los respaldos de bases soy muy buenos mas cuando quieres ir haciendo un guardado de tus bases una vez realices cambios para evitar perder esos datos, el binlog es muy bueno siempre y cuando sepas usarlo ya que si no sabes colocar la imformacion antes de realizar el respado de datos perdidos en un momento exacto es posible que se puedan perder pero si sabes el uso entonces es muy bueno asi evitarias estar haciendo un respaldo cada que entres y salgas de tu base de datos ya que si necesitas algun dato perdido podemos buscarlo por su fecha y hora para restaurarlo