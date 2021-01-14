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

En este apartado se describirá con detalle cuál ha sido el entorno de desarrollo utilizado para la elaboración del proyecto, indicando las versiones usadas y los pasos seguidos para su instalación, haciendo funcionar el sistema por completo. También se indicará si algún miembro del equipo de trabajo ha usado alguna tecnología diferente respecto a los demás y por qué motivo.

### Pasos Previos

En nuestro caso, hemos optado por desarrollar un proyecto relacionado con las jornadas InnoSoft, es decir, hemos trabajado con Evidentia en lugar de con Decide.

Para desplegar Evidentia en local en la máquina que queramos trabajar, es necesario descargar e instalar diferentes softwares previos a la instalación de Evidentia en sí. A continuación, se enumeran los softwares necesarios con una breve descripción de cómo instalarlos, ya que estos procesos de instalación no tienen dificultad alguna.

- VirtualBox: En primer lugar, será necesaria la instalación de una máquina virtual para poder trabajar con Evidentia, la versión elegida ha sido la 6.1.16. Para la instalación de este software debemos ejecutar el archivo de instalación y seguir los pasos indicados en la misma. Enlace de descarga: https://www.virtualbox.org/wiki/Downloads

- Vagrant: En segundo lugar, necesitaremos instalar Vagrant, una herramienta para la creación y configuración de entornos de desarrollo virtualizados. La versión de Vagrant utilizada es la 2.2.10. Para su instalación solo es necesario ejecutar el archivo de instalación y seguir los pasos indicados. También debemos recalcar que será necesario reiniciar nuestras máquinas después de instalar Vagrant para completar el proceso de instalación. Enlace de descarga: https://www.vagrantup.com/downloads.html

- Git: Por último, necesitaremos usar Git como software de control de versiones, en nuestro caso la versión 2.29.2. Para su instalación, al igual que con VirtualBox y Vagrant solo necesitaremos ejecutar el archivo de instalación y seguir los pasos que nos indiquen. Enlace de descarga: https://git-scm.com/download/win

### Clonar el repositorio

Una vez tengamos instalado todo el software descrito anteriormente debemos clonar en una carpeta personal el repositorio que usaremos durante el proyecto. En primer lugar, es importante recordar que se debe realizar un Fork sobre el repositorio facilitado por David Romero Organvídez (creador de Evidentia). 

Repositorio facilitado por David: https://github.com/EGCETSII/evidentia.git

Repositorio del grupo obtenido al hacer Fork: https://github.com/yoadimpen/evidentia.git

Para clonar el repositorio usaremos el comando “git clone” seguido de la URL del repositorio que queramos usar. Una vez clonado el repositorio sobre el que trabajaremos podemos comenzar con la instalación de Evidentia en sí.

### Instalación de Evidentia

Los seis miembros del equipo de trabajo han usado el sistema operativo Windows para el desarrollo del proyecto, por tanto, se darán las indicaciones para instalar el software en este sistema operativo, aunque debemos indicar que Evidentia también puede instalarse en Mac y Linux. Se recomienda tener desactivado el Cortafuegos/Firewall, aunque en Windows no suele dar problemas. 

El proceso de instalación de Evidentia no consta de muchos pasos, pero alguno de ellos puede conllevar un buen periodo de tiempo para su finalización como veremos a continuación, así que se recomienda tener paciencia para la instalación. Podríamos dividir este proceso de instalación en dos partes, la primera es la más tediosa de ella debido a su duración, pero en cuanto a dificultad no debe preocuparnos. Para llevar a cabo el primer paso de la instalación debemos entrar en la carpeta “evidentia”, la cual se encontrará en la carpeta en la que hayamos clonado nuestro repositorio, dentro de esta carpeta debemos localizar y clicar un archivo llamado install.bat (no confundir con el archivo install.sh). Una vez hagamos click se nos abrirá una ventana de comandos en la cual debemos elegir la opción número 3, virtualbox. Luego solo debemos esperar, aunque como indicamos anteriormente este es el paso más tedioso ya que puede tardar más de 30 minutos en finalizar.

Una vez concluido el paso anterior debemos localizar el archivo host.bat en la misma carpeta “evidentia” del paso anterior. Una vez encontremos ese archivo deberemos ejecutarlo como administrador haciendo click con el botón derecho del ratón; esto sirve para habilitar un acceso más sencillo a través del navegador, ya que podremos visualizar Evidentia buscando en nuestro navegador “evidentia.test”, en caso contrario tendríamos que usar “192.168.10.10”, lo cual es más difícil de recordar.

