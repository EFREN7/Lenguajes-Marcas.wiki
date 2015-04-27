'''
<?php 

//1- mysql -u root-p

$enlace = mysql_connect('localhost', 'bn_processwire', '0e64c26fb0');
if (!$enlace) {
    die('No pudo conectarse: ' . mysql_error());
}
echo 'Conectado satisfactoriamente';

//2- use employees

mysql_select_db('bitnami_processwire') or die ('No se pudo conectar satisfactoriamente');

//3- SELECT * FROM templates
$query = 'SELECT * FROM templates';
$result = mysql_query($query) or die ('Consulta fallida');

while($line = mysql_fetch_array($result)){
		echo '<br>'.$line['name'];
}

mysql_close($enlace);

//exit
 ?>
'''