# Resumen Ejecutivo

TODO
## Indicadores del Proyecto

|**Miembro del Equipo**|**Horas**|**Commits**|**Líneas Código**|**Tests**|**Issues**|**Incremento**|
|----------------------|---------|-----------|-----------------|---------|----------|--------------|
|[Dimitrova Penkova, Yoana](https://github.com/yoadimpen)           |X|X|X|X|X|Descripción breve|
|[Fernández Fernández, Adrián](https://github.com/AdrinFdez)        |X|X|X|X|X|Descripción breve|
|[González García, José Carlos](https://github.com/josgongar12)     |X|X|X|X|X|Descripción breve|
|[Jiménez Ponce, Tomás Alberto](https://github.com/TomasJP95)       |X|X|X|X|X|Descripción breve|
|[Rodríguez Osorio, Marcos](https://github.com/marrodoso)           |X|X|X|X|X|Descripción breve|
|[Sanabria Alonso de Caso, Ignacio](https://github.com/ignsanalo)   |X|X|X|X|X|Descripción breve|
|**TOTAL**|   |   |   |   |   |

## Descripción del Sistema (Marcos)

TODO
## Visión Global del Proceso de Desarrollo (Tomás)

TODO
## Entorno de Desarrollo (José Carlos)

TODO
## Gestión de Incidencias (Ignacio)

TODO
## Gestión del Código Fuente (Yoana)

Esta sección tratará de detallar de qué forma se gestiona el código fuente de esta extensión a Evidentia. Es necesario destacar la importancia que tiene la gestión de código fuente dentro de un proyecto (de cualquier índole) ya que el cambio es algo inevitable. Más difícil es la situación en la que además de cambios, el equipo encargado de realizarlos tiene un tamaño considerable. Con algunas complicaciones más, se convierte en una tarea tediosa. Por ello, se deben enunciar una serie de prácticas que deben ser respetadas para llevar adelante el proyecto de forma adecuada. 

### Origen

Se utilizará el presente repositorio como copia general, la cuál estará disponible tanto para el equipo de desarrollo como para toda persona ajena (solo modo consulta en este caso). Dicho repositorio surgió a partir de un fork del siguiente: [https://github.com/EGCETSII/evidentia](https://github.com/EGCETSII/evidentia)

A partir de esta copia general, cada miembro del equipo se creará una copia local, la llamada rama, en la que deberá implementar los incrementos funcionales que le corresponden siguiendo siempre las pautas que se indican en las próximas subsecciones. Una vez implementado dicho incremento, unirá los cambios a la copia general de forma que estén disponibles para todos los demás integrantes del equipo. De esta manera se tendrán que realizar todos y cada uno de los incrementos funcionales planificados para el proyecto, así como aquellas ocasiones en los que se deberá arreglar cierta parte del proyecto en caso de haber conflictos internos.

### Estrategia de gestión de ramas

La estrategia de gestión de ramas es una decisión muy importante al abordar un proyecto de software ya que definirá el proceso que tendrá que seguir un incremento funcional o cualquier cambio dentro del repositorio. En nuestro caso y teniendo en cuenta la experiencia que ha tenido el equipo con esta metodología el último año, hemos decidido usar GitFlow. A pesar de que sea un metodología rígida o poco flexible, se ajusta a las necesidades que tenemos en el proyecto.

A modo de resumen y sin gran extensión, constará de dos ramas principales, master y develop. 'master' será aquella rama reservada para versiones acabadas del proyecto, como por ejemplo la que se desplegará al final del proyecto. Por otro lado, 'develop' es la rama dedicada al desarrollo de los distintos incrementos funcionales que se incluirán durante el desarrollo. También habrá ramas secundarias como hotfix para aquellas ocasiones en las cuales deberemos reparar o ajustar cierta parte del proyecto.

Como se comentaba, GitFlow puede parecer inflexible ya que a lo largo de un proyecto de desarrollo software puede suceder de todo pero se ha intentado encontrarle hueco a cada situación mediante esta metodología.

### Código de la aplicación

El propio código de la aplicación como se ha comentado en otras secciones es Laravel que se puede entender como un lenguaje PHP refinado, con una capa por encima. A lo largo del proyecto seguiremos la estructura de archivos ya establecida por el desarrollador de Evidentia, [David Romero Organvídez](https://github.com/drorganvidez).

Para consultar información de Laravel se recurrirá a páginas como por ejemplo la oficial que contiene toda la documentación disponible:
[Laravel v7.x](https://laravel.com/docs/7.x/)

Se debe hacer especial mención a las versiones utilizadas. Laravel, al ser un framework que evoluciona con gran frecuencia, puede provocar que haya ocasiones en las cuales ocurran conflictos si se modifican los contenidos continuamente dependiendo de la versión en la que se encuentre actualmente. Por ello, y siguiendo las recomendaciones del desarrollador original, para el desarrollo de los incrementos funcionales presentes en este repositorio, se ha seguido la versión 7 puesto que es en la que se empezó a desarrollar el proyecto original.

### Commits

Otro aspecto de gran importancia en el desarrollo de un proyecto software es la política de nombrado en los commits. Todos hemos intentado empezar con iniciativa pero acabamos haciendo un commit con el mensaje "a ver si funcionaaaaa", por ejemplo. Para que no se llegue hasta ese tipo de situaciones, es recomendable establecer una política desde el principio. La nuestra es muy simple. El mensaje de cualquier commit dentro de este repositorio debe tener las siguientes características:

* Tiene que ser descriptivo. Es decir, si has implementado una funcionalidad de autenticación de un tipo de usuario en particular, el mensaje "feat: implementada la autenticación de la presidenta" es mejor que "autenticación hecha", por ejemplo.
* No debe tener faltas de ortografía. Parecerá algo obvio pero importante de mencionar ya que de lo contrario demostrará una falta de profesionalidad.

Por otro lado, el propio commit tiene que constar de un cambio sustancial del incremento funcional. De nada sirve hacer un commit al abrir un corchete o al crear una clase vacía. Se permite hacer commits cuando todavía existen errores en lo que se esté desarrollando ya que es algo normal cuando nos encontramos en proceso de desarrollo.

### Ejemplo práctico

Por último, como parte de la gestión de código queremos incluir un ejemplo de qué pasos tendría que seguir un miembro del equipo al tener asignado una nueva tarea de incremento funcional. Por ejemplo, un CRUD de una entidad nueva. Los pasos que deberá seguir el miembro en cuestión son los siguientes:

**Paso 1:** Suponiendo que nos encontramos en el entorno de GitHub (ya sea en la página web o una aplicación de escritorio), lo primero que debe hacer el desarrollador es crear una rama dedicada a implementar la nueva funcionalidad.

**Paso 2:** Deberá tener disponible esa rama en local para poder hacer todos los cambios necesarios.

**Paso 3:** Una vez tenga la rama local disponible, procederá a implementar los cambios necesarios para el correcto funcionamiento del CRUD antes indicado. Durante este paso es recomendable hacer un commit por cada cambio sustancial. Por ejemplo, si el CRUD consiste de creación, lectura, actualización y eliminación de un objeto, un cambio sustancial sería la posibilidad de lectura de dicho objeto.

**Paso 4:** Al tener la funcionalidad implementada al 100%, el desarrollador deberá hacer un último commit indicando que el incremento ha sido realizado y está listo para juntar de nuevo con la rama develop mediante un merge. Antes de ello deberá trasladar los cambios locales al repositorio general bajo la misma rama.

**Paso 5:** Si todo ha ido bien hasta ahora lo único que falta sería hacer el propio merge a develop para que la funcionalidad esté disponible para todo aquel que cree una rama de desarrollo de funcionalidad nueva.

Como última observación, el desarrollador deberá haber incluido las pruebas nuevas hechas a partir del incremento funcional.

Este procedimiento se debe seguir para cualquier cambio que se requiera dentro del proyecto. Se incluye la siguiente flexibilidad: si el cambio en cuestión es menor y no afecta a la parte funcional del producto, podrá realizarse en una rama nueva a través de la página de GitHub sin necesidad de crear una copia local. 

## Gestión de la Construcción e Integración Continua (Adrián)

TODO
## Gestión de Liberaciones, Despliegue y Entregas

TODO
## Ejercicio de Propuesta de Cambio

TODO
## Lecciones Aprendidas

TODO
## Conclusiones y Trabajo Futuro

TODO