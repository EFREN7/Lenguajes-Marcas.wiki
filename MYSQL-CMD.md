**COMANDOS**  
  
Importar una base de datos.  
**mysql -u root -p -t < employees.sql**   
  
Acceder desde un terminal como root a mysql.  
**mysql -u root -p**   
  
Mirar las bases de datos que tenemos.  
**SHOW DATABASES**   
  
Utilizar esa base de datos.  
**USE** _mitabla_   
  
Mostrar las tablas de la base de datos.  
**SHOW TABLES**   
  
Mostrar la tabla.  
**SHOW FIELDS FROM** _mitabla_   
  
Mostrar los datos de los empleados.  
**SELECT * FROM** _mitabla_   
  
contar el numero de empleados.  
**SELECT COUNT(*) FROM** _mitabla_  
  
Mostrar los 10 primeros registros de la tabla.  
**SELECT * FROM** _mitabla_ **LIMIT 10**   
  
Ordenar alfabéticamente a un numero de personas dado.  
**SELECT * FROM** _mitabla_ **ORDER BY** _micampo_ **LIMIT 10**  
   
Sirve para ordenar alfabéticamente a un numero de personas dado ascendentemente A-Z.  
**SELECT * FROM** _mitabla_ **ORDER BY** _micampo_ **ASC LIMIT 10**   
  
Ordenar alfabéticamente a un numero de personas dado descendetemente Z-A.  
**SELECT * FROM** _mitabla_ **ORDER BY** _micampo_ **DESC LIMIT 10**   
  
Ordenar alfabéticamente a un numero de personas dado empezando despues de la 5a persona.  
**SELECT * FROM** _mitabla_ **ORDER BY** _micampo_ **LIMIT 10 OFFSET 5**  
    
Te da el campo con mayor valor de una tabla.  
**SELECT MAX** (_micampo_) **FROM** _mitabla_  
  
Te da el campo con menos valor de una tabla.  
**SELECT MIN** (_micampo_) **FROM** _mitabla_  
  
Saca todos los valores distintos del campo de una tabla.   
**SELECT DISTINCT** (_micampo_) **FROM** _mitabla_

Muestra los 10 primeros valores de todos los campos de la tabla.  
**SELECT * FROM** _mitabla_ **LIMIT 10**  

Muestra los 10 primeros valores de los campos especificados de una tabla.  
**SELECT** _micampo_ **FROM** _mitabla_ LIMIT 10  
  
Es la suma de campos numericos especificados.  
**SELECT SUM** (_micampo_) **FROM** _mitabla_  

Muestra los resultados de una tabla y campo que cumplan determinado requisito.  
SELECT * FROM _mitabla_ WHERE _micampo_ ='Nombre'  

Consultas complejas con la clausula where, muesta los 10 primeros valores que cumplas las condiciones que hemos introducido.(Siempre que se introduzca el valor OR ponerlo entre parentesis).  
**SELECT** _micampo_, _micampo_ **FROM** _mitabla_ **WHERE** _micampo_='REQUSITO' **OR** _micampo_='REQUISITO_ **LIMIT 10**  

**OPERADORES PARA CONSULTAS**  
Tiene que cumplir ambas condiciones.  
**AND**  

Tiene que cumplir una de las condiciones.  
**OR**  

Menor que el otro valor.  
**<**  

Mayor que el otro valor.    
**>**  

Menos o igual que el otro valor.    
**<=**  

Mayor o igual que el otro valor.  
**>=**  

Distinto  
**<>**  

No igual  
**i=**  

Valor nulo  
**IS NULL**  

Valor no nulo  
**IS NOT NULL**  

Introducir un dato en la base de datos (hay que introducirlos en el mismo orden de entrada de datos).  
**INSERT INTO** _mitabla_ (first_name, last_name, gender, hire_date, birth_date) VALUES('Efren','Moreno','M',2015-02-26',1993-11-20);  

Cambiar datos en la tabla.  
**UPTADE** _mitabla_ **SET** _micampo_='2015-02-26', _micampo_'1993-11-20' **WHERE** _micampo_='Nombre' 

Eliminar datos de la tabla  
**DELETE FROM** _mitabla_ **WHERE** _micampo_='DATO'   