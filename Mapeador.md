# Clase Mapeador&lt;T&gt;

## Namespace

et12.edu.ar.AGBD.Mapeadores

## Definición

Clase que contiene la lógica para convertir filas (`DataRow`) a instancias del tipo `T`

## Propiedades

- `BP`: Instancia de `BuilderParametro` del mapeador.
- `Tabla`: `string` que representa el nombre de la tabla asociada al Mapeador.
- `AdoAGBD`: Propiedad de lecto/escritura de acceso al ADO de la cátedra.
- `Comando`: Propiedad de lectura que representa el `MySQLCommand` del mapeador.
- `TuplaAtributos`: Propiedad string de lecto/escritura que representa la tupla de atributos asociada al mapeador con el formato _(atr1, atr2, ... , atrN)_.

## Constructor

- `Mapeador(AdoAGBD)`: Constructor que recibe el Ado de la cátedra necesario para trabajar.

## Métodos

- `SetComandoSP(string nombre)` : Método para setear el nombre del Comando del mapeador. Saca los elementos de la lista de parámetros.
- `EjecutarComandoCon(string nombre, Action<T> preEjecucion, T elemento)`: Método para asignar a comando, en base a una acción de seteo. Recibe como parametros: el nombre del SP, un método que en base a un elemento T va a configurar el comando previo a la ejecución y el elemento T con el cual se va a trabajar.
- `EjecutarComandoCon(string nombre, Action<T> preEjecucion, Action<T> postEjecucion,T elemento)`: Método para asignar a comando, en base a una acción de seteo previa a la ejecución y otra acción de seteo luego de la ejecución. Recibe como parametros: el nombre del SP, un método que en base a un elemento T va a configurar el comando previo a la ejecución, otro método en base a T a ejecutar luego de la ejecución y el elemento T con el cual se va a trabajar.
- `abstract T ObjetoDesdeFila(DataRow fila)`: Método abstracto que en base a una fila, devuelve una instancia de T. Debe ser implementando por el alumno.
- `List<T> ColeccionDesdeTabla(DataTable tabla)`: Método que en base a T y a la definición del método `T ObjetoDesdeFila(DataRow fila)`, mapea la tabla a una colección. Recibe como parámetro la tabla con las filas de la entidad T.
- `List<T> ColeccionDesdeTabla()`: Método para traer una tabla en base al nombre de la misma.
- `List<T> ColeccionDesdeSP()`:  Método para traer una colección en base a un SP. Es importante haber configurado el Comando previamente y saber que para la conversión, el método usa `ObjetoDesdeFila`.
- `T ElementoDesdeSP()`: Método para traer un elemento `T` en base a un SP. Es importante haber configurado el Comando previamente y saber que para la conversión, el método usa `ObjetoDesdeFila`.
- `MySqlParameter GetParametro(string nombre)`: Método para obtener un parámetro del mapeador en base a su nombre.
- `DataTable FilasFiltradasRAW(Dictionary<string, object> diccionario, string? tabla)`: Método para devolver una Tabla instanciada filtrada en base a Diccionario del tipo `<string, object>` donde el `string` representa el nombre del atributo y el `object` el valor contra el que **se compara por igualdad**. El ultimo parámetro es la cadena que representa el nombre de la tabla a filtrar, en caso que no se coloque ningún valor (valor por defecto `null`) se utiliza el valor asignado a `Mapeador<T>.Tabla`.
- `DataTable FilasFiltradasRAW(string atributo, object valor, string? tabla = null)`: Funciona igual que el método anterior, solo que cambia la firma de los parámetros evitando la creación del diccionario por parte del usuario, pasándole al método solo el nombre del atributo a filtrar y el valor contra cual comparar.
- `List<T> FilasFiltradas(Dictionary<string, object> diccionario)`: Método para obtener filas filtradas por igualdad en base al diccionario que recibe. Este método es ideal para **obtener filas por igualdad y _más de un criterio_**. Este método usa el `ObjetoDesdeFila()` implementado por ustedes para transformar el `DataRow` al objeto `T`.
- `List<T> FilasFiltradas(string atributo, object valor)`: Método análogo al anterior solo que no hace falta crear el diccionario. Este método es ideal para **obtener filas por igualdad por _UN solo criterio_**.
- `T? FiltrarPorPK(string atributo, object valor)`: Método para que en base a un criterio y valor, filtra por igualdad y devuelve el objeto que lo cumple si lo encuentra, caso contrario puede devolver `null`. Se usa cuando tenemos **un criterio de igualdad**.
- `T? FiltrarPorPK(Dictionary<string, object> diccionario)`: Método análogo al anterior, solo que con el uso de un diccionario `<string, object>` para establecer mas de un criterio de igualdad. Se usa cuando tenemos **más de un criterio de igualdad**.