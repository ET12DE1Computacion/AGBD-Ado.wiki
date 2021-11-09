# Clase FactoryAdoAGBD

## Namespace

et12.edu.ar.AGBD.Ado

## Definición

Clase estática que se encarga de instanciar [[AdoAGBD|AdoAGBD]]

## Métodos

* `AdoAGBD GetAdoMySQL(string)`: método estático que instancia un [[AdoAGBD|AdoAGBD]] en base a una cadena de conexión recibida por parámetro.
* `AdoAGBD GetAdoMySQL(string , string)`: método estático que instancia un [[AdoAGBD|AdoAGBD]] en base a un _path_ de un archivo JSON y el nombre de una conexión del archivo.