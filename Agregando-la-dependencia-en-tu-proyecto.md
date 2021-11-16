# Agregando la dependencia en tu proyecto

Ya con nuestro modelo exponiendo una interfaz para persistir, deberíamos:

## 1) Crear otro proyecto donde vamos a importar esta Biblioteca de la cátedra

La idea es que agregues otro proyecto de Biblioteca de Clases que tenga como objetivo implementar la Interfaz que definiste, usando la package de la cátedra. Para eso vamos a posicionarnos con la terminal en el directorio raíz y crear una nueva Biblioteca de Clases.

```bash
dotnet new classlib -o Proyecto.AdoMySQL
```

Donde dice _Proyecto_ no te olvides de colocar el nombre de tu proyecto (se supone que también deberías tener el tuyo con el formato _Proyecto.Core_).

## 2) Agregando dependencia

Ya con nuestro proyecto _Proyecto.AdoMySQL_ creado, nos posicionamos con la terminal dentro de él y tipeamos:

```bash
dotnet add package et12.edu.ar.AGBD-Ado --version 0.10.0-aplha
```

## 3) Agregar Referencia entre proyectos

Bien, ahora para poder persistir las clases de nuestro Modelo de Clases en nuestro _Proyecto.AdoMySQL_ tenemos que agregar la referencia entre estos 2 proyectos, vamos a ver un ejemplo basándonos en el modelo del Supermercado usando la terminal y posicionados en el directorio raíz de nuestra solución, recordá adaptarlo a tu modelo:

```terminal
dotnet add Supermercado.AdoMySQL\Supermercado.AdoMySQL.csproj reference Supermercado.Core\Supermercado.Core.csproj
```

Y listo, ya tenes tu proyecto configurado y con referencia hacia el package de la cátedra.

***
- Podes repasar como [[Preparar tu proyecto con interfaz|Preparando-tu-proyecto-con-interfaz-en-tu-modelo]].
- Ó si ya tenes todo configurado, podes seguir con la sección [[Implementando los mapeadores|Implementando-las-Mapeadores]].