Si se ha encontrado algún problema con la instalación puede visitar está página de ayuda: https://github.com/drorganvidez/evidentia/wiki/6.-Problemas-durante-la-instalaci%C3%B3n

### Comprobación

Una vez en “evidentia.test” podremos iniciar sesión con algunos usuarios creados por defecto como los siguientes: 

ESTUDIANTE
Usuario: alumno1
Pass: alumno1

PROFESOR
Usuario: profesor1
Pass: profesor1

Por último, para cada vez que queramos arrancar la máquina debemos ejecutar el comando “vagrant up” desde la carpeta “homestead” dentro de “evidentia”; y para parar la máquina “vagrant halt” de forma análoga a lo anterior.

### Editor de código fuente

Para finalizar este apartado nos queda por añadir que todo el equipo de trabajo decidió usar por unanimidad Visual Studio Code para editar el código necesario, en concreto la versión 1.51.1.

TODO
## Gestión de Incidencias (Ignacio)

### Introducción

Para nuestro proyecto de Innosoft hemos seguido un proceso de gestión de incidencias que está recogido en el apartado de ‘**issues**’ de nuestro repositorio de Evidentia. Ahí, se puede observar un conjunto de incidencias que pueden estar abiertas o cerradas. Si una incidencia está **abierta** significa que la incidencia está pendiente de resolver y si, por el contrario, está **cerrada**, significa que ya está resuelta. A una incidencia resuelta se le añade un comentario de solución que, en el siguiente apartado, explicaremos con más detalle. 

### Plantilla

Con el objetivo de seguir un mismo patrón, para la creación de las incidencias hemos realizado una plantilla **genérica**. Esto nos ayudará a tener una mayor limpieza en cada una de ellas. La plantilla que hemos utilizado se compone de un/a:
* **Título**: El título contiene el siguiente formato ‘IDXXX:’ y seguido del nombre de la incidencia, donde ‘XXX’ es el número de la incidencia. Por ejemplo, ‘ID016: Las notas no tienen fecha’.
* **Resumen**: El resumen indica la descripción de la incidencia. Si seguimos con el ejemplo anterior, sería: ‘Es importante que las notas tengan una fecha. Al usuario, en un futuro, puede que le haga falta saber cuándo las anotó’.
* **Prioridad**: La prioridad se identifica con el nivel de gravedad de la incidencia. Existen tres tipos de prioridad: baja, media y alta. Para este ejemplo, como es una mejora, el nivel de prioridad es medio. El por qué, lo explicaremos en el apartado de _prioridades_.
* **Fecha**: La fecha indica la fecha en la que se ha identificado la incidencia.
* **Asignación**: La asignación indica qué miembro/s han realizado la incidencia.
* **Etiqueta**: La etiqueta se corresponde con el tipo de incidencia. Éstas pueden ser: enhancement, invalid, documentation, bug y ui. Siguiendo el ejemplo anterior, para una mejora, utilizaremos enhancement. En el apartado de _etiquetas_ lo veremos con detalle.
* **Solución**: La solución indica el cómo hemos afrontado esa incidencia, qué hemos cambiado…

### Prioridades

Establecer un nivel de prioridad es esencial a la hora de conocer la gravedad de una incidencia. Pueden ser de tres tipos: 
1. **Baja**: La prioridad baja se corresponde con pequeños detalles por pulir en la interfaz de usuario. En su mayoría subjetivos.
2. **Media**: La prioridad media se identifican con mejoras, aspectos que impiden una buena navegación y/o no informan de forma correcta al usuario, pero no afectan a la funcionalidad del sistema.
3. **Alta**: La prioridad alta indica un mal funcionamiento del sistema.

### Etiquetas

Las etiquetas también son importantes porque nos sirven para detectar el tipo de incidencia. Están clasificadas en cinco tipos:
1. **Invalid**: La etiqueta invalid se corresponde con aspectos que no parecen correctos. El nivel de prioridad suele ser baja o media.
2. **Documentation**: La etiqueta documentation, como su nombre propio indica, está relacionado con la documentación (ya sean mejoras o documentación añadida). El nivel de prioridad suele ser baja o media.
3. **Enhancement**: La etiqueta enhancement se identifica con mejoras, ya sea de nuevas entidades o solicitudes. El nivel de prioridad es media.
4. **Bug**: La etiqueta bug indica que algo no está funcionando bien. El nivel de prioridad es alta.
5. **Ui**: La etiqueta ui está relacionada con la interfaz de usuario. El nivel de prioridad puede ser cualquiera de los tres.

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