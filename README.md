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

   Figura 2

   <img width="1291" height="850" alt="image" src="https://github.com/user-attachments/assets/73aa23f1-59fd-4671-9b9a-2df3e4edc412" />

   De manera opcional mediante la herramienta MySQL Workbench se procedio a generar la tabla **estudiante** con los respectivos atributos definiendo la clave primaria con su respectivo dominio para cada uno.

   ```sql
   CREATE TABLE IF NOT EXISTS estudiantes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    edad INT NOT NULL,
    calificacion DECIMAL(5,2) NOT NULL,
    genero CHAR(1) NOT NULL,
    fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```

   Ahora verificamos la base de datos: Para comprobar que la base de datos fue creada correctamente, se ejecutó la siguiente instrucción:

   ```sql
   SHOW DATABASES;
   ```

   Esta consulta permite visualizar todas las bases de datos disponibles en el servidor MySQL.

   Verificamos que la tabla fue creada

   Una vez seleccionada la base de datos, se verificó la existencia de la tabla *estudiantes* mediante la siguiente instrucción:

   ```sql
   SHOW TABLES;
   ```
   
   Con esta consulta se confirma que la tabla fue creada correctamente dentro de la base de datos taller_estudiantes

   Ahora se realiza la Consulta de los registros almacenados

Finalmente, se ejecutó una consulta para visualizar todos los registros contenidos en la tabla *estudiantes*, verificando que la estructura y los datos sean correctos.

   ```sql
   SELECT * FROM estudiantes;
   ```

<img width="1021" height="438" alt="image" src="https://github.com/user-attachments/assets/b7fa6bfa-81a3-4a41-a579-bc94e60da882" /> 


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

   Esta estructura facilita el manejo de la información durante el proceso de lectura e inserción en la base de datos.

   Realizamos la conexión a la base de datos

Se configuró la conexión a la base de datos MySQL utilizando *JDBC*, especificando la URL, el usuario y la contraseña.

   ```codigo
   val url = "jdbc:mysql://localhost:3306/taller_estudiantes?useSSL=false&serverTimezone=UTC"
   val user = "root"
   val password = "PWDBest123#"
   ```

   En esta paso porcedemos a la Lectura del archivo CSV

El programa lee el archivo CSV línea por línea, omitiendo el encabezado, y convierte cada fila en un objeto de tipo Estudiante.

   ```codigo
   def leerCSV(ruta: String): List[Estudiante] = {
     val source = Source.fromFile(ruta)
     val estudiantes = source.getLines().toList.tail.map { linea =>
        val campos = linea.split(",")
        Estudiante(
         campos(0),
         campos(1).toInt,
         campos(2).toDouble,
         campos(3).charAt(0)
       )
     }
     source.close()
     estudiantes
   }
   ```

    Inserción de datos en MySQL

Los datos obtenidos del CSV son insertados en la tabla *estudiantes* utilizando PreparedStatement, lo cual permite una inserción segura y eficiente.

   ```codigo
   def insertarEstudiantes(estudiantes: List[Estudiante]): Unit = {
     val conn = DriverManager.getConnection(url, user, password)
     val sql = "INSERT INTO estudiantes (nombre, edad, calificacion, genero) VALUES (?, ?, ?, ?)"
     val ps = conn.prepareStatement(sql)

     estudiantes.foreach { e =>
       ps.setString(1, e.nombre)
       ps.setInt(2, e.edad)
       ps.setDouble(3, e.calificacion)
       ps.setString(4, e.genero.toString)
       ps.addBatch()
     }

     ps.executeBatch()
     ps.close()
     conn.close()
   }
   ```

Código completo

   ```codigo
   import java.sql.{Connection, DriverManager, PreparedStatement, ResultSet}
   import scala.io.Source
   import java.io.File

   object TallerEstudiantes {

     val url = "jdbc:mysql://localhost:3306/taller_estudiantes?useSSL=false&serverTimezone=UTC"
     val user = "root"
     val password = "PWDBest123#"

     val RUTA_CSV = "C:/ruta/al/archivo/estudiantes.csv"

  

     def main(args: Array[String]): Unit = {
       val estudiantes = leerCSV(RUTA_CSV)
       insertarEstudiantes(estudiantes)
       val todos = obtenerTodos()
       todos.foreach(println)
     }

     def leerCSV(ruta: String): List[Estudiante] = {
       val source = Source.fromFile(ruta)
       val estudiantes = source.getLines().toList.tail.map { linea =>
         val c = linea.split(",")
         Estudiante(c(0), c(1).toInt, c(2).toDouble, c(3).charAt(0))
       }
       source.close()
       estudiantes
     }

     def insertarEstudiantes(estudiantes: List[Estudiante]): Unit = {
       val conn = DriverManager.getConnection(url, user, password)
       val sql = "INSERT INTO estudiantes (nombre, edad, calificacion, genero) VALUES (?, ?, ?, ?)"
       val ps = conn.prepareStatement(sql)

     estudiantes.foreach { e =>
       ps.setString(1, e.nombre)
       ps.setInt(2, e.edad)
       ps.setDouble(3, e.calificacion)
       ps.setString(4, e.genero.toString)
       ps.addBatch()
     }

     ps.executeBatch()
     ps.close()
     conn.close()
   }

   def obtenerTodos(): List[Estudiante] = {
    val conn = DriverManager.getConnection(url, user, password)
    val stmt = conn.createStatement()
    val rs = stmt.executeQuery("SELECT nombre, edad, calificacion, genero FROM estudiantes")

     var lista = List[Estudiante]()
     while (rs.next()) {
       lista = Estudiante(
         rs.getString("nombre"),
         rs.getInt("edad"),
         rs.getDouble("calificacion"),
         rs.getString("genero").charAt(0)
       ) :: lista
     }

      rs.close()
      stmt.close()
      conn.close()
      lista.reverse
     }
   }
   ```

   Consulta y visualización de los datos

Finalmente, se realizó una consulta para verificar que los datos fueron almacenados correctamente en la base de datos.

   ```sql
   SELECT * FROM estudiantes;
   ```

   **Resultados obtenidos**

   Como resultado, se logró:

- Leer correctamente los datos desde un archivo CSV  
- Insertar los registros en MySQL  
- Verificar la persistencia de los datos  
- Visualizar correctamente la información almacenada

  **Conclusiones**

  El desarrollo de este taller permitió reforzar el uso de *Scala* para el manejo de archivos CSV y su integración con *MySQL*, aplicando conceptos fundamentales como:

- Estructuras de datos  
- Conexión a bases de datos  
- Inserción y consulta de información  
- Buenas prácticas en el manejo de datos  

Este proyecto demuestra una solución funcional y eficiente para la carga de datos desde archivos CSV hacia una base de datos relacional.



  

   













