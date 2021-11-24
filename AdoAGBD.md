# Clase AdoAGBD

## Namespace

et12.edu.ar.AGBD.Ado

## Definición
Clase que contiene la lógica necesaria para la conexión con el **Sistema de Gestión de Base de Datos**. También contiene la lógica para ejecutar *Stored Procedure* y *Stored Function*.

## Propiedades

* `Conexion`: Propiedad que representa la conexión con el SGBD.
* `Comando`: Propiedad que puede ejecutar los SP y SF.
* `Adaptador`: Propiedad para recuperar información del SGBD.

## Métodos

* `void EjecutarComando(MySqlCommand comando)`: Abre la conexión, ejecuta el comando pasado como parámetro y cierra la conexión.
* `void EjecutarComando()`: Abre la conexión, ejecuta el comando de la clase y cierra la conexión.
* `DataTable TablaDesdeSP(string)`: Método que en base al nombre de un SP, devuelve la Tabla que trae el SP.
* `List<T> ColeccionDesdeSP<T> (string, Mapeador<T>)`: Método genérico que en base al nombre de un SP y Mapeador, devuelve una colección del tipo del mapeador.
* `object EjecutarSF (string, Action<MySqlCommand>, bool)`: Método para ejecutar una Función Almacenada. Recibe como parámetros el nombre de la función, una acción que configura el comando y un bool que indica si queremos que el método instancie el parámetro de salida por nosotros. El método devuelve un objeto genérico (`object`) al que debemos aplicarle el _unboxing_ en función de lo que devuelva el SF.
