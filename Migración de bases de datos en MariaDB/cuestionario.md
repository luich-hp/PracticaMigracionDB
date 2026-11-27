# CUESTIONARIO 
---
## ¿Por qué se hace un respaldo antes de migrar?
para evitar perder datos o alguna imformacion se corrompa
## ¿Para qué sirve la opción --single-transaction?
se utiliza para un respaldo de una base de datos sin bloquear las tablas que utilicen el motor innodb
## ¿Qué diferencia hay entre exportar con y sin --databases?
si la exportamos con el --database podria tomar en cuenta la base original y si no lo colocamos no tendremos problemas en que perdamos datos
## ¿Qué dos pruebas permiten confirmar que los datos migraron sin pérdidas?
comparando los conteos de datos, los checksum y verificando que contengan la misma estructura de tablas
## Si el destino estuviera en otro servidor, ¿qué paso adicional sería necesario?s
se tendria que copiar el archivi .sql y importarlo 