- **CREATE DATABASE foo;** (Sirve para crear una nueva base de datos, el valor foo es el nombre de la tabla).

- **USE foo;**( Se le indica en los comando que base de datos se desea utilizar).

- **CREATE TABLE foo (a INT, b TEXT);** (Indicamos que queremos crear una tabla en la base de datos foo siendo la columna a de valores númericos y la columna b valores tipo texto).

- **INSERT INTO foo VALUES(1,'foo');** (Sirve para insertar en la tabla foo valores, el primer valor seria para la columna a y el segundo valor para la columna b).

- **SELECT * FROM foo;** (Sirve para seleccionar los valores que se encuentran dentro de la tabla foo).
```mysql
- **DROP TABLE IF EXISTS test;**( Sirve para destruir la tabla test si ya existe, luego creamos otra tabla llamada test en el lugar de la anterior).
   **CREATE TABLE test( ** 
    **  id INTEGER,  **
     ** name VARCHAR(255),  **
    **  address VARCHAR(255),  **
    **  city VARCHAR(255),  **
     ** state CHAR(2),  **
    **  zip CHAR(10)  **
);

- **DESCRIBE test;** (Muestra lo que hay en la tabla test).
- *SHOW TABLE STATUS;** (Muestra los datos de interés de la tabla).
- **SHOW TABLE STATUS LIKE 'test';** (Muestra los datos de interés de la tabla).
```