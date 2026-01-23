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

   ```codigo
   

   import java.sql.{Connection, DriverManager, PreparedStatement, ResultSet}
   import scala.io.Source
   import java.io.File

   object CargarEstudianteCSV {

   // ============ CONFIGURACIÓN ============
   val url = "jdbc:mysql://localhost:3306/taller_estudiantes?useSSL=false&serverTimezone=UTC"
  val user = "root"
  val password = "1234javi"  // ← Pon tu password si tienes

  // ============ RUTA ABSOLUTA A TU CSV ============

  val RUTA_CSV = "src/main/resources/dataa/estudiantes.csv"

  case class Estudiante(
                         id: Option[Int],
                         nombre: String,
                         edad: Int,
                         calificacion: Double,
                         genero: String
                       )

  def main(args: Array[String]): Unit = {
    println("=" * 60)
    println("TALLER: CSV A MySQL EN SCALA (RUTA ABSOLUTA)")
    println("=" * 60)

    try {
      // Verificar que el archivo CSV existe
      val archivoCSV = new File(RUTA_CSV)
      if (!archivoCSV.exists()) {
        println(s"\n ERROR: No se encuentra el archivo CSV en:")
        println(s"   $RUTA_CSV")
        println("\n Verifica la ruta. Ejemplos de rutas válidas:")
        println("   Windows: C:\\\\Users\\\\Nombre\\\\Desktop\\\\estudiantes.csv")
        println("   Mac/Linux: /home/nombre/Documents/estudiantes.csv")
        return
      }

      println(s"\n Archivo CSV encontrado en:")
      println(s"   $RUTA_CSV")

      // Paso 1: Crear la tabla en MySQL
      println("\n1. Creando tabla en MySQL...")
      crearTabla()

      // Paso 2: Leer datos del CSV usando RUTA ABSOLUTA
      println("\n2. Leyendo archivo CSV...")
      val estudiantes = leerCSV(RUTA_CSV)  // ← AQUÍ usa la ruta absoluta
      println(s"    Leídos ${estudiantes.length} estudiantes")

      // Mostrar lo que se leyó del CSV
      println("\nDatos leídos del CSV:")
      estudiantes.foreach(e => println(f"   ${e.nombre}%-10s | ${e.edad}%2d años | ${e.calificacion}%5.2f | ${e.genero}"))

      // Paso 3: Inyectar datos a la base de datos
      println("\n3. Insertando datos en MySQL...")
      val insertados = insertarEstudiantes(estudiantes)
      println(s"    Insertados $insertados estudiantes")

      // Paso 4: Obtener todos los registros
      println("\n4. Obteniendo todos los registros...")
      val todos = obtenerTodosEstudiantes()

      // Mostrar resultados finales
      mostrarEstudiantes(todos)

    } catch {
      case e: Exception =>
        println(s"\n ERROR: ${e.getMessage}")
        e.printStackTrace()
    }

    println("\n Programa finalizado")
  }

  // ============ FUNCIONES (igual que antes) ============

  def crearTabla(): Unit = {
    var conn: Connection = null
    var stmt: java.sql.Statement = null

    try {
      conn = DriverManager.getConnection(url, user, password)
      stmt = conn.createStatement()

      val sql = """
        CREATE TABLE IF NOT EXISTS estudiantes (
          id INT AUTO_INCREMENT PRIMARY KEY,
          nombre VARCHAR(50) NOT NULL,
          edad INT NOT NULL,
          calificacion DECIMAL(5,2) NOT NULL,
          genero CHAR(1) NOT NULL,
          fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
      """

      stmt.executeUpdate(sql)
      println("   Tabla 'estudiantes' creada exitosamente")

    } catch {
      case e: Exception =>
        throw new Exception(s"No se pudo crear la tabla: ${e.getMessage}")
    } finally {
      if (stmt != null) stmt.close()
      if (conn != null) conn.close()
    }
  }

  def leerCSV(rutaArchivo: String): List[Estudiante] = {
    try {
      println(s"   Leyendo: $rutaArchivo")
      val source = Source.fromFile(rutaArchivo, "UTF-8")
      val lineas = source.getLines().toList
      source.close()

      if (lineas.isEmpty) {
        throw new Exception("El archivo CSV está vacío")
      }

      // Saltar encabezado y procesar datos
      lineas.tail.map { linea =>
        val campos = linea.split(",").map(_.trim)
        if (campos.length != 4) {
          throw new Exception(s"Línea mal formada: $linea")
        }

        Estudiante(
          id = None,
          nombre = campos(0),
          edad = campos(1).toInt,
          calificacion = campos(2).toDouble,
          genero = campos(3)
        )
      }
    } catch {
      case e: Exception =>
        throw new Exception(s"Error al leer CSV: ${e.getMessage}")
    }
  }

  def insertarEstudiantes(estudiantes: List[Estudiante]): Int = {
    var conn: Connection = null
    var pstmt: PreparedStatement = null

    try {
      conn = DriverManager.getConnection(url, user, password)
      conn.setAutoCommit(false)

      val sql = "INSERT INTO estudiantes (nombre, edad, calificacion, genero) VALUES (?, ?, ?, ?)"
      pstmt = conn.prepareStatement(sql)

      estudiantes.foreach { estudiante =>
        pstmt.setString(1, estudiante.nombre)
        pstmt.setInt(2, estudiante.edad)
        pstmt.setDouble(3, estudiante.calificacion)
        pstmt.setString(4, estudiante.genero)
        pstmt.addBatch()
      }

      val resultados = pstmt.executeBatch()
      conn.commit()

      resultados.sum

    } catch {
      case e: Exception =>
        if (conn != null) conn.rollback()
        throw new Exception(s"Error al insertar datos: ${e.getMessage}")
    } finally {
      if (pstmt != null) pstmt.close()
      if (conn != null) conn.close()
    }
  }

  def obtenerTodosEstudiantes(): List[Estudiante] = {
    var conn: Connection = null
    var stmt: java.sql.Statement = null
    var rs: ResultSet = null

    try {
      conn = DriverManager.getConnection(url, user, password)
      stmt = conn.createStatement()

      val sql = "SELECT id, nombre, edad, calificacion, genero FROM estudiantes ORDER BY nombre"
      rs = stmt.executeQuery(sql)

      var estudiantes = List[Estudiante]()

      while (rs.next()) {
        estudiantes = Estudiante(
          Some(rs.getInt("id")),
          rs.getString("nombre"),
          rs.getInt("edad"),
          rs.getDouble("calificacion"),
          rs.getString("genero")
        ) :: estudiantes
      }

      estudiantes.reverse

    } catch {
      case e: Exception =>
        throw new Exception(s"Error al obtener estudiantes: ${e.getMessage}")
    } finally {
      if (rs != null) rs.close()
      if (stmt != null) stmt.close()
      if (conn != null) conn.close()
    }
  }

  def mostrarEstudiantes(estudiantes: List[Estudiante]): Unit = {
    if (estudiantes.isEmpty) {
      println("\nNo hay estudiantes en la base de datos")
      return
    }

    println("\n" + "=" * 70)
    println(" LISTA DE ESTUDIANTES EN LA BASE DE DATOS")
    println("=" * 70)
    println(f"${"ID"}%4s | ${"Nombre"}%-15s | ${"Edad"}%4s | ${"Calificación"}%12s | ${"Género"}%6s")
    println("-" * 70)

    estudiantes.foreach { e =>
      println(f"${e.id.getOrElse(0)}%4d | ${e.nombre}%-15s | ${e.edad}%4d | ${e.calificacion}%12.2f | ${e.genero}%6s")
    }

    println("=" * 70)
    println(s"Total: ${estudiantes.length} estudiantes")

    // Estadísticas
    val promedioCal = estudiantes.map(_.calificacion).sum / estudiantes.length
    val promedioEdad = estudiantes.map(_.edad).sum.toDouble / estudiantes.length
    val hombres = estudiantes.count(_.genero == "M")
    val mujeres = estudiantes.count(_.genero == "F")

    println(f"\n ESTADÍSTICAS:")
    println(f"  • Promedio calificación: $promedioCal%.2f")
    println(f"  • Promedio edad: $promedioEdad%.1f años")
    println(f"  • Hombres: $hombres, Mujeres: $mujeres")
  }
}
   ```














