El qqqdocumento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases.

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1 o 2, mañana o tarde), curso académico, nombre del proyecto (deliberaciones, almacenamiento,...) e ID de ópera. Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en una página del [wiki](https://1984.lsi.us.es/wiki-egc/) de la asignatura.  

Debe ser un documento visual en el formato que elija el grupo. Puede ser una presentación, puede ser un vídeo, pueden ser una mezcla de diferentes estilos.

A pesar de ser un documento visual, debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/) o bien en el repositorio del proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. 

Tenga en cuenta los siguientes comentarios generales: 

* Siempre enumerar las secciones y subsecciones o en su caso use etiquetas de encabezado como las que se disponen en los lenguajes tipo _markdown_
* Todas las figuras deben tener una leyenda y deben ser referenciadas y explicadas en el cuerpo del texto del documento.
* Evitar repetir la misma información en varios sitios. En un informe técnico se debe intentar contar las cosas en un solo sitio salvo el resumen, introducción y conclusiones en donde es frecuente repetir información y, en caso de tener que repetir algo para aclarar la lectura del texto se debe poner una referencia al sitio principal donde se dan detalles del asunto en cuestión. Ejemplo: Como se explica en la Sección X.Y, el entorno de desarrollo que se usa en el proyecto es ZZZZ.

* Debe quedar clara, en cada bloque, la diferencia entre:
  * el proceso abstracto de gestión definido
  * la herramienta que da soporte e implementa  dicho proceso y cómo se usa dicha herramienta
  * la posible descripción de la instalación de dicha herramienta si es que fuera relevante y necesario. En muchos casos podría ser más práctico poner un vídeo y poner un enlace al mismo describiendo estos pasos.
  * evidencias de que ha seguido el proceso descrito con las herramientas descritas en su propio proyecto 
  * lecciones aprendidas si las hubiera. En este apartado se pueden poner reflexiones y lecciones aprendidas. Se hizo algo de una forma y se ha visto que, tal vez, hubiera sido mejor hacerlo de otro modo. 

En el proceso abstracto se define la norma de uso del proceso sin especificar nada concreto con respecto a una herramienta determinada (e.g. Git). En la parte de cómo dar soporte a ese proceso con una herramienta determinada se especifican detalles de cómo dar soporte al proceso abstracto con la herramienta. Por último, en las evidencias se deben enlazar a partes del repositorio de su proyecto donde se pueda ver que ha seguido los procesos y herramientas descritos. Recuerde que **Las herramientas son medios que dan soporte a un proceso, no son el proceso**.

* Pensar en todo momento que el documento debería ser comprensible por otros compañeros vuestros que no hayan hecho el 
trabajo. En muchos los casos esto no suele ser así y el documento suele dar por asumidos muchos conocimientos y  no pone referencias a dónde buscar más información.

# Apartados del documento 

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

## Resumen ejecutivo 
El objetivo de este proyecto es ampliar la funcionalidad de un proyecto educativo llamado decide, que consiste en una plataforma de voto electrónico. Este proyecto tiene el fin de poder acercar al alumno a trabajar con proyecto que se podrán encontrar en un futuro cercano cuando desempeñe su actividad laboral, así como tratar de enseñar al alumno los métodos básicos de gestión de incidencias y código fuente que se llevan a cabo durante un proyecto software. Para más información acerca del proyecto Decide consulte la siguiente página: https://github.com/decide-moltres/decide

### Alcance del proyecto

Para llevar a cabo este aprendizaje en concreto se nos ha asignado uno de los submódulos que forma Decide.
En concreto en este grupo hemos desarrollado en módulo de votación implementado, funcionalidad que se exigía en el pliego de la asignatura, así como funcionalidad extra que nos han pedido otros grupos que tenían otros submódulos de Decide, que deseaban hacer operaciones con el submódulo voting. Esta funcionalidad se caracteriza por implementar las elecciones de primarias, senado y presidenciales, así como ofrecer una API Rest de Voting y Political Parties para que el resto e los módulos puedan usar toda la información a través de la consulta de una url.

### Tecnologías empleadas

