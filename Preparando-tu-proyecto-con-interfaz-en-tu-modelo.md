# Preparando tu proyecto con interfaz en tu modelo

Antes de comenzar a referenciar la Biblioteca con el proyecto, tenemos que exponer en nuestro **Modelo de Clases** una Interfaz para la persistencia de nuestro modelo (con esto ganamos desacoplar el acceso a datos de nuestro modelo).

Basándonos en el modelo de estudio del Supermercado, deberíamos tener la siguiente interfaz en la biblioteca de nuestro Modelo de Clases (_Proyecto.Core_).

```csharp
using System.Collections.Generic;
using Supermercado.Core;

namespace Supermercado.Core.Ado
{
    public interface IAdo
    {
        //Acciones para la entidad Rubro
        void AltaRubro(Rubro rubro);
        List<Rubro> ObtenerRubros();

        void AltaProducto(Producto producto);
        List<Producto> ObtenerProductos();
    }
}
```


***

- Con tu interfaz creada, podes seguir con: [[Agregando la dependencia en tu proyecto|Agregando-la-dependencia-en-tu-proyecto]]