# sistemaEmpresarial (Maven + JUnit)

Gestor empresarial por consola en Java: personas, nóminas y proyectos, con MySQL (JDBC) y ficheros de texto. Proyecto de Acceso a Datos, 2.º DAM.

> *Console business manager in Java (people, payroll and projects) with MySQL via JDBC and text files, now built with Maven and covered by 91 JUnit 5 tests. Data Access course, 2nd year of DAM.*

Es la **segunda versión** de un mismo programa que reconstruí tres veces, cada una organizada de una forma distinta:

| | Versión | Qué añade |
|:-:|---|---|
| ① | [sistemaEmpresarial](https://github.com/sthefanyvillafranca/sistemaEmpresarial) | Consola en Java + MySQL/JDBC + ficheros |
| ② | **sistemaEmpresarial_maven** · *estás aquí* | + Maven y 91 tests con JUnit 5 |
| ③ | [sistemaEmpresarial_mvc](https://github.com/sthefanyvillafranca/sistemaEmpresarial_mvc) | + Arquitectura MVC: modelo, vista y controlador |

## Qué cambia respecto a la primera versión

- **Maven:** el código está en `src/main/java` y los tests en `src/test/java`. El driver de MySQL y JUnit vienen del `pom.xml`, ya no de un `.jar` dentro del proyecto.
- **Contratos con interfaces:** `InterfaceVista` e `InterfaceControlador` (método `menu()`) las cumplen `Consola` y `ControladorMaestro`. `InterfaceDatos` (`agregar`, `modificar`, `eliminar`) la cumple `BaseDeDatos`, y las tres operaciones pasan por el mismo `ejecutarSQL`.
- **Configuración fuera del código:** la URL, el usuario y la contraseña se leen de `application.properties`.
- **91 tests con JUnit 5.**
- Quité la conexión a la API.

```mermaid
flowchart TB
    V["vista<br/>Consola · Lector"] <--> C["controlador<br/>ControladorMaestro + uno por entidad"]
    C --> S["servicio<br/>ServicioSql · ServicioMaestro…"]
    S --> R["repositorio<br/>BaseDeDatos · Fichero"]
    R --> DB[(MySQL)]
    R --> F[/"ficheros .txt"/]
    IV{{InterfaceVista}} -. cumple .- V
    IC{{InterfaceControlador}} -. cumple .- C
    ID{{InterfaceDatos}} -. cumple .- R
```

## Una base de datos solo para los tests

Los tests vacían las tablas antes de cada prueba, así que no pueden tocar los datos reales. Por eso uso tres bases de datos, cada una con su papel:

```mermaid
flowchart LR
    A([mvn test]) --> G{"¿la URL termina<br/>en _test?"}
    G -- no --> X["se para<br/>sin borrar nada"]
    G -- sí --> T[("empresa_test")]
    QA[("empresa_qa")] -. "CREATE TABLE … LIKE<br/>copia solo la estructura" .-> T
```

- `empresa`, la de mi proyecto original, no se toca nunca.
- `empresa_test` copia la estructura de `empresa_qa` sin modificarla.
- Antes de borrar nada, `BdDePruebas` comprueba que la URL termina en `_test`.

## Configuración

Los datos de conexión a MySQL no están en el repositorio. Antes de ejecutar:

1. Copia `src/main/resources/application.properties.example` como
   `application.properties` en esa misma carpeta y rellena usuario y contraseña.
2. Haz lo mismo con `src/test/resources/application.properties.example`.

Los tests vacían las tablas antes de cada prueba, así que la base de datos de
los tests tiene que terminar en `_test`. Si no, los tests se paran sin borrar nada.

## Tests

```
mvn test
```

Más detalles en [docs/maven_junit.md](docs/maven_junit.md).