En proyecto se ha seguido desarrollándose en las tecnologías en los que fueron creados en un principio, por lo que para el desarrollo hemos continuado usando Python en su versión 3.6, en el framework Django, y como base de datos hemos usado Postgres. También hemos empleado otras tecnologías como Travis, Heroku, Codacy, que se explican en el apartado tattal


## Indicadores del proyecto



Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Pérez Barrera, Juan Luis](https://github.com/juanluisperez1) | -- | 10 | ZZ | 6 | 7 | Creación API Political Party 
[Aguza Barragán, Jose Manuel](https://github.com/Aguza5) | -- | 27 | YY | 5 | 14 | Creación de las Primary Elections 
[Ripoll Torejón, Pablo](https://github.com/PabloRT98) | -- | 24 | YY | ZZ | 10 | Creación de las Senate Elections 
[García Limones, Raúl](https://github.com/raugarlim) | -- | 19 | YY | 5 | 9 | Creación de las Presidenciales Elections y métedo de API de voting 
[Castro Cachero, Álvaro Juan](https://github.com/alvcascac) | -- | 7 | YY | 4 | 9 | Tipo de votación other, que incluyes repuestas yes/no auto generadas
**TOTAL** | --  | 90 | tYY | 20 | 49 | Implementación de las votaciones estipuladas en el pliego, añadiendo también una API para accerder a las votaciones 

  _**Anotación** en este apartado no hemos incluido las horas que cada miembro ha invertido en el proyecto puesto que consideramos que todos los miembros del equipo hemos invertido la misma cantidad de tiempo en cada una de las tareas que teniamos asignadas_
  
La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos

En este apartado citamos todos los equipos con los que hemos realizado la integración, cabe destacar que un principio intentamos realizar la integración continua con todos los módulos, pero por falta de comunicación, así como falta de la realización de nuestras peticiones, por su parte, no hemos podido integranos con el módulo de censo 

* Cabina(https://github.com/decide-moltres/decide-cabina-angular): Nos han realizado peticiones de una API para obtener las votaciones dado el id de un usuario parar ello le hemos facilitado una API para que pudieran ir probando  su desarrollo para ello desplegamos una versión del módulo voting en heroku en el cual se podía realizar llamdas a la API REST para hacer consultas consulta de los datos almacenados en Decide

* Visualización(https://github.com/decide-moltres/decide-visualizacion): Nos proporcionan los cambios en el repositorio general y nos intregamos con ellos a través de pull request

* Autenticación(https://github.com/decide-moltres/decide-Auth): Les hemos rrealizado unas series de peticiones, que nos han resuleto y nos las han commiteado directametne  anuestro repositorio puesto que eran imprecimdibles para seguir con el desarrollo de nuestro proyecto



### Descripción del sistema (1.500 palabras aproximadamente)
se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

### Visión global del proceso de desarrollo 

En el siguiente apartado se dará una visión de los procesos seguidos durante el transcurso del proyecto.

Cabe destacar primer que nuestro grupo en este caso Moltres, esta organizado de la siguiente forma, contamos con una organización en Github en la cual nos encontramos todos los miembros del equipo Moltres. 

En esta organización cada subgrupo dentro del equipo Moltres posee un repositorio, en el cual implementan incrementos funcionales de cada submódulo del proyecto Decide. Junto a esto también apreciamos un repositorio decide a parte, en el cual se tiene como proyecto base para realizar la fusión de todas las funcionalidades y realizar la integración continua.

En nuestro caso, tenemos un repositorio al cual denominamos Voting, donde desarrollamos incrementos funcionales del submódulo Voting.

 
A la hora de realizar un cambio, podemos destacar tres tipos de cambios, incremento de funcionalidad en nuestro módulo que no necesita de cambios en otros módulos, incremento funcional que requiere de otros incremento funcionales de otro módulo en cuestión, por ejemplo, en nuestro caso un cambio así sería el siguiente, el equipo de cabina nos pide al módulo votación que hagamos una pequeña llamada a la API en la cual nos devuelva un usuario dada una votación y el último tipo de cambio, sería un incremento funcional que necesita de cambios en otro submódulo de Decide, pero este submódulo no está asignado a nadie.

Todos los cambios comparten la misma fase inicial que consiste en una pequeña reunión entre los miembros del equipo para discutir la funcionalidad a implementar, y decidir si esa tarea se realiza o no, en el caso de que el incremento funcional requiera de varios módulos se realiza una pequeña reunión en todos los miembros de ambos y se decide si  se aprueba el cambio.

A continuación describimos las características de los diferentes cambios

*Incremento de funcionalidad en nuestro módulo que no necesita de cambios en otros módulos

Comenzaremos primero creando una issue en nuestro tablero de Github de nuestro repositorio de equipo, siguiendo las plantillas y convecciones estipuladas en el apartado Gestión de Incidencias y Gestión del Código Fuente. Una vez creada esa issue no se le puede asignar a ningún miembro del equipo y deberá ser aceptada por otro miembro del equipo, con el fin de poder verificar que la funcionalidad es una tarea asumible y tratar de evitar posibles errores futuros. Una vez la issue se encuentra en la columna de accepted ahí ya se le puede asignar a un miembro para esa tarea y que este comience a trabajar en ella. Cuando comience a trabajar en ella el miembro en cuestión deberá pasarla a la columna del tablero started, donde se encuentran las issues asociadas a tareas que han comenzado. 

Una vez el miembro tiene su tarea asignada, lo primero es estudiar si es una funcionalidad muy grande que va a requerir de la creación de una nueva rama en este caso la denominaremos featureXXX donde XXX es un nombre identificativo de la issue creada, (cabe resaltar que estas ramas se crean a partir de la rama develop, no de la rama master) o simplemente es un pequeño incremento funcional que se puede desarrollar en una de las ramas ya creadas. Una vez elegida ya la rama, el desarrollador realiza los cambios que requieran ese incremento funcional, mientras se realizan cambios pequeños que aporten en todo momento una versión correcta del proyecto el desarrollador podrá hacer commit según la guía de commits, utilizando las plantillas y asociándolas a la issue correspondiente, una vez que este finalice su tarea hará un push para reflejar sus cambios en el repositorio en remoto. Tras haber realizado el cambio la issue deberá ser traslada a la columna fixed, para posteriormente ser verificada por otro desarrollador y pasarla verified y cerrarla. En caso de que esa rama no requiera más cambios este desarrollador la fusionará con develop para llegar constatar sus cambios en la versión del proyecto de develop. Cuando encontremos en develop una versión estable del proyecto y todas a las ramas estén mergeadas y todo funcione correctamente se realizará un merge de la rama develop con la rama master. Para verificar este proceso de mergeo, se utilizan las herramientas de travis y codacy destacando que estas herramientas solo se utilizan en las ramas develop y master, una vez que hagamos un push a la rama de develop travis comenzará a hacer una build en la que instalará todas las dependencias del proyecto, correrá todos los test que aparecen en el proyecto así como realiza un coverage y se lo pasará a herramienta codacy para el posterior análisis del código.  Si este procedimiento ha realizado una build correcta... Finalmente, al mergear la rama develop con master se realizará el mismo procedimiento de Codacy y travis añadiéndole además el despliegue automatizado en heroku de la versión de master, además de esto cada push a la rama master se le asocia una reléase con el fin de tener un historial de versiones diferentes del módulo Voting siempre disponible. En el caso de que este no de una build verde se analizará el código en busca de los posibles errores, creando las issues que se considere necesarias para arreglar ese fallo hasta conseguir que este saque la build verde y poder seguir con el procedimiento normal. Una vez que tenemos la versión en la rama master y su etiqueta reléase asociada de manera estable, la mergeamos al repositorio común para poder tener integrados todos los módulos del proyecto Decide


*Incremento funcional que requiere de otros incrementos funcionales de otro módulo en cuestión.
 	
El procedimiento es exactamente al anterior excepto por pequeñas variaciones, entre ellas son el tablero donde se crea la issue en lugar de ser el nuestro personal es el tablero creado en el poyecto general de Decide, es entonces creamos la issues en el tablero en cuestión el equipo afectado decidirá si implentar la petición de cambio o no, en el caso de que decida implementar la petición este pasará esa issue a accepted, y seguirá con el procedimiento citado anteriormente.
En el caso de que no la acepte el equipo que propuso esa issue tendrá dos opciones implementar el cambio por si mismo, es decir tocar en ambos módulos el mismo equipo desarrollo, siguiendo la estrategia que encontramos más arriba, o finalmente descartar ese cambiar y no realizar la funcionalidad prevista.

A este matiz, se suma de que para que los grupos dispongan de esa funcionalidad existen dos maneras la citada anteriormente en la que el grupo que ha realizado la funcionalidad extra crea en el repositorio común a la que llama igual que su módulo y sube ahí la versión del proyecto con el cambio y os del módulo que la necesiten simplemente la mergean en su rama o bien también cabe la posibilidad de que esta parte sea muy necesaria y se vean los grupo involucrados a realizar un commit directamente al repositorio individual de cada submódulo.


*Incremento funcional que requiere de otros incrementos funcionales de otro módulo en cuestión, pero el grupo no está presente.

En este procedimiento de cambio cabe remarcar de a pesar de que influyan dos módulos diferentes, al no existir un equipo encargado de un submódulo, el cambio deberá ser realizado por el módulo que haya realizado esa petición de cambio. Siguiendo así los pasos estipulados en el primer punto de está sección

### Entorno de desarrollo (800 palabras aproximadamente)
debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Gestión de incidencias (1.500 palabras aproximadamente)
se describirá el proceso de gestión de incidencias que ha seguido en el proyecto. También deberá enlazar partes de su proyectos donde se evidencie que ha seguido ese proceso. 

La gestión de incidencias debería contener explícitamente dos apartados. Uno de cómo se han gestionado la incidencias internas y otro el cómo se han gestionado y se ofrece protocolo para gestionar las incidencias externas tanto las recibidas como las que se reporten a otros subsistemas. Las internas son aquellas incidencias relacionadas con el propio equipo, las externas son aquellas que se gestionan con el resto de equipos del proyecto.

Cuando una incidencia esté relacionada con un _commit_, señalar el _commit_ dentro de la propia incidencia y viceversa. 

Céntrese en los aspectos particulares de su proyecto en concreto:
* Guía de cómo y cuándo crear incidencias: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
* Plantilla(s) que ha usado para la gestión de incidencias
* Elementos de las incidencias: prioridad, estado, tipo, roles

En este apartado sería ideal que pudiera tener un ejemplo de una incidencia que haya gestionado y que haya dado lugar a un proceso de depuración y cómo, usando el proceso definido, pudo solventarla. 

### Gestión del código fuente (1.500 palabras aproximadamente)
se explicarán los procesos, técnicas y herramientas para la gestión del código del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Guía de cómo y cuándo hacer _commits_: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías. 
* _Usage model_ del repositorio: ¿cómo se gestiona el repositorio tanto del proyecto general como de su subproyecto?

### Gestión de la construcción e integración continua (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Proceso de integración continua que usa
* Herramientas que está usando para dar soporte a ese proceso
* Cuáles son los (al menos) 5 indicadores de calidad de los builds que ha utilizado para guiar su proceso. De detalles sobre este aspecto. 

### Gestión de liberaciones, despliegue y entregas (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto: 
* Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto
* Proceso definido para el despliegue
* Proceso definido para las entregas
* Política de nombrado e identificación de los entregables

### Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Este proyecto nos ha enseñado la importancia de realizar una integración continua desde el inicio, ya que, es muy difícil intentar integrarse con otros grupos, debido a los posibles conflictos que existan entre los distintos códigos. 

  También hemos aprendido a valorar la necesidad y la importancia de la comunicación entre nosotros mismo y con los demás grupos. Aunque cabe recalcar que, desde nuestro punto de vista, la comunicación y la involucración de algunos grupos en el proyecto no ha sido toda la que esperábamos ya que no todos han puesto de su parte para resolver problemas generales, como puede ser la realización de una plantilla común para los commit, o realizar la integración de funciones que les hemos pedido, pero no han llegado a darnos.

  Otro tema a destacar sería la importancia de empezar a trabajar con un proyecto realizado por otras personas y comenzar a entender todo el código ajeno y su forma de programar. En nuestro grupo concretamente, hemos tenido la dificultad añadida de que ninguno sabíamos programar en el framework de Django, por lo que tuvimos que realizar un autoaprendizaje más profundo para poder continuar con el proyecto. 

  Nos gustaría remarcar la utilidad que hemos visto en las herramientas de Travis y de Codacy, que nos han enseñado en las prácticas y que hemos utilizado para llevar a cabo la automatización de los test y la verificación de las métricas de nuestro código. Ambas tienen un gran potencial y el resumen con los distintos parámetros como el número de issues o el coverage son datos muy importantes que hemos agradecido saber. En nuestro proyecto hemos conseguido que los errores no hayan subido desde la referencia original del proyecto de wadobo.

  Como posible mejora para el año que viene, pensamos que los milestones de la asignatura no están muy bien organizados. Ya que dejan demasiada libertad durante el cuatrimestre y los estudiantes no son verdaderamente conscientes del trabajo que se debe realizar, ni de lo que supone realizar una integración con varios grupos a tal escala de complejidad ya que se incluyen distintos módulos con código y necesidades independientes. Además, están las jornadas a mitad del cuatrimestre, lo cual también ralentiza el avance del proyecto ya que muchas personas se centran en la organización de la misma y no tienen tiempo para dedicar al proyecto, por lo que se queda algunas semanas más estancado, lo que continúa retrasando la integración y las peticiónes de funcionalidad a otros grupos. Como posible solución, podría ser una buena idea adelantar la fecha del M2, ya que es ahí donde la gran mayoría de los grupos son conscientes de la carga de trabajo que deben hacer. Otra posible opción seria poner un nuevo milestone en una fecha intermedia entre el M1 y el M2, ya que entre ellos hay dos meses de diferencia y durante ese tiempo en el que no hay tanta presión, todos los grupos tienden a relajarse.

  Sobre las jornadas dejamos una referencia positiva, en nuestro grupo todos hemos sido del grupo solo de asistencia y hemos encontrado que las charlas y los talleres que se ofrecieron, fueron muy dinámicos y didácticos. Todos los ponentes consiguieron transmitir muy bien el tema tratado en sus charlas.

  Apoyamos la idea de seguir trabajando con GitHub como apoyo como sistema de gestión de proyectos y control de versiones de código. Hemos seguido aprendiendo a utilizarlo mejor y vemos el potencial que podrá tener en los futuros proyectos tanto académicos como laborales. 

  Finalmente, agradecemos también que dejen la libertad de que los propios estudiantes podamos elegir los porcentajes de la asignatura en función de la involucración que se desee dar a cada parte de la asignatura como son las jornadas, el examen y el proyecto.

**Posibles cambios futuros:**

1.  Una de las mejoras mas sencillas, seria traducir al ingles los comentarios que tenemos en nuestro codigo. Esto permitiria que todo el mundo fuera capaz de entenderlo y empezar a trabajar en el, al igual que nosotros hicimos con el codigo que nos dieron la empresa de wadobo.

2.  Una posible mejora del proyecto sería añadir una documentacion sobre los métodos de la API que hemos realizado, donde expliquemos los métodos que hemos creado y como pueden ser llamados. Algunos de los métodos que hemos creado son el método “put”, “créate”, “save”, “delete” y el método para listar todos los partidos o el de obtener un partido político en concreto. Cualquier usuario podría llamar a estos métodos para conseguir la información que le devolvería la API.

3.  Tambien se podría incluir la posibilidad de darle la opción al usuario de poder hacer el voto en blanco para todo los tipos de votaciones que hemos implementado. Actualmente, el sistema obliga al usuario a elegir una opción y no permite que el votante pueda expresar su disconformidad realizando el voto en blanco. Podría ser una buena implementación futura.

4.  Otra posible mejora acorde con el pliego que se propone en la wiki de EGC, seria implementar en nuestro sistema, el tipo de votaciones del congreso, las cuales no hemos llegado a realizar principalmente debido al número de datos que debíamos insertar y manejar para poder llevarlas a cabo y porque todos los miembros del grupo teníamos suficientes issues asignadas y a las que dedicarles el tiempo de trabajo.
