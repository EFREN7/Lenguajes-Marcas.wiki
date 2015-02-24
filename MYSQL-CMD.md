**COMANDOS**
acceder desde un terminal como root a mysql.  
**mysql -u root -p**   
mirar las bases de datos que tenemos.  
**SHOW DATABASES**   
utilizar esa base de datos.  
**USE** _mitabla_   
mostrar las tablas de la base de datos.  
**SHOW TABLES**   
mostrar la tabla.  
**SHOW FIELDS FROM** _mitabla_   
mostrar los datos de los empleados.  
**SELECT * FROM employees**   
contar el numero de empleados.  
**SELECT COUNT(*) FROM employees**   
mostrar los 10 primeros registros de la tabla.  
**SELECT * FROM employees LIMIT 10**   
ordenar alfabéticamente a un numero de personas dado.  
**SELECT * FROM employees ORDER BY first_name LIMIT 10**   
sirve para ordenar alfabéticamente a un numero de personas dado ascendentemente A-Z.  
**SELECT * FROM employees ORDER BY first_name ASC LIMIT 10**   
ordenar alfabéticamente a un numero de personas dado descendetemente Z-A.  
**SELECT * FROM employees ORDER BY first_name DESC LIMIT 10**   
ordenar alfabéticamente a un numero de personas dado empezando despues de la 5a persona.  
**SELECT * FROM employees ORDER BY first_name LIMIT 10 OFSET 5**   
importar una base de datos.  
**mysql .u root -p -t <employees.sql**   
