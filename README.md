# Taller-Grupal-CSV
Taller2B

**Integrantes:**

Alejandro Correa

Andrea Criollo

Javier D. Jesus Montaño

David Piedra

Rodrigo Seraquive


1. Genere el archivo CSV para los siguientes datos de estudiantes:

   nombre,edad,calificacion,genero
   
   Andrés,10,20,M
   
   Ana,11,19,F
   
   Luis,9,18,M
   
   Cecilia,9,18,F
   
   Katy,11,15,F
   
   Jorge,8,17,M
   
   Rosario,11,18,F
   
   Nieves,10,20,F
   
   Pablo,9,19,M
   
   Daniel,10,20,M

   El csv fue generado para poder trabajar con Scala

   Figura 1

   <img width="1441" height="925" alt="image" src="https://github.com/user-attachments/assets/b57c0470-f86c-4b5d-a69a-59ce20232a6a" />

2. Genere la tabla en MYSQL para esta información

   Figura 2

   <img width="1291" height="850" alt="image" src="https://github.com/user-attachments/assets/73aa23f1-59fd-4671-9b9a-2df3e4edc412" />

   Mediante la herramienta MySQL Workbench se procedio a generar la tabla **estudiante** con los respectivos atributos definiendo la clave primaria con su respectivo dominio para cada uno.

   ```sql
   sql
   CREATE DATABASE IF NOT EXISTS taller_estudiantes;
   USE taller_estudiantes;

   CREATE TABLE IF NOT EXISTS estudiantes (
       id INT AUTO_INCREMENT PRIMARY KEY,
       nombre VARCHAR(50) NOT NULL,
       edad INT NOT NULL,
       calificacion DECIMAL(5,2) NOT NULL,
       genero CHAR(1) NOT NULL,
       fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```

3. Elabore un programa que inyecte los datos del archivo CSV a la base de datos

   Para la resolución de este ejercicio primero creamos nuestra **case class** la cual me permitira definir los atributos en base a nuestro csv, los cuales estarán definidos de acuerdo a su respectivo tipo de dato.

   Figura 3

   <img width="1427" height="950" alt="image" src="https://github.com/user-attachments/assets/e21a7cbb-2c01-4a4a-8ce8-8135d5325fb1" />

   ```codigo
   package semana12.basedatos

   case class Estudiante(
                      nombre: String,
                      edad: Int,
                      calificacion: Double,
                      genero: Char
                      )
   ```

  

   













