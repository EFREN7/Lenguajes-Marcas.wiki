```bash
# versión
$ mongod --version
# arrancar mongo
$ mongo
# cambia el puntero (>).
> 
# listar comandos de mongo
> help           #[help | db.help | db.help()] (entre corchete se encuentran diferentes opciones).
# mostrar bases de datos
>show dbs
# crear base de datos una vez introducimos algún dato
> use MiDB
# introducir datos en la colección de la base de datos
> db.amigos.insert({nombre:"Juan", telefono: "123456789"; direccion: "Rue del Percebe, 13"})
# NOTA: si nos da algún fallo del tipo writeResult({
          "writeError" : {
                   "code": 13,
                   "errmsg" : "not authorized on MiDB"
# borrar datos
> db.amigos.remove({nombre:"Efren"})
# cambiar datos
> db.amigos.update({nombre:"Efren"} , {nombre: "Don Jose"})
# para añadir más datos
db.amigos.update({nombre: "Don Jose"} , {$set:{apellido:"Perez"}})
# borrar base de datos
> db.dropDatabase()
```