Pasos para correr la aplicacion

Correr en la consola 
1- mvn clean install -DskipTests 
2- mvn package 

Abrir xampp y levantar la bbdd 
3- cd /opt/lampp/
4- sudo ./lampp start 
5- Abrir http://localhost/phpmyadmin/ para ver la bbdd

Correr la aplicacion en local
6- mvn spring-boot:run 

Vistas de emepleados y clientes
http://localhost:8080/#/api/employees
http://localhost:8080/#/api/customers
