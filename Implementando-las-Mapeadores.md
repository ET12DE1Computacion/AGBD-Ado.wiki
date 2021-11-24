# Implementando las Mapeadores

El mapeador es la clase encargada de persistir y traer de la BD cada clase de nuestro modelo, es decir, vamos a tener tantos mapeadores como clases tengamos en el modelo. En la Biblioteca de la Cátedra hay una clase genérica que abstrae cierta complejidad para que sea más fácil para ustedes implementar los SP de su BD: [[Mapeador&#60;T&#62;|Mapeador]]

## ¿Qué necesitamos en la BD?

Partimos con la hipótesis que en la BD tenemos los SP para al menos dar de alta nuestra entidad por medio de un SP que se encargue de devolvernos el valor autogenerado para las entidades que lo requieran (por ej. si tengo que dar alta una persona y el DNI es la PK, ese atributo no es autogenerado).

Para la siguiente clase C# de nuestro modelo en _Proyecto.Core_:

```csharp
namespace Supermercado.Core
{
    public class Rubro
    {
        public byte Id { get; set; }
        public string Nombre { get; set; }
        public Rubro() {}
        public Rubro(string nombre) => Nombre = nombre;
    }
}
```

Tendríamos el siguiente script en nuestro SGBD

```sql
DELIMITER $$
CREATE PROCEDURE altaRubro (OUT unIdRubro TINYINT UNSIGNED, unRubro VARCHAR(45))
BEGIN
	INSERT INTO rubro (rubro) VALUE (unRubro);
	SET unIdRubro = LAST_INSERT_ID();
END $$
```

## Nuestro primer Mapeador: MapRubro.cs

Vamos a desarrollar el mapeador para nuestra clase Rubro en nuestro _Proyecto.AdoMySQL_, voy a mostrarlo con el ejemplo del Super.

```csharp
using et12.edu.ar.AGBD.Mapeadores;
using et12.edu.ar.AGBD.Ado;
using System;
using System.Data;
using System.Collections.Generic;

namespace Supermercado.AdoMySQL.Mapeadores
{
    public class MapRubro: Mapeador<Rubro>
    {
        public MapRubro(AdoAGBD ado):base(ado)
        {
            Tabla = "Rubro";
        }
        public override Rubro ObjetoDesdeFila(DataRow fila)
            => new Rubro()
            {
                Id = Convert.ToByte(fila["idRubro"]),
                Nombre = fila["rubro"].ToString()
            };

        public void AltaRubro(Rubro rubro)
            => EjecutarComandoCon("altaRubro", ConfigurarAltaRubro, PostAltaRubro, rubro);

        public void ConfigurarAltaRubro(Rubro rubro)
        {
            SetComandoSP("altaRubro");

            BP.CrearParametroSalida("unIdRubro")
              .SetTipo(MySql.Data.MySqlClient.MySqlDbType.UByte)
              .AgregarParametro();

            BP.CrearParametro("unRubro")
              .SetTipoVarchar(45)
              .SetValor(rubro.Nombre)
              .AgregarParametro();
        }

        public void PostAltaRubro(Rubro rubro)
        {
            var paramIdRubro = GetParametro("unIdRubro");
            rubro.Id = Convert.ToByte(paramIdRubro.Value);
        }

        public Rubro RubroPorId(byte id)
        {
            SetComandoSP("RubroPorId");

            BP.CrearParametro("unIdRubro")
              .SetTipo(MySql.Data.MySqlClient.MySqlDbType.Byte)
              .SetValor(id)
              .AgregarParametro();

            return ElementoDesdeSP();
        }

        public List<Rubro> ObtenerRubros() => ColeccionDesdeTabla();
    }
}
```

### Usings

```csharp
using et12.edu.ar.AGBD.Mapeadores;
using et12.edu.ar.AGBD.Ado;
using System;
using System.Data;
using System.Collections.Generic;
```

Vamos a mencionar los _usings_ desconocidos.

- `using et12.edu.ar.AGBD.Mapeadores;`: _namespace_ de la cátedra donde se encuentra el mapeador genérico.
- `using et12.edu.ar.AGBD.Ado;`: _namespace_ de la cátedra que contiene el objeto para conectarse con la BD; más adelante vamos a hablar más de al respecto.
- `using System.Data;`: _namespace_ que contiene las clases genéricas de C# para la conexión con BDs. Lo agregamos porque uno de los métodos del mapeador recibe como parámetro un `DataRow` y pertenece a este _namespace_.

### Definición de la clase

```csharp
public class MapRubro: Mapeador<Rubro>
```

Con esta definición indicamos que la clase `MapRubro` hereda de la clase genérica `Mapeador<T>`. Como la clase es genérica, indicamos que el tipo sobre el que va a trabajar (`<T>`) es la clase `Rubro`.

### Constructor

```csharp
public MapRubro(AdoAGBD ado):base(ado)
{
    Tabla = "Rubro";
}
```

Tenemos que definir un Constructor que [[implemente el mecanismo|Mapeador#constructor]] de `Mapeador<T>`, por eso nuestro constructor lo invoca con `:base(ado)`. También podes aprovechar el constructor para setear el nombre de la tabla.

### Redefiniendo T ObjetoDesdeFila(DataRow fila)

La clase genérica `Mapeador<T>` define un método genérico y abstracto llamado `ObjetoDesdeFila`, por lo que tenemos que definir tal método en nuestro `MapRubro`; el objetivo de hacer eso, es _enseñarle_ a `MapRubro` como transformar las filas devueltas en la tabla (`DataRow`) en objetos instanciados del tipo `T`(en nuestro caso con `Rubro`).

```csharp
public override Rubro ObjetoDesdeFila(DataRow fila)
    => new Rubro()
    {
        Id = Convert.ToByte(fila["idRubro"]),
        Nombre = fila["rubro"].ToString()
    };
``` 

- Devolución: vemos que la devolución del método cambia de `T` a `Rubro`, esto es porque implementamos la clase genérica sobre la clase `Rubro`.
- Objetivo: la idea es **instanciar objetos de T** (en este caso `Rubro`) en base a una fila de la tabla.
- Indices de `DataRow`: Sobre como referirnos a una celda en especifico de la fila, lo hacemos por medio del indice de la fila. Normalmente trabajamos sobre colecciones por medio de indices de números enteros, acá también podemos pero no es conveniente, pero `DataRow` también admite indices `string` cuyos valores son, los nombres de las columnas devueltas en la fila.
- _Unboxing_: la fila se comporta como _:v:una colección de valores de distinto tipo:v:_ refiriéndose a cada valor como el tipo de dato más genérico de todos: `object`. Si queremos setear las propiedades de nuestras clases, tenemos que _transformar_ estos datos genéricos a los tipos específicos de nuestras propiedades; para eso podemos usar la clase `Convert` (_namespace_ `System`) o el método `ToString()` si es que nos interesa obtener cadenas.

### AltaRubro

Vamos a analizar por partes el siguiente código:

```csharp
public void AltaRubro(Rubro rubro)
    => EjecutarComandoCon("altaRubro", ConfigurarAltaRubro, PostAltaRubro, rubro);
```
Este método `AltaRubro(Rubro rubro)` simplemente es un _pasamanos_ para invocar a `EjecutarComandoCon`,un método heredado de la clase `Mapeador<T>`, básicamente ejecuta un SP del SGBD en base a los parámetros:
- `"altaRubro"`: Es la cadena con el nombre del SP
- `ConfigurarAltaRubro` es el nombre del método que recibe como parámetro a `T` (`Rubro`). Su objetivo es preparar el Comando para ejecutar el SP asociado. Y si, estamos pasando un método como parámetro.
- `PostAltaRubro`: es el nombre del método que recibe como parámetro a `T` (`Rubro`). Su objetivo es obtener el valor del parámetro con dirección `OUT` del SP y asignarlo a la propiedad correspondiente de nuestra clase. Esto lo hacemos porque es el SGBD el encargado de asignar valores a este tipo de atributos (propiedades en nuestro modelo de objetos). Si el SP que vamos a consumir no tiene parámetros `OUT`, simplemente no pasamos métodos de _post ejecución_.
- `rubro`: objeto del tipo `Rubro` que vamos a dar de alta.

### RubroPorId

```csharp
public Rubro RubroPorId(byte id)
{
    SetComandoSP("RubroPorId");

    BP.CrearParametro("unIdRubro")
        .SetTipo(MySql.Data.MySqlClient.MySqlDbType.Byte)
        .SetValor(id)
        .AgregarParametro();

    return ElementoDesdeSP();
}
```

Este método devuelve **UNA** instancia de `Rubro` en base a un idRubro (lo que seria su _PK_ en la BD). Es importante ver que configuramos el Comando y al final invocamos al método `ElementoDesdeSP()` que se encarga de usar el Comando configurado para lo que necesitamos devolver; este método lo vamos a usar más tarde.

### BuilderParametro

Dentro del namespace `et12.edu.ar.AGBD.Mapeadores` hay una clase cuya finalidad es ayudar a creación y configuración de los parámetros de los SP. Cada mapeador tiene su propio `BuilderParametro` (pero esta _escondido_ en la clase padre `Mapeador<T>` para sacarles una preocupación). Vamos a ver un ejemplo de utilización.

```csharp
public void ConfigurarAltaRubro(Rubro rubro)
{
    SetComandoSP("altaRubro");

    BP.CrearParametroSalida("unIdRubro")
        .SetTipo(MySql.Data.MySqlClient.MySqlDbType.UByte)
        .AgregarParametro();

    BP.CrearParametro("unRubro")
        .SetTipoVarchar(45)
        .SetValor(rubro.Nombre)
        .AgregarParametro();
}
```

Sobre `BuilderParametro`:
- La instancia que tiene cada clase se llama `BP`.
- Se instancia en el constructor de `Mapeador<T>`, por eso es importante que en el constructor de nuestro mapeador, invocar al del padre con `:base(ado)` como vimos más arriba.
- Usa un diseño de _Encadenamiento de Métodos_ para ganar expresividad.
- Después de configurar el parámetro, es importante importante correr el método `AgregarParametro()`.
- Más información de [[BuilderParametro|BuilderParametro]].

### ¿Qué pasa cuando tenemos un objeto conformado por otro?

Nos puede pasar que nos toque instanciar un objeto compuesto/agregado/asociado por otro, por ejemplo un Producto esta agregado de un Rubro (varios productos pueden relacionarse con el mismo Rubro). Acá tenemos la clase producto

```csharp
namespace Supermercado.Core
{
    public class Producto
    {
        public short Id { get; set; }
        public Rubro Rubro { get; set; }
        public string Nombre { get; set; }
        public decimal PrecioUnitario { get; set; }
        public ushort Cantidad { get; set; }
        public override string ToString()
            => $"{Nombre} - {Rubro.Nombre} - Cantidad: {Cantidad} - ${PrecioUnitario:0.00}c/u";
    }
}
```

Nos vamos a encontrar con la situación que al momento de preparar el mapeador y vamos a tener el campo de una fila pero necesitamos un objeto complejo ¿entonces qué hacemos?. _"Para un objeto compuesto por otro, un mapeador compuesto por otro"._

```csharp
using et12.edu.ar.AGBD.Ado;
using et12.edu.ar.AGBD.Mapeadores;
using System;
using System.Collections.Generic;
using System.Data;

namespace Supermercado.AdoMySQL.Mapeadores
{
    public class MapProducto : Mapeador<Producto>
    {
        public MapRubro MapRubro { get; set; }
        public MapProducto(AdoAGBD ado) : base(ado) => Tabla = "Producto";
        public MapProducto(MapRubro mapRubro) : this(mapRubro.AdoAGBD)
            => MapRubro = mapRubro;
        public override Producto ObjetoDesdeFila(DataRow fila) => new Producto()
        {
            Nombre = fila["nombre"].ToString(),
            Cantidad = Convert.ToUInt16(fila["cantidad"]),
            PrecioUnitario = Convert.ToDecimal(fila["precioUnitario"]),
            Rubro = MapRubro.RubroPorId(Convert.ToByte(fila["idRubro"])),
            Id = Convert.ToInt16(fila["idProducto"])
        };

        public List<Producto> ObtenerProductos() => ColeccionDesdeTabla();
        public List<Producto> ObtenerProductos(Rubro rubro)
        {
            SetComandoSP("ProductosPorRubro");

            BP.CrearParametro("unIdRubro")
              .SetTipo(MySql.Data.MySqlClient.MySqlDbType.UByte)
              .SetValor(rubro.Id)
              .AgregarParametro();

            return ColeccionDesdeSP();
        }

        public void AltaProducto(Producto producto)
        {
            EjecutarComandoCon("altaProducto", ConfigurarAltaProducto, PostAltaProducto, producto);
        }

        private void ConfigurarAltaProducto(Producto producto)
        {
            SetComandoSP("altaProducto");

            BP.CrearParametroSalida("unIdProducto")
              .SetTipo(MySql.Data.MySqlClient.MySqlDbType.Int16)
              .AgregarParametro();

            BP.CrearParametro("unIdRubro")
              .SetTipo(MySql.Data.MySqlClient.MySqlDbType.UByte)
              .SetValor(producto.Rubro.Id)
              .AgregarParametro();

            BP.CrearParametro("unNombre")
              .SetTipoVarchar(45)
              .SetValor(producto.Nombre)
              .AgregarParametro();

            BP.CrearParametro("unPrecioUnitario")
              .SetTipoDecimal(7, 2)
              .SetValor(producto.PrecioUnitario)
              .AgregarParametro();

            BP.CrearParametro("unaCantidad")
              .SetTipo(MySql.Data.MySqlClient.MySqlDbType.UInt16)
              .SetValor(producto.Cantidad)
              .AgregarParametro();
        }
        private void PostAltaProducto(Producto producto)
            => producto.Id = Convert.ToInt16(GetParametro("unIdProducto").Value);
    }
}

```

**Vemos 2 cosas importantes:**

1. Que dentro del mapeador de producto, tenemos una referencia a un mapeador de rubro `public MapRubro MapRubro { get; set; }`. Le asignamos un valor en un constructor.
1. Que el principal aprovechamiento de tener los mapeadores compuestos, es al momento de instanciar un producto de una fila con `Rubro = MapRubro.RubroPorId(Convert.ToByte(fila["idRubro"]))`. Y si, usamos el método `RubroPorId` de `MapeadorRubro` que vimos anteriormente arriba 😮.

***

- Podes repasar como [[Agregar la dependencia en tu proyecto|Agregando-la-dependencia-en-tu-proyecto]].
- Ó si ya desarrollaste tu mapeador podes seguir con [[Instanciando AdoAGBD|Instanciando-AdoAGBD]]