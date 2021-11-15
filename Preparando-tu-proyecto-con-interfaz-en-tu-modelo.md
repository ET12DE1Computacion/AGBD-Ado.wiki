# Preparando tu proyecto con interfaz en tu modelo

Antes de comenzar a referenciar la Biblioteca con el proyecto, tenemos que exponer en nuestro **Modelo de Clases** una Interfaz para la persistencia de nuestro modelo (con esto ganamos desacoplar el acceso a datos de nuestro modelo).

Basándonos en el modelo de estudio del Supermercado, deberíamos tener la siguiente interfaz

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

<p align="right">[[>> Preparando tu proyecto con interfaz en tu modelo|Preparando-tu-proyecto-con-interfaz-en-tu-modelo]]</p>