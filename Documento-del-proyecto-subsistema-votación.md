# Decide-Moltres-Votación
* grupo 1
* [ID de opera](http://opera.eii.us.es/egc/public/trabajo/ver/id/144): 144
* Curso escolar: 2019/2020
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3
## Miembros del equipo
* [Aguza Barragán, José Manuel](https://github.com/Aguza5 )
* [Castro Cachero, Álvaro Juan](https://github.com/alvcascac)
* [García Limones, Raúl](https://github.com/raugarlim)
* [Pérez Barrera, Juan Luis](https://github.com/)
* [Ripoll Torrejón, Pablo](https://github.com/PabloRT98)

## Enlaces de interés:
* [repositorio de código](https://github.com/decide-moltres/decide-votacion) 
* [sistema desplegado, solo módulo votación](http://decidemoltres-votacion.herokuapp.com/)

    * Admin username: admin

    * Admin contraseña: admin1234567890
* [sistema desplegado decide-moltres](https://egc-decide-moltres.herokuapp.com/)

    * Admin username: decide-moltres

    * Admin contraseña: egc-decide-moltres201920

# Apartados del documento 

## 1. Resumen ejecutivo 
El objetivo de este proyecto es ampliar la funcionalidad de un proyecto educativo llamado decide, que consiste en una plataforma de voto electrónico. Este proyecto tiene el fin de poder acercar al alumno a trabajar con proyecto que se podrán encontrar en un futuro cercano cuando desempeñe su actividad laboral, así como tratar de enseñar al alumno los métodos básicos de gestión de incidencias y código fuente que se llevan a cabo durante un proyecto software. Para más información acerca del proyecto Decide consulte la siguiente página: https://github.com/decide-moltres/decide

### 1.1 Alcance del proyecto

Para llevar a cabo este aprendizaje en concreto se nos ha asignado uno de los submódulos que forma Decide.
En concreto en este grupo hemos desarrollado en módulo de votación implementado, funcionalidad que se exigía en el pliego de la asignatura, así como funcionalidad extra que nos han pedido otros grupos que tenían otros submódulos de Decide, que deseaban hacer operaciones con el submódulo voting. Esta funcionalidad se caracteriza por implementar las elecciones de primarias, senado y presidenciales, así como ofrecer una API Rest de Voting y Political Parties para que el resto e los módulos puedan usar toda la información a través de la consulta de una url.

### 1.2 Tecnologías empleadas

En proyecto se ha seguido desarrollándose en las tecnologías en los que fueron creados en un principio, por lo que para el desarrollo hemos continuado usando Python en su versión 3.6, en el framework Django, y como base de datos hemos usado Postgres. También hemos empleado otras tecnologías como Travis, Heroku, Codacy.


### 1.3 Indicadores del proyecto



Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Pérez Barrera, Juan Luis](https://github.com/juanluisperez1) | -- | 13 | 391 | 6 | 8 | Creación API Political Party 
[Aguza Barragán, Jose Manuel](https://github.com/Aguza5) | -- | 29 | 422 | 5 | 14 | Creación de las Primary Elections 
[Ripoll Torejón, Pablo](https://github.com/PabloRT98) | -- | 27 | 957 | 6 | 10 | Creación de las Senate Elections 
[García Limones, Raúl](https://github.com/raugarlim) | -- | 20 | 354 | 5 | 9 | Creación de las Presidenciales Elections y métedo de API de votings per user 
[Castro Cachero, Álvaro Juan](https://github.com/alvcascac) | -- | 10 | 205 | 4 | 9 | Tipo de votación other, que incluyes repuestas yes/no auto generadas
**TOTAL** | --  | 99 | 2329 | 26 | 50 | Implementación de las votaciones estipuladas en el pliego, añadiendo también una API para accerder a las votaciones 

  _**Anotación** No se ha hecho un conteo de horas por cada miembro, pero por decisión unánime acordamos que todos hemos hecho en conclusión un trabajo equitativo en el proyecto por lo que aceptamos tener todos la misma calficiación._
  
La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### 1.4 Integración con otros equipos

En este apartado citamos todos los equipos con los que hemos realizado la integración, cabe destacar que un principio intentamos realizar la integración continua con todos los módulos, pero por falta de comunicación, así como falta de la realización de nuestras peticiones, por su parte, no hemos podido integranos con el módulo de censo 

* Cabina(https://github.com/decide-moltres/decide-cabina-angular): Nos han realizado peticiones de una API para obtener las votaciones dado el id de un usuario parar ello le hemos facilitado una API para que pudieran ir probando  su desarrollo para ello desplegamos una versión del módulo voting en heroku en el cual se podía realizar llamdas a la API REST para hacer consultas consulta de los datos almacenados en Decide

* Visualización(https://github.com/decide-moltres/decide-visualizacion): Nos proporcionan los cambios en el repositorio general y nos integramos con ellos a través de pull request

* Autenticación(https://github.com/decide-moltres/decide-Auth): Les hemos realizado unas series de peticiones, que nos han resuelto y nos las han commiteado directamente  a nuestro repositorio puesto que eran imprescindibles para seguir con el desarrollo de nuestro proyecto

## 2. Descripción del sistema
### 2.1 Sistema Decide

Decide es un sistema de voto electrónico educativo que implementa un sistema básico de votación electrónica con voto secreto y criptográficamente seguro punto a punto. Además, es un sistema modular y extensible basado en subsistemas (módulos).

Este sistema de software libre (código [https://github.com/wadobo/decide](aqui) ) aporta una implementación de referencia y permite su extensión en cualquier tecnología cumpliendo una API web básica.

Decide consta de 8 módulos independientes, los cuales no dependen de un lenguaje de programación y están conectados mediante APIs. Gracias a esto podemos distribuir la carga en diferentes máquinas y se simplifica a la hora de abordar una tarea concreta.

![Imagen de los modulos de decide](https://i.ibb.co/m63HKXd/Captura.png)

Como podemos observar en la ilustración, decide se divide en 8 módulos conectados entre ellos más un módulo base que se encarga de las funcionalidades comunes.

### 2.2 Descripción general de los módulos

A continuación, explicaremos a grandes rasgos en que consiste cada uno de estos módulos.

* **Authentication** (autenticación)

Permite la autenticación de los votantes.

* **Census** (censo)

Este módulo se encarga de guardar quién puede votar y quién ha votado.

* **Voting** (votación)

En este módulo se definen las votaciones (preguntas, opciones, tipo de voto, etc).

* **Booth** (cabina)

Booth se encarga de la cabina de votación en la que entrará el votante para emitir su voto.

* **Mixnet**

Éste módulo se encarga de la parte criptográfica. La mixnet sería una red de ordenadores (1 a n), los cuales generan una clave compartida para cifrar votos, por lo que solo se podrán descifrar los votos, una vez todas se pongan de acuerdo. En el recuento, el votante se desliga del voto, ya que cada autoridad realiza un barajado y se lo pasa a la siguiente, anonimizando el voto.

* **Postproc** (postproducción)

Realiza el postprocesado del voto, utilizando los resultados del recuento para generar un resultado coherente al tipo de votación.

* **Visualizer** (visualización)

Visualizador de datos. Parte de frontend en la que mostramos de la forma más visual posible los resultados obtenidos.

* **Store**

Se encarga de almacenar los votos cifrados.

Esta información sobre decide ha sido obtenida de la siguiente [wiki](https://github.com/EGC-Decide/locaste/wiki/Documentaci%C3%B3n-de-proyecto-subsistema-Autenticaci%C3%B3n#8-gesti%C3%B3n-del-c%C3%B3digo-fuente) 

### 2.3 Nuestro módulo, Votación

Una vez hemos echo un recorrido general por lo que es decide podemos entrar en materia y empezar a hablar de los incrementos y nuevas funcionalidades introducidas en este módulo.

### 2.4 Cambios introducidos

Primero vamos a comentar toda la nueva funcionalidad que se a introducido al módulo de votación y posteriormente analizaremos cada una de ellas:

_Nota_: cabe destacar que todos los cambios realizados están influenciados por el [https://1984.lsi.us.es/wiki-egc/index.php/Pliego_de_condiciones_del_proyecto_19-20](Pliego de condiciones) pero algunos cambios no son 100% fieles a él.

1. Se ha añadido una nueva entidad Political party (partidos políticos).

2. Se han introducido diferentes tipos de votaciones, los nuevos tipos introducidos son, cito textualmente al sistema que esta en ingles, presidential primaries (primarias de presidencia), senate primaries (primarias de senado), senate (senado), presidential (presidencial) y other (otro).

3. Se ha añadido una nueva respuesta tipo _GET_ para la _API_ de las votaciones. Esta devuelve todas las votaciones de un usuario.

4. Se ha creado una nueva _API_, la de los partidos políticos. Esta _API_ tiene las siguientes peticiones: _put_, _delete_, _get_one_, _list_all_ y el _post_

5. Se añadió la opción de crear una pregunta yes/no autogenerada.

6. Se añadió un método automático para generar votaciones del tipo presidential con los partidos políticos deseados.

### 2.5 Descripción y usabilidad de cada cambio

1. Para cumplir con el pliego decidimos crear una nueva entidad los partidos políticos (Political parties en el sistema), el acceso a los CRUD de esta entidad se encuentra en la parte de administrador `/admin` , concretamente dentro del apartado `voting`

![political party](https://i.ibb.co/q7jcJht/PP.png)

podemos ver los atributos de esta nueva entidad dándole a `add`:

![formulario PP](https://i.ibb.co/FHr1Vg9/PP2.png)

Esta entidad es una entidad simple en la que podemos destacar 3 restricciones a la hora de crearla:
-La primera: Solo un partido político puede tener el mismo name + acronym, para así evitar tener partidos políticos repetidos.
-La segunda: La imagen debe ser un link.
-La tercera: No se puede elegir un presidente de forma manual, es obligatorio hacer unas primarias de ese partido para elegirlo, cuando se realiza el recuento, automáticamente se selecciona el nuevo presidente.

2. Este apartado es el core de nuestros cambios ya que casi todos nuestros incrementos giran entorno a realizar los diferentes tipos de votaciones, vamos a realizar un recorrido por los diferentes tipos, ya que tienen diferentes restricciones y funcionalidades. Pero antes de esto cabe destacar que se han añadido nuevos atributos a la entidad voting, estos nuevos atributos son tipe: donde se indica el tipo de la votación, province: donde se indica de que provincia es la votación y political party: que indica de que partido político es la votación, no todos los atributos son necesarios en todos los tipos. Aquí se muestra una imagen de los atributos de la votación:

![](https://i.ibb.co/j8fBCvY/votacion.png)
![](https://i.ibb.co/bvmgs5H/votacion2.png)

una vez conocemos la estructura general de las votaciones podemos pasar a explicar los diferentes tipos:

**Presidential Primaries**

Este tipo tiene como objetivo crear una votación para elegir el presidente de un partido político. Una vez seleccionas este tipo en la votación se deben cumplir las siguientes restricciones:
-La votación debe tener partido político
-Las opciones de la votación deben ser usuarios del sistema, se introduce su username dentro del campo option:

![](https://i.ibb.co/SKJDXn6/primariasp.png)

Pero no puede ser cualquier usuario, este usuario debe tener un User profile (este es una nueva entidad que pedimos al equipo de autorización) y ese User profile debe tener relacionado el mismo partido político que la votación, además debe tener una edad de 18 años o más y en el employment un cargo de baron o presidente. Esto es así ya que solo los cargos altos de los partidos políticos pueden optar a ser presidentes, además los usuarios que decidan ser senadores no podrán optar a ser presidentes. Se muestra un ejemplo de User profile:

![](https://i.ibb.co/8PQj72y/user-Profile.png)

Para acabar con este tipo de votaciones remarcar que cuando una votación de este tipo finaliza y se realiza el recuento (stop y tally), automáticamente se hace presidente al ganador (se pone dentro del partido político y en su user profile, además se quita al anterior presidente si lo hubiera). Cabe destacar que si se da un empate se muestra un mensaje de que ha ocurrido un empate para informar al admin que uno de los ganadores empatados a sido seleccionado presidente, por si quieren realizar un desempate con otra votación.
![](https://i.ibb.co/cvTDnkb/empate.png)
  
**Senate Primaries**

Este tipo es muy similar al anterior por lo tanto solo se remarcarán las diferencias; cuando seleccionas una votación de tipo primaria de senado, las restricciones son las mismas lo único que cambia es que el usuario no puede ser presidente puesto que esto no es compatible según el pliego. La otra diferencia con las anteriores es que cuando la votación finaliza y es contada, se elige al ganador como senador, indicando esto en su user profile.

**Presidential**

Estas votaciones sirven para elegir al presidente de Españistán, el país para el cual se esta desarrollando el sistema. Las restricciones de esta votación son las siguientes: 
- No pueden tener un partido político ni una provincia relacionada puesto que son generales para todo el país.
- En las opciones de la votación solo se pueden incluir presidentes de los partidos políticos que se presenten a la votación. Por lo tanto estos usuarios deben haber sido elegido por un proceso de primarias presidenciales y ser el presidente de su partido actual.


**Senate**

Estas votaciones sirven para elegir a los senadores de Españistán. La elección se hace por provicina, es decir, se realiza una votación por cada provincia de Españistán, en nuestro caso Españistán tiene 3 provincias: Sevillistán, Cadistán y Huelvistán, y se elige un senador por cada provincia, en total habrá 3 senadores en Españistán, que serán los elegidos en las últimas votaciones de senado de cada provincia.

Las restricciones de este tipo de votación son:
- Estas votaciones deben tener una provincia asignada.
- Estas votaciones no pueden tener un partido político relacionado ya que son votaciones a nivel nacional.
- Al igual que las otras votaciones todas sus opciones deben ser usuarios del sistema y deben tener su user profile, y este debe tener un cargo de senador, es decir es senador de su partido y por lo tanto ha pasado un proceso de primarias de senado.
- Un partido político solo puede presentar a tres senadores a las elecciones de senado por lo tanto las opciones de estas votaciones solo pueden tener a 3 senadores de un partido (más otros 3 de otro, ect) para optar a ser senador de Españistán.
- Dentro de las opciones de estas votaciones la relación entre hombres y mujeres debe ser 1/2 o viceversa para fomentar la igualdad de géneros. Pero esta restricción finalmente no se pudo implementar por falta de tiempo, por lo tanto el sexo en el sistema actual no importa. 
- Los senadores en las opciones deben ser de la misma provincia que la votación, es decir en su user profile deben tener dicha provincia.


**Other**

Este tipo es el más libre de todos ya que permite cualquier tipo de pregunta y opciones, tiene el objetivo de preguntar cosas variadas. Además solo con este tipo de pueden usar las Yes/No questions.

3. Este cambio nació de una petición que nos realizó el módulo de cabina (se puede ver [aquí](https://github.com/decide-moltres/decide/issues/2)) y simplemente es una ampliación de la `API` de votación para realizar la petición usamos la siguiente URL: ./voting/user/?id=X donde la X es el id del user en cuestión. Ejemplo de petición:

![](https://i.ibb.co/QFKxNzM/Captura-API.png)


4. Implementamos una nueva `API `para los partidos políticos esta `API` tiene las siguientes peticiones: 
Para realizar un _put _o _delete _o _get_one_  -> ./voting/politicalparty/(pk_policalparty que quieras)

![](https://i.ibb.co/6y5tbHH/APIJL.png)

Para realizar un _list_all_ o un el _post_     -> ./voting/politicalparty

![](https://i.ibb.co/ScLQJyV/jl.png)

5. En las option de las question se puede seleccionar el checkbox que se ve en la imagen de abajo, si se selecciona este checkbox se crea una opción con Yes, y otra NO para así crear una yes/no question. Cabe destacar que se ignora las option que el usuario escriba y se sustituyen por yes/no
 
![](https://i.ibb.co/qWrZFQb/Alvaro.png)

6. Este método se puede llamar dentro de la vista de partidos políticos y lo que hace es crear una votación presidencial donde se presentan todos los partidos políticos seleccionados, siendo las opciones de esta votación sus presidentes actuales.
Aquí se crea:

![](https://i.ibb.co/VpZb35c/Raul.png)

Y este es el resultado:

![](https://i.ibb.co/KbVLNcp/seRAUL.png)
![](https://i.ibb.co/F5W7pSJ/RAUL2.png)

-CUIDADO: Si eliges a un partido que no tenga presidente aparecerá el siguiente error, puesto que todos los partidos que se presenten deben tener un presidente que será el que participará en la votación:

![](https://i.ibb.co/dJfVTcC/Captura.png) 


### 2.6 Relación con el resto de subsistemas

Nuestra nueva funcionalidad solo influye a dos subsistemas de los que tenemos en nuestro proyecto. Estos son Cabina y autorización.
 
* La relación con autorización  se da a través de la entidad User Profile, ya que toda nuestra funcionalidad está basada en ella, por eso mismo nos tuvieron que subir su condigo referente a esa parte a nuestro repositorio pues que es esencial para nosotros. La integración continua con este módulo fue ideal ya que les realizamos las peticiones y al poco tiempo las teníamos en nuestro repositorio integradas.

* La relación con cabina se basa en la API, ellos tiene un sistema de cabina aparte de decide, por lo tanto realizan llamadas a nuestro decide a través de la API. Ellos nos realizaron una serie de peticiones para aumentar dicha API y para adaptarla a nuestros cambios y nosotros las realizamos y subimos al repositorio común.

## 3. Visión global del proceso de desarrollo 

En el siguiente apartado se dará una visión de los procesos seguidos durante el transcurso del proyecto.

Cabe destacar primer que nuestro grupo en este caso Moltres, esta organizado de la siguiente forma, contamos con una organización en Github en la cual nos encontramos todos los miembros del equipo Moltres. 

En esta organización cada subgrupo dentro del equipo Moltres posee un repositorio, en el cual implementan incrementos funcionales de cada submódulo del proyecto Decide. Junto a esto también apreciamos un repositorio decide a parte, en el cual se tiene como proyecto base para realizar la fusión de todas las funcionalidades y realizar la integración continua.

En nuestro caso, tenemos un repositorio al cual denominamos Voting, donde desarrollamos incrementos funcionales del submódulo Voting.

 
A la hora de realizar un cambio, podemos destacar tres tipos de cambios, incremento de funcionalidad en nuestro módulo que no necesita de cambios en otros módulos, incremento funcional que requiere de otros incremento funcionales de otro módulo en cuestión, por ejemplo, en nuestro caso un cambio así sería el siguiente, el equipo de cabina nos pide al módulo votación que hagamos una pequeña llamada a la API en la cual nos devuelva un usuario dada una votación y el último tipo de cambio, sería un incremento funcional que necesita de cambios en otro submódulo de Decide, pero este submódulo no está asignado a nadie.


A continuación describimos las características de los diferentes cambios

* Incremento de funcionalidad en nuestro módulo que no necesita de cambios en otros módulos

Comenzaremos primero creando una issue en nuestro tablero de Github de nuestro repositorio de equipo, siguiendo las plantillas y convecciones estipuladas en el apartado Gestión de Incidencias y Gestión del Código Fuente. Una vez creada esa issue no se le puede asignar a ningún miembro del equipo y deberá ser aceptada por otro miembro del equipo, con el fin de poder verificar que la funcionalidad es una tarea asumible y tratar de evitar posibles errores futuros. Una vez la issue se encuentra en la columna de accepted ahí ya se le puede asignar a un miembro para esa tarea y que este comience a trabajar en ella. Cuando comience a trabajar en ella el miembro en cuestión deberá pasarla a la columna del tablero started, donde se encuentran las issues asociadas a tareas que han comenzado. 

Una vez el miembro tiene su tarea asignada, lo primero es elegir la rama donde va a realizar todos sus cambios, según el apartado Gestión del código fuente. Una vez elegida ya la rama, el desarrollador realiza los cambios que requieran ese incremento funcional, una vez que tenga todo el código listo lo commitea a la rama en cuestión, utilizando las plantillas y asociándolo a la issue correspondiente, una vez que este finalice su tarea hará un push para reflejar sus cambios en el repositorio en remoto. Tras haber realizado el cambio la issue deberá ser traslada a la columna fixed, para posteriormente ser verificada por otro desarrollador y pasarla verified y cerrarla. En caso de que esa rama no requiera más cambios este desarrollador la fusionará con develop para llegar constatar sus cambios en la versión del proyecto de develop. Cuando encontremos en develop una versión estable del proyecto y todas a las ramas estén mergeadas y todo funcione correctamente se realizará un merge de la rama develop con la rama master. Para verificar este proceso de mergeo, se utilizan las herramientas de travis y codacy destacando que estas herramientas solo se utilizan en las ramas develop y master, una vez que hagamos un push a la rama de develop, travis comenzará a hacer una build en la que instalará todas las dependencias del proyecto, correrá todos los test que aparecen, así como realizar un coverage y se lo pasará a herramienta codacy para el posterior análisis del código. Finalmente, si este procedimiento ha realizado una build correcta, se volverá a mergear la rama develop con master utilizando el mismo procedimiento de Codacy y travis añadiéndole además el despliegue automatizado en heroku, además de esto cada push a la rama master se le asocia una reléase con el fin de tener un historial de versiones diferentes del módulo Voting siempre disponible. En el caso de que este no de una build verde se analizará el código en busca de los posibles errores, creando las issues que se considere necesarias para arreglar ese fallo hasta conseguir que este saque la build verde y poder seguir con el procedimiento normal. Una vez que tenemos la versión en la rama master y su etiqueta reléase asociada de manera estable, la fusionamos al repositorio común para poder tener integrados todos los módulos del proyecto Decide.


**Incremento funcional que requiere de otros incrementos funcionales de otro módulo en cuestión.**
 	
El procedimiento es exactamente igual al anterior excepto por pequeñas variaciones, entre ellas son el tablero donde se crea la issue en lugar de ser el nuestro repositorio personal es en el tablero creado en el poyecto general de Decide-Moltres, entonces creamos la issues en el tablero en cuestión, el equipo afectado decidirá si implentar la petición de cambio o no, en el caso de que decida implementar la petición este pasará esa issue a accepted, y junto a esto se crearála issue en el repositorio individual de grupo que vaya a realizar el cambio, y posteriormetne se seguirá con el procedimiento citado anteriormente.

En el caso de que no la acepte el equipo que propuso esa issue tendrá dos opciones implementar el cambio por si mismo, es decir tocar en ambos módulos el mismo equipo desarrollo, siguiendo la estrategia que encontramos más arriba, o finalmente descartar ese cambio y no realizar la funcionalidad prevista.

A este matiz, se suma de que para que los grupos dispongan de esa funcionalidad existen dos maneras, la citada anteriormente, en la que el grupo que ha realizado la funcionalidad extra crea en el repositorio común una rama a la que llama igual que su módulo y sube ahí la versión del proyecto con el cambio y los del módulo que la necesiten simplemente la mergean en su rama o bien también cabe la posibilidad de que esta parte sea muy necesaria y se vean los grupos involucrados obligados a realizar un commit directamente al repositorio individual de cada submódulo.


**Incremento funcional que requiere de otros incrementos funcionales de otro módulo en cuestión, pero el grupo no está presente.**

En este procedimiento de cambio cabe remarcar de a pesar de que influyan dos módulos diferentes, al no existir un equipo encargado de un submódulo, el cambio deberá ser realizado por el módulo que haya realizado esa petición de cambio. Siguiendo así los pasos estipulados en el primer punto de está sección

## 4. Entorno de desarrollo (800 palabras aproximadamente)
Para la realización de nuestro proyecto, concretamente la creación de código, todos los miembros del equipo de desarrollo acordamos utilizar un entorno de desarrollo que fuera intuitivo, eficaz y fácil de usar. Así pues, decidimos usar Visual Studio Code.

<p align="center">
  <img src="https://jonmircha.com/img/notas/vscode.png">
</p>

Visual Studio Code es un editor de código fuente desarrollado por Microsoft para Windows, Linux y macOS. Incluye soporte para la depuración, control integrado de Git, resaltado de sintaxis, finalización inteligente de código, fragmentos y refactorización de código. También es personalizable, por lo que los usuarios pueden cambiar el tema del editor, los atajos de teclado y las preferencias. Es gratuito y de código abierto, aunque la descarga oficial está bajo software propietario requiriendo tus datos de uso del programa legalmente.

Para instalar Visual Studio Code y teniendo en cuenta que todos los miembros del equipo utilizan una máquina virtual en la cual está instalado Ubuntu 18.04 LTS, sería tan simple como dirigirse a la aplicación “Software de Ubuntu” y buscar nuestro gestor de código. Después, simplemente bastaría con realizar la descarga del mismo y esperar a que se instale debidamente.

Una vez se haya completado el proceso, abrimos el gestor y seguidamente (asumiendo que ya hemos realizado previamente la clonación del repositorio correspondiente a nuestro grupo y módulo) seleccionaremos la carpeta asociada a nuestro repositorio en local mediante la opción “Open Folder”. Podremos observar cómo aparecen todos los archivos de nuestro repositorio local en la paleta izquierda de la interfaz del programa. Seleccionando cualquiera de ellos podremos pasar a su visualización y/o edición.

Cabe destacar, de la misma manera, que Visual Studio Code dispone de una serie de plugins que, en función del lenguaje del archivo que estemos editando, nos ofrecerán facilidades en cuanto a la experiencia del usuario referida tanto a la visualización como a la edición del código.

Otro aspecto que nos ha llamado bastante la atención de este gestor de código es la inclusión del control integrado de Git (como se ha mencionado más arriba) y de la Terminal, lo cual nos ha resultado bastante beneficioso a la hora de tener a disposición los cambios realizados en los numerosos archivos a través de las diferentes versiones, así cómo poder invocar a ciertos comandos sin la necesidad de abrir una Terminal nativa (de Ubuntu en nuestro caso),

También sería idóneo destacar que uno de los miembros del grupo utilizó otro entorno de desarrollo (en algún momento puntual que se explicará a continuación), concretamente PyCharm.<br><br>

<p align="center">
  <img src="https://resources.jetbrains.com/storage/products/pycharm/img/meta/pycharm_logo_300x300.png">
</p>
<br><br>

PyCharm es un entorno de desarrollo integrado (IDE) utilizado en la programación informática, específicamente para el lenguaje Python. Está desarrollado por la empresa checa JetBrains. Proporciona análisis de código, un depurador gráfico, un compilador de test unitarios, integración con sistemas de control de versiones (VCSes), y soporta desarrollo web con Django así como Data Science con Anaconda.

PyCharm es multiplataforma, con versiones Windows, macOS y Linux. La Edición Comunitaria se publica bajo la Licencia de Apache, y también hay una Edición Profesional con características extra publicada bajo una licencia propietaria.

Una de las principales ventajas de este entorno de desarrollo es la completitud del mismo. Tiene un amplio abanico de funcionalidad y opciones que supera con creces a Visual Studio, aunque sí bien podría ser un poco más difícil su utilización.

El principal motivo por el que se usó dicho entorno fue para depurar variables que llegaban a una determinada vista (template hmtl), cosa que en Visual Studio sólo se podía hacer con clases escritas en Python.

Este entorno de desarrollo se emite en una serie de versiones y es obvio que la versión de pago ofrece una serie de características que la versión normal no. El punto a favor, en nuestro caso, es que la empresa JetBrains ofrece una licencia para la versión Pro del programa para estudiantes. Así pues, con una simple verificación en la página (para comprobar que eres estudiante) ya estaremos en disposición de adquirir la versión con todas las ventajas desbloqueadas de forma totalmente gratuita.

Para instalarlo, hay que seguir un proceso similar al de Visual Studio Code, solamente que al iniciar el programa deberemos iniciar sesión con nuestra cuenta asociada al correo corporativo de la Universidad de Sevilla para comprobar que tenemos una licencia válida para hacer uso de la versión Pro. 

## 5. Gestión de incidencias
### 5.1 Gestión de incidencias internas

Toda issue (a excepción de las épicas) debe estar etiquetada siguiendo el siguiente patrón:

**Ámbito Priodidad Estado Tipo** 

* Priodidad: P_High, P_Medium, P_Low

Indica la prioridad de la incidencia

* Estado: S_New, S_Rejected, S_Accepted, S_Started, S_Fixed, S_Verified

Indica el estado concreto en el que se encuentra la incidencia dentro de su ciclo de vida

* Ámbito: Documentation, Configuration, Feature, Test, Deployment

Indica el ámbito del proyecto en el cual está centrada la incidencia

* Tipo: Bug, Enhancement, Refactoring

Indica el tipo de issue

***

* Cualquier miembro del equipo de desarrollo puede crear una incidencia cuando quiera y sin condición previa alguna. Esta incidencia creada tendrá el estado New (además de las correspondientes etiquetas restantes), deberá asociarse a una milestone y si es posible, a una issue épica. Será otro miembro del equipo de desarrollo quien deba verificar que la issue tiene sentido llevarla a cabo, modificando su estado de New a Accepted, si la issue no tiene cabida temporal o contextualmente dentro del proyecto, podrá cambiar su estado a Rejected y finalmente cerrarla. Si se pasa a Accepted, cualquier miembro del equipo de desarrollo podrá asignársela y en el momento en el que comience a trabajar en ella deberá cambiar su estado de Accepted a Started. Cuando haya terminado de trabajar en esa issue, la misma persona que se encarga de desarrollarla cambiará su estado de Started a Fixed y será otro miembro del equipo de desarrollo quien deberá encargarse de revisar que el trabajo implementado relacionado con esa issue es válido para el proyecto. Cuando la persona encargada de la verificación de la issue, que debe ser alguien diferente al que la desarrolló, se haya cercionado de que lo implementado es correcto, podrá cambiar su estado de Fixed a Verified y finalmente cerrar la issue. 

* Las incidencias deben tener el alcance suficiente para que puedan ser desarrolladas por un solo miembro del equipo de desarrollo, siendo posible de forma muy puntual la participación de más de un miembro del equipo en una misma issue.
Cada incidencia también se asocia con un milestone según el momento para el que ésta tenga que estar finalizada. En nuestro caso, establecemos dos milestones, el primero se corresponde con el M2 mientras que el segundo con el M3.

* Definimos también un tipo especial de issue: las épicas. Consideramos una issue épica a aquella que engloba un requisito global y que se puede dividir en varias issues atómicas. A diferencia de la otras issues, éstas solo tienen asociada la etiqueta ‘EPIC’, y tampoco comparte el ciclo de estados de las anteriores, simplemente se crean y cuando se finalice, se cierra. Para que una issue épica se considere finalizada todas la issues asociadas a ella deben haber sido cerradas. Por ejemplo, una issue épica podría consistir en desarrollar la API, puesto que este requisito sería demasiado amplio, podría dividirse en varias issues: desarrollar la API de la entidad X, desarrollar la API de la entidad Y, hacer test unitarios de la API de la entidad X, hacer test unitarios de la API de la entidad Y… Por cada issue épica se creará una rama en el repositorio de nuestro módulo puesto que a priori las issues épicas representan funcionalidades disjuntas entre ellas.

* Tal y como se indica en la plantilla de commits, mediante la sentencia References: #idIssue, relacionaremos nuestros commits con su issue correspondiente.

* En nuestro repositorio del módulo también creamos un tablero en el apartado Projects de Github, en dicho tablero iremos colocando todas las issues y éstas se irán moviendo de columna en columna según su estado, otorgando así mayor visualización al ciclo de vida de las issues. El tablero, por consiguiente, está compuesto de las siguientes columnas: Rejected, New, Accepted, Started, Fixed, Verified y EPICS. Cada issue por tanto se colocará en su columna correspondiente según indique la etiqueta de su estado mientras que en la columna EPICS solo se colocarán las issues Épicas. El deber de mantener correlacionada las issues que hay en cada columna con su etiqueta estado que relegado a los miembros del equipo, pues técnicamente el cambio de la etiqueta estado y de columna en el tablero son independientes, pero contextualmente en nuestro caso deben llevarse a cabo a la vez. La práctica totalidad de las issues deben tener relacionada una issue Épica, pero excepcionalmente podrán crearse issues que no tengan relacionada una incidencia Épica ya sea por que son incidencias muy atómicas no englobables o porque su naturaleza no encaja con ninguna issue Épica ya existente y no es aceptable crear una Épica que solo va a tener relacionada una issue 

Definimos también varios tipos de plantilla a la hora de crear issues:

* **EPIC issue** (para incidencias épicas)

**Describe the points that this EPIC issue must fulfill:**

**Provide a link to an external link if its necessary** 

[Ejemplo de issue Épica](https://github.com/decide-moltres/decide-votacion/issues/15)

* **Bug report** (para incidencias de tipo bug)

**Whats steps will reproduce the problem?**

**What is the expected output?**

**What do you see instead?**

**What version of the product are you using?**

**Provide extra information**

[Ejemplo de issue de bug](https://github.com/decide-moltres/decide-votacion/issues/14)

* **Documentation** (para incidencias de documentos)

**Which document this issue refers to?**

**What this document is about of?**

**Provide an external link with extra information if you have it**

[Ejemplo de issue de documentacion](https://github.com/decide-moltres/decide-votacion/issues/30)

* **Feature request** (para el resto de incidencias)

**Describe the problem**

**Describe the solution you'd like**

**Do you have an external web with more information?**

**With which Epic issue is this issue related to?**

[Ejemplo de issue de feature](https://github.com/decide-moltres/decide-votacion/issues/19)

### 5.2 Gestión de incidencias externas
 La gestión de incidencias externas se ha llevado a cabo de forma parecida aunque más simple que la mecánica de las issues internas. Dentro de la organización, donde estamos todos los miembros del proyecto, creamos un [tablero](https://github.com/orgs/decide-moltres/projects/3) en el apartado Projects, en dicho tablero publicaremos las peticiones entre módulos que hagamos. Cada issue por tanto se corresponderá con una petición entre módulos. Estas issues tendrán como etiquetas los módulos relacionados con esa incidencia como se puede ver en el [ejemplo]( https://github.com/decide-moltres/decide/issues/2). Estas incidencias también tienen su propio ciclo de vida, pues tal y como se ve en el tablero, éste está compuesto de las columnas Rejected, To Do, In Progress y Done, que representan el estado actual de las incidencias que contenga, queda por tanto en responsabilidad del módulo receptor de la issue ir moviéndola de columna en columna según el estado en la que la incidencia se encuentre. Las incidencias externas pueden conllevar la creación de incidencias internas, por ejemplo, [esta](https://github.com/decide-moltres/decide-votacion/issues/9) incidencia interna se creó debido a [esta]( https://github.com/decide-moltres/decide/issues/2) incidencia externa.


## 6. Gestión del código fuente
**Herramientas**: Las herramientas que hemos utilizado para la realización de nuestro proyecto son las siguientes:
* Como IDE hemos utilizado _VS-code_ ya que es uno de los mejores IDE para pythom.
* Para controlar nuestras métricas hemos utilizado _codacy_ puesto que medía todas las métricas que necesitábamos.
* Para el despliegue en la nueve hemos usado heroku, un host gratuito que nos ofrece todo lo que buscamos.
* Como herramienta de control de versiones hemos utilizado _GitHub_, ya que es la mejor herramienta para esta tarea.
* La última herramienta que hemos utilizado es _travis_ y la usamos para la automatización, con ella podemos desplegar en heroku, lanzar los test y comprobar que todo está en orden al subir los archivos a GitHub.

**Técnicas**: Podemos dividir este apartado en 2 subapartados:

* **Organización externa** (referente a todos los módulos):

1. **Gestión de la organización**: Todos los miembros del proyecto Decide-Moltres estamos dentro de una organización, esta se llama [decide-moltres](https://github.com/decide-moltres). Dentro de dicha organización todos los miembros estamos divididos en equipos uno por cada módulo, por lo tanto hay 5 equipos; el equipo de votación, el equipo de cabina, el de autorización, el de visualización y el de censo. Además de esto dentro de la organización se creó un proyecto común para tratar la gestión de peticiones entre módulos (se detalla a continuación) . 

2. **Gestión de peticiones entre módulos**: En el proyecto general de la organización cada equipo de trabajo puede crear una petición para que otro módulo implemente una funcionalidad concreta. Cuándo dicha funcionalidad este lista hay dos posibilidades, o es una funcionalidad que puede esperar para ser integrada y se integra en el repositorio común (más adelante se detalla el uso de los repositorios) o es una funcionalidad que se necesita con urgencia y por lo tanto se integra directamente en el repositorio del equipo que realizó la petición (un ejemplo de eso se puede ver en la rama featurePrimaryElection, donde un miembro de autorización realizó commits para traernos código que necesitábamos). Los módulos involucrados en la petición llegarán a un acuerdo de cual de las dos formas utilizar.

3. **Gestión de los repositorios**: Dentro de nuestra organización existen dos tipos de repositorios, el común que solo es uno, y los repositorios individuales que pueden ser todos los que un equipo de trabajo necesite:
     
     * **Repositorios de los módulos**: En estos repositorios trabajan los miembros de un equipo de trabajo desarrollando sus incrementos, aunque como comenté anteriormente por integración continua se pueden dar commits en un repositorio de un modulo por un miembro de otro módulo. Cabe destacar que cada equipo tiene libertad para gestionar su repositorio como quiera, más adelante explicaré nuestra organización interna del repositorio, lo único unificado para los repositorios individuales es el nombre, ya que deben llamarse decide-_módulo_-_libre_. Para finalizar con este apartado destacar que solo el equipo de cabina tiene 2 repositorios individuales, esto es así porque usan dos lenguajes diferentes y los tienen separados, los demás módulos tienen 1.

     * **Repositorio común**: Aparte de los repositorios individuales, existe un repositorio más, el común a toda la organización. Este repositorio es un forck del proyecto [DECIDE](https://github.com/EGCETSII/EGC-1819-830). En él cada equipo de trabajo tiene creada una rama con el siguiente formato: decide-moltres-_nombre del modulo_, en esta rama los equipos suben sus incrementos una vez estén finalizados (los finalizaron en su repositorio), después cuando tengan el código revisando y con la funcionalidad correcta, en la rama ecide-moltres-_nombre del modulo_, los equipos subirán su versión a la rama develop mediante un pull request, esta pull request solo puede ser aceptada por un miembro de otro módulo o por el proyect manager de cualquier módulo. Finalmente cuando todo lo de develop esté integrado (todos los módulos han subido su funcionalidad final) se realiza otro pull request a master donde ya se tendrá la versión final de todos los equipos de trabajo.

* **Organización interna** (referente solo a nuestro módulo, el módulo de votación):

1. **Organización en nuestro repositorio**, decide-votacion:

En nuestro caso usaremos una modificación de _GitFlow _. Esta modificación consiste en crear los siguientes tipos de ramas:

*Master -> Rama creada por defecto en la cual tendremos la última versión del código 100% funcional, revisado, depurado y pasando todas las pruebas, es decir será la última release, puesto que cada vez que se suba código a esta rama se creará una release, pero solo en caso de que travis nos genere una buena build.

FeatureX -> Habrá varias ramas de este tipo una por cada épica (si quiere información sobre nuestras épicas diríjase al apartado de gestión de incidencias), en ellas se realizarán la mayoría de commits y cada una de estas ramas serán utilizada para ir incrementado una funcionalidad en concreto que estará definidas en sus correspondientes epicas. Cuando esta funcionalidad este lista se pasará a la rama develop medienta un merge.

Develop -> Rama a la cual se irán uniendo las ramas de feature cuando tengas un incremento de funcionalidad sustancial de la funcionalidad que están implementando en dicha rama (incluyendo test). Esta rama tiene como funcion integrar todas las features y solucionar los posibles errores que surjan al integrar. Cuando se tenga una versión que pase los test, no tenga bugs y cumpla la funcionalidad requerida para hacer una release, entonces se subirá a master y se hará la release. En las reuniones del equipo de trabajo se decidirá cuando es conveniente hacer una nueva release.
Excepcionalmente los commits de las issues que no tengan ninguna issue épica relacionada también serán en esta rama.

**Política de commits**: En este apartado se comentará como y cuando se realizan los commits en nuestro proyecto. Diferenciamos dos tipos:

**Política interna** (referente solo a nuestro módulo, el módulo de votación):

En nuestro repositorio se realizarán principalmente los commits a las ramas de feature, estos commits se ejecutarán cuando se tenga un incremento  para una issue, adicionalmente, se pueden realizar commits directamente en la rama de develop para solucionar errores de integración en los merge que se realicen desde una rama de feature a la rama develop o para realizar gestiones e configuración. Excepcionalmente se podrá realizar algún commit a la rama master si se ha descubierto algún problema en esta rama pero en teoría esto no debe ocurrir ya que en develop se deben solucionar todos los problemas, los únicos commits planificados a master son los commits de configuración de archivos tales como travis, setings, ect.
 
Todos los commits realizados serán atómicos y siempre irán relacionados con una issue asociada a una persona, estos commits harán un incremento significativo a dicha issue.

Formato de los commits:

<Type>:  subjet

Body

Footer

**TYPE / TIPO**: El tipo es contenido en el titulo y puede ser de alguno de los siguientes casos:

feat: Se añade una nueva característica.
confing: Cambia la configuración del proyecto.
fix: Se soluciono un bug.
doc: Se realizaron cambios en la documentación.
style: Se aplico formato, comas y puntos faltantes, etc; Sin cambios en el código.
refactor: Calefactorio del código en producción.
test: Se añadieron pruebas; Sin cambios en el código.
intr: Se añade esta etiqueta para los commits del repositorio general para hacer commits de integración continua

**SUBJECT / ASUNTO**: El asunto no debe contener más de 50-69 caracteres para cumplir con la estética de GitHub web. Este debe iniciar con una letra mayuscula y no terminar con un punto. Debemos ser imperativos al momento de redactar nuestro commit, es decir hay que ser objetivos y muy importante tenemos que escribirlos en Ingles.

**BODY / CUERPO**: No todos los commits son lo suficientemente complejos como para necesitar de un cuerpo, sin embargo es opcional y se usan en caso de que el commit requiera una explicación y contexto. Utilizamos el cuerpo para explicar el ¿Que y Porque? de un commit y no el ¿Como? Al escribir el cuerpo, requerimos de una linea en blanco entre el titulo y el cuerpo, ademas debemos limitar la longitud de cada linea a no mas de 72 caracteres.

**FOOTER / PIE**: El pie es opcional al igual que el cuerpo, pero este es usado para el seguimiento de los IDs con incidencias (issues).
Poner el ID de las issues de una o varias de las siguiente forma:
References: #123 -> influye a esa issue 

_nota_: se ha creado una plantilla para los commits que puede ser encontrada en la rama documentos de este repositorio, tiene el nombre de _.gitmessage_

* Como excepción a esta estructura tenemos los commits que se generan después de un merge, estos commits seguiran la estructura por defecto que da github en la cual solo hay subjet que será como este: Merge branch 'X' into X


* **Política externa** (referente a todos los módulos, repositorio general):

Los commits ha este repositorio se realizarán a las ramas de cada módulo, en ellos los módulos subirán sus incrementos, estos commits pueden no ser atómicos ya que ya se detallan todos los commits atómicos en el repositorio de cada módulo.
Adicionalmente a estos commits se pueden realizar commits a la rama develop para solucionar errores en la integración continua o para modificar archivos de configuración. En cuanto a los commits a la rama master siguen la misma política que nuestro repositorio.
Finalmente el formato de cada commit será el que cada módulo vea conveniente, en nuestro caso seguimos exactamente la misma estructura y formato que nuestros commits internos 

## 7. Gestión de la construcción e integración continua
Vamos a usar una aproximación al proceso de integración conocido como “continuous Integration”, adaptado a las necesidades de la asignatura y de los grupos que tenemos, porque consideramos que es la forma más óptima de seguir el proceso de integración ya que este método ataca los problemas desde la raíz y no los deja para el final cuando ya son demasiado grandes y difíciles de depurar.
Si hacemos un cómputo general de todo el proyecto, algunas características sobre las que hacer referencia en base al proceso de integración que seguimos serían las siguientes: 
1. 	Somos cinco **grupos** de trabajo en total, como hemos comentado ya en apartados anteriores, cada grupo se encarga de una de las siguientes zonas de trabajo: Autorizacion(Auth), Cabina(Booth), Censo, Visualizacion(Visualizer), Votación(Voting). Existe un repositorio general de trabajo llamado decide-moltres y aparte, por grupo existe un repositorio, en el que se realizara el código referente a su zona de trabajo comentada anteriormente. La organización de los mismos depende de la decisión del grupo a cargo. En resumen, nosotros realmente contamos con dos repositorios, el general donde haremos el pull request para subir el código, y un repositorio propio donde iremos actualizando el proyecto con las nuevas funcionalidades.
2.	Tenemos los **build** automatizados gracias a la funcionalidad de la herramienta enseñada en las prácticas conocida como Travis. En nuestro grupo hemos decidido que solo ejecutaremos Travis cuando hagamos un commit a la rama master o a la rama develop de nuestro repositorio, ya que consideramos que las otras ramas que se crean a lo largo del proyecto son experimentales y que son para investigar cómo realizar nuevas funcionalidades para el proyecto, por lo que no es necesario que se corran las pruebas cada vez que se realice un commit en estas ramas. Sin embargo, si necesitamos hacerlo en la rama develop, ya que esta rama es la rama previa a la rama master y en ella si es conveniente que todo el código que hagamos commit este sin ningún tipo de error. Por supuesto, en la rama master también deben ejecutarse estos build para verificar que todo funciona correctamente. Estos builds pasaran una serie de test que tenemos preparados para verificar que no existe ningún error. 
3.	Relacionado con los **commit** y la dinámica que sugiere el proceso de integración, no hemos podido seguir la dinámica de hacer un commit a la rama principal una vez al día ya que no contábamos con la funcionalidad o el código necesario para ello. Sin embargo, los días que no hacíamos ningún commit, nos encargábamos de investigar cómo manejar correctamente las herramientas que nos enseñaban en las prácticas o investigar cómo realizar una nueva funcionalidad nueva para el proyecto. Evidentemente, si no conseguimos terminar correctamente la nueva funcionalidad no íbamos a hacer un commit de código que no estuviera terminado. Esto ha sido otra de las razones por las que no podíamos hacer commit diarios.
4. **Versionado**: Vamos a utilizar tres variables, la “X”: representa cambios sustanciales en funcionalidad; la “Y”: representa cambios menores en funcionalidad y se irá incrementando cada vez que hagamos una build en master; y la variable “Z”, representa un cambio mínimo que no afecta a la funcionalidad, estas versiones no son necesarias implementarlas o integrarlas con los demás grupos.
5.	Relacionado con **Heroku**: si estamos en la rama master, gracias nuevamente a Travis, lo hemos configurado para que se despliegue en Heroku automáticamente y podamos ver una versión real de cómo va nuestro proyecto corriendo en la web. 
6.	**Organización con otros grupos**: Este proceso se explica correctamente en el apartado descripción del sistema.
7.	Hemos seguido la **metodología** de Github Flow para desarrollar nuestro proyecto, donde hemos creado diferentes ramas, como puede ser la rama featureAPI, la rama featurePresidentialElections, entre otras, para desarrollar y probar las nuevas funcionalidades y características que queríamos implementar. Para más información sobre este apartado, véase el apartado de gestión de código fuente.
8.	Indicadores de calidad: En el proyecto usaremos las herramientas conocidas como Codacy, vinculadas con la herramienta Travis, para automatizar las pruebas y para hacer nuestro código más entendible.
En concreto, Codacy es una herramienta que nos ayuda al control de la deuda Técnica y a mejorar la calidad y producción de nuestros equipos de desarrollo, revisando autimaticamente el estilo de nuestro código. Su lema es: revisa menos, haz el merge más rápido. 

Para que Codacy dé el visto bueno al código del que haremos el commit, lo hemos configurado para tener estos indicadores de calidad de los builds que comentaremos a continuación, la mayoría de los indicadores que hemos elegido nos ayudan a escribir un código sin redundancias y más limpio y amigable para una persona externa al mismo, estos indicadores son: 
-	wildcard-import (W0401)
-	multiple-imports (C0410)
-	useless-return (R1711)
-	unused-variable (W0612)
-	unused-wildcard-import (W0614)
-	unused-import (W0611)
-	unreachable (W0101)
-	unused-argument (W0613)
-	self-assigning-variable(w0127)
-	wrong-spelling-in-comment (C0401)

Por ejemplo, el indicador multiple imports, nos avisaría si tenemos multiples imports en una misma línea; el indicador unreachable, se usa cuando hay algún código detrás de una declaración "return" o "raise", a la que nunca se accederá. Estos entre otros son algunas de las funciones de los indicadores que como hemos comentado nos ayudara a tener un mejor código.

Debido a las limitaciones que hemos encontrado en el historial de codacy, el cual solo nos enseña commits de hasta un día de antigüedad, no podemos realizar el estudio exhaustivo que pensabamos haber hecho. No podremos ver exactamente en que commits hemos conseguido reducir las issues o aumentar el coverage pero al menos podemos realizar una comparativa de las estadísticas y las métricas del proyecto de decide original, y nuestro proyecto final subido a master.

Cuando empezamos el proyecto teníamos una métrica de 61 issues(debido al código por defecto que tenemos de wadobo), y un certifica de clasificación B.
![](https://i.ibb.co/jWq3DKT/61-issues-bueno.png)


Clasificacion “B” del repositorio:
![](https://i.ibb.co/jkswcBK/certificado-B-bueno.png)


Actualmente, la versión final del proyecto cuenta con 57 issues, un coverage del 86%, el cual ya se considera óptimo, y una clasificación “A” del repositorio.
57 issues: Hemos reducido en cuatro el numero de issues, lo cual supone que hemos al tener que usar y modificar el código proporcionado por wadobo, hemos usado unas buenas métricas que nos han ayudado a elaborar un mejor código.
![](https://i.ibb.co/SsK3nJF/3.png)

Clasificacion A y un coverage del 86%: Hemos aumentado la clasificación general del repositorio y hemos obtenido un porcentaje bastante optimo en el coverage.
![](https://i.ibb.co/12SDHV9/2.png)
![](https://i.ibb.co/XV0V2sT/1.png)

En la siguiente imagen podemos ver el historial de nuestro repositorio con todos los commits que hemos ido realizando a lo largo del proyecto. Es una pena, como ya hemos comentado, que el historial este tan limitado pero no podemos hacer nada al respecto.
![](https://i.ibb.co/CMCxn02/Whats-App-Image-2020-01-12-at-21-45-52.jpg)
![](https://i.ibb.co/VqMsczs/Whats-App-Image-2020-01-12-at-21-43-34-1.jpg)

Por último, en esta imagen mostramos las estadísticas del ultimo commit que hemos realizado. Esta imagen refleja que tenemos +58 duplications, lo cual es un factor negativo, al crear mas funcionalidades, en algún momento hemos debido de duplicar ciertas líneas; -4 complexity, esto es bueno, pues hemos reducido la complejidad de nuestro codigo y finalmente hemos conseguido +7 de coverage, lo cual significa que ha aumentado la cobertura que tenemos con nuestros test.
![](https://i.ibb.co/TrpJzVg/Whats-App-Image-2020-01-12-at-21-43-34.jpg)

## 8. Gestión de liberaciones, despliegue y entregas
### 8.1 Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto

En cuanto al proceso definido para las liberaciones, estas siempre estarán enlazadas a una tag. Las tags hacen referencia a las distintas versiones del proyecto y están enlazadas con commits. Puede ver más información acerca de cómo administrar las liberaciones en **GitHub** [aquí](https://help.github.com/articles/creating-releases/). Si quiere obtener, de la misma forma, más información acerca del uso de las tags en **GitHub** puede consultar este [enlace](https://developer.github.com/v3/git/tags/).
Se puede ver un ejemplo de liberación (release) [aquí](https://github.com/decide-moltres/decide-votacion/releases/tag/v1.1).

La licencia elegida para el proyecto Decide-Moltres-Votacion es una licencia de tipo copyleft, en concreto la 
[AGPL 3.0](https://www.gnu.org/licenses/agpl-3.0.en.html). Esta licencia, entre otras cosas, especifica que el trabajo 
desarrollado a partir de código que esté bajo ella debe seguir teniendo la misma licencia. Por lo tanto, no podemos 
cambiarla ya que el proyecto parte de un fork de Decide que cuenta con una licencia de este tipo.

### 8.2 Proceso definido para el despliegue
Para todo lo que conlleva el proceso de despliegue y la automatización de las pruebas correspondientes a nuestro proyecto hemos usado la herramienta Travis con el objetivo de probar y desplegar nuestro código. Para configurar dicha herramienta, primeramente, tenemos que sincronizar nuestro perfil de GitHub, que contiene todos los repositorios (públicos) y seleccionar aquel que contiene todo el código perteneciente a nuestro proyecto. Para realizar dicha comunicación debemos especificar un archivo .travis.yml en el directorio base de nuestro proyecto que contendrá los parámetros necesarios para que cada vez que realicemos un push a nuestro repositorio remoto, la herramienta Travis comience a desarrollar un nuevo build en el que se comienzan a correr los tests correspondientes al código perteneciente de dicho push.

Dicho esto, y suponiendo que los tests se hayan ejecutado correctamente y, por tanto, hayamos obtenido una salida satisfactoria, se procederá a realizar los tests proporcionados por la herramienta de cobertura Codacy. De manera similar a como hacíamos en Travis, iniciamos sesión con GitHub para visualizar los repositorios disponibles a los cuales podemos aplicar la cobertura de código y seleccionamos el correspondiente a nuestro proyecto. Para automatizar este proceso con Travis, debemos obtener una API Key de Codacy, especificarla como variable de entorno en la herramienta Travis y añadir una serie de parámetros al archivo .travis.yml de manera que se automatice dicho proceso.

Si el build ha llegado a realizarse sin ningún tipo de error, procederemos a la última fase: el despliegue en Heroku.
Para desplegar nuestra aplicación en este hosting, es obvio que debemos crearnos una cuenta en dicha página e instalar de igual forma Heroku CLI para especificar una serie de parámetros referentes a nuestro proyecto en el hosting, como, por ejemplo, el repositorio remoto que corresponderá a nuestro código. En otros archivos como settings.py, runtime.txt y Procfile se debe especificar la dirección URL de nuestro proyecto desplegado en Heroku, la versión de Python que se usará en el hosting y ficheros propios con una configuración determinada del hosting que nos ocupa respectivamente.

Nuevamente y como en los casos descritos anteriormente, se añaden una serie de parámetros al archivo .travis.yml de manera que cuando todos los tests sean ejecutados correctamente, la aplicación procederá a desplegarse en Heroku con el código perteneciente al último commit de nuestro repositorio remoto.

Para más información sobre los procesos, métodos y parámetros utilizados, puede consultar los siguientes enlaces: <br>
[Travis calidad del código](https://1984.lsi.us.es/wiki-egc/index.php/Travis_calidad_de_c%C3%B3digo) <br>
[Gestión del despliegue: Heroku y Vagrant](https://1984.lsi.us.es/wiki-egc/index.php/Gesti%C3%B3n_del_despliegue:_Heroku_y_Vagrant) <br>
[Gestión de incidencias y integración continua completa](https://1984.lsi.us.es/wiki-egc/index.php/Gesti%C3%B3n_de_incidencias_y_integraci%C3%B3n_continua_completa)

### 8.3 Proceso definido para las entregas
En el caso de las entregas, los miembros del equipo deberán haber conformado una versión libre de fallos del proyecto, totalmente funcional o en su defecto, que la funcionalidad que implemente dicha versión a entregar actúe de la forma esperada.

Es de vital importancia seguir un proceso de verificación de manera que asegure que el producto cumple con los requisitos establecidos antes de ser entregado.

Una vez que se ha revisado de forma exhaustiva que el proyecto se ejecuta y que funciona como debiera, será el Project Manager (junto con el resto del equipo) el que se encargue de verificar la completitud de todos los archivos correspondientes a nuestro trabajo (además del código, los documentos propios de la Wiki), que podrán visualizarse en nuestro repositorio remoto.

Tras haber completado el proceso anterior, procederemos a cumplimentar el Formulario de Opera del Milestone que corresponda proporcionado por el profesorado de la asignatura.


### 8.4 Política de nombrado e identificación de los entregables

En cuanto a la política de nombrado e identificación que hemos seguido para las versiones de los entregables, el patrón utilizado será del tipo X.Y.Z. Donde:

* **X**: representa la versión principal del software, consistiendo en un conjunto de funcionalidades concretas que son recogidas y cubiertas en dicha versión.
* **Y**: representa funcionalidad menor cubierta en la versión de software entregada.
* **Z**: se modifica cuando hay revisiones de código ante fallos de la aplicación.
## 9. Ejercicio de propuesta de cambio

El cambio de votación que vamos a proponer es añadir un nuevo tipo de votación al módulo de votación.

1º Se crea la issue correspondiente a esa tarea y la coloca en la columna new. La issue al ser una issue que añadirá nuevas características al sistema deberá usar la plantilla feat y rellenar los diferentes campos que aparecen al seleccionar la plantilla.

2º Una vez esa issue esta en new, otro del miembro del equipo la pasará a la columna accepted si considerá que le cambio es apropiado, con el fin de que autorizar a realizar esa tarea.

4º Seguido a esto el desarrollador se asignará a la tarea y podrá moverla a la parte de started cuando este decida ponerse a trabajar en la issue en cuestión

5º El paso siguiente sería elegir la ramas, como en este caso la issue no tienen asociadas una épica, se realizan los commits a develop

6º Una vez sabemos ya en la rama en la cual vamos a desarrollar, realizamos un git pull para asegurarnos que en todo momento disponemos de la ultima versión del proyecto

7º Tras haber realizado el pull, nos disponemos a añadir la funcionalidad, abrimos el proyecto decide en visual Studio, en Open -> Open Folder y elegimos la carpeta wue contiene el proyecto decide. Ya comenzamos a desarrollar la funcionalidad, en concreto deberiamos tocar en el módulo de vonting al models.py y ahí que añadir un nuevo atributo al atributo tipe del modelo de voting.

8º Una vez que tenemos todo listo nos disponemos a probar la aplicación, primero eliminamos la base de datos y creamos una nueva para evitar problemas para ello ejecutamos la siguiente secuencia de comandos.

  sudo su - postgres
  psql -c "drop database decide"
  psql -c "create database decide owner decide"
  
 9º Tras haber eliminado y creado la base de datos, usa el python3 ./manage.py migrate para aplicar las migraciones, tras esto podemos cargar opcionalmente la base de datos si es necesario con python3 ./manage.py loaddata DecideDB.json para popular la base de datos.
 
 10º Una vez realizado el paso anterior, probamos que la aplicación en local python3 ./manage.py runserver, y entramos en el navegador y ponemos localhost:8000/admin, nos logueamos con user1 password:decide2020, datos que se encuentren en loaddata, en el caso que no hagamos en loaddata añadimos un administrador ejecutando el siguiente comando python3 ./manage.py createsuperuser
 
 11º Clickamos en votings, le damos a add voting y procedemos a añadir una votación y completar el ciclo de votación por completo
 
 12º Una vez comprabado que funciona todo correctamente, antes de subir a la rama develop ejecutamos los test para asegurarnos del funcionamiento python3 ./manage.py test
 
 13º Una vez conseguido el output adecuado nos disponemos a añadir estos cambios al repositorio en remoto
 
 14º Configuramos la plantilla de git que está estipulada, para ello usamos el comando git config commit.template PATH
 
 15º Para realizar el paso anterior añadimos los cambios del stage area con git add <nombredelarchivo> y posteriormente se commitean con git commit y rellenamos todos los campos que apracen la plantilla indicado en el header feat: Add voting new tipe, describiendo en el body el cambio realizado y finalmente haciendo referencia a la issue que afecta al cambio #nº_de_la_issue_creada_anteriormente
  
 16º Tras es usamos ctrl+O, seguido de entern a continuación usamos ctrl+x
 
 17º Pusheamos a la rama develop y ya tenemos nuestros cambios en el repositorio en remoto. Es entonces cuando comienza la build en travis cli que pretende realizar un build para volver que todo esta de acuerdo a lo establecido, a esto se suma que pasamos nuestra tarea del tablero de started a fixed, puesto que la tarea esta ya realizada.
 
 18º Otro desarrollador comprueba la funcionalidad hecha y la pasa a la columna verified
 
 19º Si todo lo anterior ha sido correcto el desarrollador merge de la rama develop a master, asociandole la release correspondiente si fuera necesaria
 
 20º Una vez que realicemos push a master, se volverá a realizar una build de travis identica a la que se realizó en develop, solo que en esta también se le añade el despliegue automático en heroku
 
 21º Una vez realizado todos los paso anteriores procedemos, a loguearnos en heroku usuario:admin   password:admin1234567890, en la url http://decidemoltres-votacion.herokuapp.com/


## 10. Conclusiones y trabajo futuro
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
