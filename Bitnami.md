User Commands

** Los comandos de agregación **
**aggregate:**	Realiza tareas de agregación, como grupo, utilizando el marco de agregación.
**count:**	Cuenta el número de documentos en una colección.
**distinct:**	Muestra los valores distintos encontrados para una clave especificada en una colección.
**group:**	Grupos documentos en una colección por la clave especificada y realiza la agregación simple.
**mapReduce:**	Realiza mapas a reducir la agregación de grandes conjuntos de datos.

**Comandos Geoespaciales**
**geoNear**	Realiza una consulta geoespacial que devuelve los documentos más próximos a un punto dado.
**geoSearch**	Realiza una búsqueda geoespacial que utiliza la funcionalidad índice pajar de MongoDB.
**geoWalk**	Un comando interno para apoyar consultas geoespaciales.

** Consulta y escribir comandos de operación **
**delete**	Elimina uno o más documentos.
**eval**	Ejecuta una función JavaScript en el servidor de base de datos.
**findAndModify**	Devoluciones y modifica un documento único.
**getLastError**	Devuelve el estado de éxito de la última operación.
**getPrevError**	Devuelve el documento que contiene el estado de todos los errores desde el último comando resetError.
**insert**	Inserta uno o más documentos.
**parallelCollectionScan**	Permite a las aplicaciones utilizar múltiples cursores paralelos al leer documentos de una colección.
**resetError**	Restablece el último estado de error.
**text**	Realiza una búsqueda de texto.
**update**	Actualiza uno o más documentos.

** Consulta, Plan de comandos de caché **
**planCacheClearFilters**	Borra filtro (s) de índice para una colección.
**planCacheClear**	Elimina plan de consulta en caché (s) para una colección.
**planCacheListFilters**	Enumera los filtros de índice para una colección.
**planCacheListPlans**	Muestra los planes de consulta en caché para la forma de consulta especificada.
**planCacheListQueryShapes**	Muestra las formas de consulta para que almacenan en caché existen planes de consulta.
**planCacheSetFilter**	Establece un filtro de índice para una colección.

** Los comandos de autenticación **
**authSchemaUpgrade**	Apoya el proceso de actualización de datos de usuario entre la versión 2.4 y 2.6.
**authenticate**	Inicia una sesión autenticada utilizando un nombre de usuario y contraseña.
**copydbgetnonce**	Este es un comando interno para generar una contraseña de un solo uso con el comando copydb.
**getnonce**	Este es un comando interno para generar una contraseña de un solo para la autenticación.
**logout**	Finaliza la sesión actual autenticado.

**User Management Commands**
*Role Management Commands**
**createRole**	Crea un papel y especifica sus privilegios.
**dropAllRolesFromDatabase**	Elimina todas las funciones definidas por el usuario de una base de datos.
**dropRole**	Elimina el papel definido por el usuario.
**grantPrivilegesToRole**	Asigna privilegios a una función definida por el usuario.
**grantRolesToRole**	Especifica los roles de la que un papel definido por el usuario hereda privilegios.
**invalidateUserCache**	Vacía la caché en memoria de información de los usuarios, incluidas las credenciales y roles.
**revokePrivilegesFromRole**	Elimina los privilegios especificados de un papel definido por el usuario.
**revokeRolesFromRole**	Elimina los roles heredados especificados de una función definida por el usuario.
**rolesInfo**	Devuelve información para la función o funciones especificado.
**updateRole**	Actualiza un papel definido por el usuario.

**Replication Commands**
**applyOps**	Comando interno que aplica entradas oplog al conjunto de datos actual.
**getoptime**	Comando interno para la replicación de apoyo, devuelve el optime.
**isMaster**	Muestra información sobre el papel de este miembro del conjunto de réplicas, incluyendo si es el maestro.
**replSetFreeze**	Evita que el miembro actual de la búsqueda de la elección como principal por un período de tiempo.
**replSetGetStatus**	Devuelve un documento que informa sobre el estado del conjunto de réplicas.
**replSetInitiate**	Inicializa un nuevo conjunto de réplicas.
**replSetMaintenance**	Activa o desactiva el modo de mantenimiento, lo que pone un nodo secundario en un estado recuperando.
**replSetReconfig**	Se aplica una nueva configuración a un conjunto de réplicas existentes.
**replSetStepDown**	Fuerza la corriente primaria a renunciar y convertirse en una secundaria, forzando una elección.
**replSetSyncFrom**	Explícitamente anular la lógica predeterminada para la selección de un miembro de replicar desde.
**resync**	Fuerza la mongod volver a sincronizar desde el maestro. Sólo para la replicación maestro-esclavo.

** Comandos sharding **
**addShard**	Añade un fragmento de un cluster fragmentadas.
**checkShardingIndex**	Comando interno que valida índice en clave fragmento.
**cleanupOrphaned**	Elimina los datos huérfanos con valores de clave de fragmentos fuera de los rangos de los trozos de propiedad de un fragmento.
**enableSharding**	Permite sharding en una base de datos específica.
**flushRouterConfig**	Obliga a una actualización de los metadatos de racimo en caché por un mongos.Forces una actualización de la caché de metadatos de racimo por un mongo.
**getShardMap**	Comando interno que informa sobre el estado de un grupo fragmentadas.
**getShardVersion**	Comando interno que devuelve la versión del servidor de configuración.
**isdbgrid**	Verifica que un proceso es un mongo.
**listShards**	Devuelve una lista de fragmentos configurados.
**medianKey**	Obsoleto comando interno. Ver splitVector.
**mergeChunks**	Proporciona la capacidad de combinar trozos en un solo fragmento.
**moveChunk**	Comando interno que migra trozos entre fragmentos.
**movePrimary**	Reasigna el fragmento primario al extraer un fragmento de un clúster fragmentadas.
**removeShard**Inicia el proceso de eliminación de un fragmento de un clúster fragmentadas.
**setShardVersion**	Comando interno que establece la versión del servidor de configuración.
**shardCollection**	Habilita la funcionalidad sharding para una colección, lo que permite que la colección sea   fragmentada.
**shardingState**	Informes de si el mongod Es Un Miembro de fragmentadas grupo de la ONU.
**splitChunk**	Internal command to split chunk. Instead use the methods sh.splitFind() and sh.splitAt().
**splitVector**	Internal command that determines split points.
**split**	Creates a new chunk.
**unsetSharding**	Internal command that affects connections between instances in a MongoDB deployment.

