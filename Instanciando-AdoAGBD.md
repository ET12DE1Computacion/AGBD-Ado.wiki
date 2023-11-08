# Instanciando AdoAGBD

## Creando tu clase ADO

Antes de instanciar, tenes que tener la implementación de la interfaz IAdo que vimos en [[Preparando tu proyecto con interfaz en tu modelo|Preparando-tu-proyecto-con-interfaz-en-tu-modelo]]. Para ello vamos a crear en el proyecto _Proyecto.AdoMySQL_ la siguiente clase (en mi caso aplicado al ejemplo del Supermercado).

```csharp
using System.Collections.Generic;
using et12.edu.ar.AGBD.Ado;

namespace Supermercado.AdoMySQL
{
    public class AdoSupermercado
    {
        public AdoAGBD Ado { get; set; }
        public MapRubro MapRubro { get; set; }
        public AdoSupermercado(AdoAGBD ado)
        {
            Ado = ado;
            MapRubro = new MapRubro(Ado);
        }
        public void AltaRubro(Rubro rubro) => MapRubro.AltaRubro(rubro);
        public List<Rubro> ObtenerRubros() => MapRubro.ObtenerRubros();
    }
}
```

- Vemos que posee la propiedad `Ado` del tipo `AdoAGBD` (el de la cátedra). La idea es mediante **composición** usar el Ado de la cátedra(`AdoAGBD`).
    ```csharp
    public AdoAGBD Ado { get; set; }
    ```
- En esta clase, vamos a tener por composición, los mapeadores de nuestras clases (en el ejemplo tenemos a `MapRubro` por ejemplo)
    ```csharp
    public MapRubro MapRubro { get; set; }
    ```
- Es importante en el Constructor pasar el Ado de la Cátedra para asignarlo en su clase, también pueden aprovechar para instanciar sus mapeadores.
    ```csharp
    public AdoSupermercado(AdoAGBD ado)
    {
        Ado = ado;
        MapRubro = new MapRubro(Ado);
    }
    ```
- En este ADO, vamos a tener los métodos para agregar y traer las entidades de su Modelo. Vamos a ver que el Ado simplemente va a hacer un _pasamanos_ de estas tareas a los correspondientes mapeadores:
    ```csharp
    public void AltaRubro(Rubro rubro) => MapRubro.AltaRubro(rubro);
    public List<Rubro> ObtenerRubros() => MapRubro.ObtenerRubros();
    ```

## Instanciando tu ADO

Desde donde instanciemos nuestro Ado (aplicación de consola, winforms, proyecto MVC, etc) deberíamos tener una instancia del tipo:

```csharp
var adoAGBD = FactoryAdoAGBD.GetAdoMySQL("appSettings.json", "test");
```

Vemos que estamos usando la clase estática `FactoryAdoAGBD` con el método `GetAdoMySQL`. Los parámetros son:
- `"appSettings.json"`: nombre del archivo json que tiene que estar en la misma carpeta
- `"test"`: nombre del nodo json donde vamos a buscar la conexión.

Nuestro archivo json (`appSettings.json`) debería lucir así:

```json
{
  "ConnectionStrings": {
    "test": "server=localhost;database=supermercado;user=test;password=test"
  }
}
```

**Es muy importante** que dentro del archivo `.csproj` del proyecto que contiene este `appSettings.json` agregues:

```xml
  <ItemGroup>
    <None Update="appSettings.json">
      <CopyToOutputDirectory>Always</CopyToOutputDirectory>
    </None>
  </ItemGroup>
```

Esto indica que cuando compiles tu solución, haga una copia del archivo json y lo agregue junto con tu archivo ejecutable de salida.

## Si estas trabajando Inyección de Dependencias en un proyecto MVC (sin servicio)

Recordá que podes también usar esta implementación en tu proyecto de MVC con `C#` en el archivo `Program.cs`


```csharp
  using et12.edu.ar.AGBD;

  // ...

  builder.Services.AddSingleton<AdoAGBD>(sadoet12 => FactoryAdoAGBD.GetAdoMySQL("appSettings.json", "test"));
  builder.Services.AddTransient<IAdo, TuClaseAdo>();
  // Todo lo de arriba, importante ponerlo antes de la linea que esta debajo
  var app = builder.Build();
```

Después de agregar las lineas de arriba, vas a poder usar en tus controladores a `TuClaseAdo` por medio de la interfaz `IAdo`:

```csharp
  public class EntidadController : Controller
  {
    private readonly IAdo _ado;

    public EntidadController (IAdo ado) => _ado = ado;
    /// ... métodos de tu controlador
  }
```

## Si estas trabajando Inyección de Dependencias en un proyecto MVC (con servicio)

Recordá que podes también usar esta implementación en tu proyecto de MVC con `C#` en el archivo `Program.cs`


```csharp
  using et12.edu.ar.AGBD;

  // ...

  builder.Services.AddSingleton<AdoAGBD>(sadoet12 => FactoryAdoAGBD.GetAdoMySQL("appSettings.json", "test"));
  builder.Services.AddTransient<IAdo, TuClaseAdo>();
  builder.Services.AddTransient<Servicio>();
  // Todo lo de arriba, importante ponerlo antes de la linea que esta debajo
  var app = builder.Build();
```

Después de agregar las lineas de arriba, vas a poder usar en tus controladores a `Servicio`:

```csharp
  public class EntidadController : Controller
  {
    private readonly Servicio _servicio;

    public RubroController(Servicio servicio) => _servicio = servicio;
    /// ... métodos de tu controlador
  }
```