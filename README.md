# RETO · Horis Company

<!-- LAB 01: sustituid todo lo que está entre < > y borrad estos comentarios. -->

 RockTheSport resuelve la complejidad administrativa y operativa de gestionar y participar en competiciones deportivas, eliminando procesos manuales y dispersos. Está dirigido tanto a deportistas que buscan apuntarse y gestionar su participación fácilmente, como a organizadores de eventos que necesitan automatizar la logística y el cobro de sus pruebas. Para lograrlo, el proyecto se divide en un portal web de inscripciones y resultados para los atletas, un panel de control con CRM y analítica para los organizadores, y aplicaciones móviles específicas para agilizar el check-in (entrega de dorsales mediante QR) y monitorizar las ventas en tiempo real.
 
## Equipo

| Integrante          | Usuario Git | Responsabilidad principal                  |
| ------------------- | ----------- | ------------------------------------------ |
| Ricardo Rueda       | @ikoea-a11y | Entornos / Base de Datos                   |
| Isaac Cruz          | @ikodt-jpg  | Css / Js                                   |
| Hodei Iruretagoiena | @hodei98Git | Programacion/ Html                         |                                 

## Índice de la documentación

- [Programación (Java)](docs/programacion/README.md)
- [Base de datos](docs/bbdd/README.md)
- [Web (HTML y CSS)](docs/web/README.md)
- [Decisiones técnicas](docs/decisiones-tecnicas.md)
- [Pendientes, errores conocidos y mejoras](docs/pendientes.md)
- [Trazabilidad entre módulos](docs/trazabilidad.md)
- [Evidencias de Git](evidencias/git/proceso.md)

## Estructura del repositorio

<!-- Si vuestro código está en otras carpetas, corregid esta tabla. -->

| Carpeta         | Contenido                                     |
| --------------- | --------------------------------------------- |
| `programacion/` | Código fuente Java                            |
| `bbdd/sql/`     | Scripts SQL, numerados por orden de ejecución |
| `web/`          | Páginas HTML y hojas de estilo                |
| `docs/`         | Documentación técnica                         |
| `evidencias/`   | Historiales Git, revisiones y auditoría       |

## Cómo empezar

<!-- LAB 05: completad este apartado con las dependencias reales. -->

### Requisitos

| Herramienta     | Versión | Para qué                              |
| --------------- | ------- | ------------------------------------- |
| JDK             | 21      | Compilar y ejecutar la aplicación     |
| MySQL           | 8.0     | Base de datos                         |
| <Conector JDBC> | <...>   | Conexión de Java con la base de datos |
| Navegador web   | Actual  | Ver la web                            |

### Orden de puesta en marcha

1. Crear la base de datos: ver [guía de reconstrucción](docs/bbdd/README.md).
2. <Abrir el proyecto Java en Eclipse y configurar la conexión en ...>
3. <Abrir web/index.html en el navegador.>

### Dependencias entre partes

<Qué parte necesita a cuál. Ejemplo: la aplicación Java no arranca sin la base de datos creada.>
