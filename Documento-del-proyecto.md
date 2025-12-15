# CarHub  
* Grupo 1  
* Curso académico: 2024/2025  
* Asignatura: Evolución y gestión de la configuración  

## Miembros del grupo
Cobos García, Fernando  
Escudero Aldana, David  
Oria Arenas, Jesús  
Pérez Fernández, Ibai  
Robles Borrego, Adrián  
Sabido González, Francisco Manuel  

---

## Indicadores del proyecto

Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item | Dificultad
--- | --- | --- | --- | --- | --- | --- | ---
Cobos García, Fernando | 50 | 13 | 6187 | 10 | 5 | #105 | Low
Escudero Aldana, David | 50 | 19 | 3228 | 21 | 6 | #89, #92 | High, Medium*
Oria Arenas, Jesús | 50 | 22 | 2135 | 17 | 10 | #103, #92 | Mandatory, Medium*
Pérez Fernández, Ibai | 50 | 28 | 19102* | 16 | 6 | #104, #99 | Mandatory, Medium
Robles Borrego, Adrián | 50 | 10 | 1146 | 8 | 5 | #69 | Low
Sabido González, Francisco Manuel | 50 | 62 | 6187 | 6* | 6 | #91 | High
**TOTAL** | **300** | **154** | **37985** | **78** | **36** | **8** | **2Low, 2Medium, 2High, 2Mandatory**

*Medium: Realizamos la tarea entre dos compañeros.  
*6: 6 test hechos y 6 saltados.  
*19102: Hizo el first commit.

---

## Integración con otros equipos
No hemos realizado integración con otros equipos.

---

## Resumen ejecutivo

El proyecto CarHub consiste en el desarrollo de una aplicación web cuyo objetivo principal es facilitar la gestión de datasets relacionados con el ámbito del automóvil. La idea central del sistema es ofrecer un punto de encuentro donde los usuarios puedan subir, consultar, descargar y gestionar conjuntos de datos de forma organizada, añadiendo además información relevante que permita comprender mejor su contenido y reutilizarlos en otros trabajos o proyectos.
A lo largo del desarrollo, CarHub se ha planteado como una plataforma orientada principalmente a usuarios técnicos, investigadores o estudiantes que trabajan con datos estructurados y modelos relacionados con coches. Por este motivo, el sistema no se limita únicamente al almacenamiento de archivos, sino que incorpora funcionalidades adicionales como la gestión de usuarios, el control de accesos, el registro de descargas y visualizaciones, y la validación de determinados tipos de ficheros. De esta forma, se busca aportar valor añadido frente a una simple solución de almacenamiento.
Desde el punto de vista funcional, el sistema permite a los usuarios registrarse e iniciar sesión, gestionar su perfil personal y operar sobre los datasets disponibles considerándose su rol dentro de la plataforma. Cada dataset puede estar asociado a distintos metadatos que describen su contenido, como título, descripción, etiquetas o información adicional relevante. Además, el sistema registra acciones importantes, como descargas o visitas, lo que permite disponer de una mínima trazabilidad sobre el uso de los datos publicados.
En cuanto a la parte técnica, CarHub se ha desarrollado como una aplicación web basada en Flask, siguiendo una arquitectura modular. El proyecto se organiza en distintos módulos independientes, como autenticación, perfiles de usuario, datasets, exploración y validación, lo que facilita la comprensión del código y su mantenimiento. Esta separación permite que cada parte del sistema tenga responsabilidades claras y que los cambios futuros puedan abordarse de forma localizada, sin afectar al resto de la aplicación.
La persistencia de la información se gestiona mediante una base de datos MariaDB, utilizando SQLAlchemy. Para el control de versiones del esquema de la base de datos se ha empleado Alembic junto con Flask-Migrate, lo que ha permitido gestionar la evolución del modelo de datos a lo largo del proyecto. Durante el desarrollo se han creado múltiples migraciones para reflejar cambios en las tablas, nuevas relaciones y ampliaciones funcionales, lo que ha supuesto un aprendizaje importante en la gestión de bases de datos reales en proyectos colaborativos.
Uno de los aspectos más relevantes del proyecto ha sido precisamente la gestión de estas migraciones. Al trabajar varias personas en paralelo, han surgido situaciones habituales en proyectos reales, como conflictos entre migraciones o múltiples ramas activas. Resolver estos problemas ha permitido al equipo entender mejor cómo funciona el sistema de versiones de Alembic y la importancia de mantener una estructura coherente y bien controlada del historial de cambios.
En el ámbito de la seguridad, CarHub incluye un sistema de autenticación basado en usuarios y contraseñas, junto con la gestión de sesiones. Además, se han sentado las bases para la incorporación de mecanismos adicionales, como la autenticación de doble factor, con el objetivo de mejorar la protección de las cuentas de usuario. Aunque no todas estas funcionalidades se han explotado al máximo, el sistema queda preparado para ampliaciones futuras en este sentido.
El proceso de desarrollo se ha apoyado en el uso de Git y GitHub como herramientas principales de control de versiones y trabajo en equipo. El repositorio del proyecto refleja la evolución del sistema mediante commits frecuentes, ramas de desarrollo y resolución de incidencias. Este enfoque ha permitido coordinar el trabajo del equipo, repartir tareas y mantener un seguimiento claro de lo que se iba implementando en cada momento.
Asimismo, se han desarrollado pruebas unitarias para verificar el correcto funcionamiento de algunas partes clave del sistema, especialmente en el módulo de autenticación. Estas pruebas han ayudado a detectar errores durante el desarrollo y a asegurar que ciertos cambios no rompían funcionalidades existentes. También se han realizado pruebas para cada funcionalidad de selenium y de locustfile. Aunque el sistema de testing puede ampliarse en el futuro, supone una base importante para mejorar la calidad del software.
En conjunto, el proyecto CarHub no solo da lugar a una aplicación web funcional, sino que también representa un ejercicio práctico de desarrollo de software en equipo. A lo largo del trabajo se han abordado problemas reales relacionados con la arquitectura, la base de datos, el control de versiones y la gestión del cambio. Todo ello ha permitido aplicar de forma práctica los conocimientos adquiridos durante el curso y entender mejor cómo se desarrolla y mantiene un sistema software de tamaño medio.
Como resultado final, CarHub ofrece una base sólida sobre la que seguir construyendo en el futuro, incorporando nuevas funcionalidades, mejorando la experiencia de usuario y ampliando las capacidades del sistema. El proyecto cumple los objetivos planteados inicialmente y sirve como demostración del trabajo realizado por el equipo tanto a nivel técnico como organizativo.

---

## Descripción del sistema

El sistema desarrollado, CarHub, es una aplicación web orientada a la gestión de datasets relacionados con el ámbito del automóvil. La idea principal del proyecto es centralizar en una única plataforma todo lo necesario para subir, organizar, consultar y reutilizar conjuntos de datos, evitando que estos se queden dispersos o mal documentados. A partir de esta idea base, el sistema ha ido creciendo hasta convertirse en una aplicación relativamente completa, con distintos módulos bien definidos que cubren tanto la parte funcional como la técnica.
Desde el punto de vista del usuario, CarHub se presenta como una plataforma en la que es posible registrarse, iniciar sesión y trabajar con datasets de manera estructurada. Desde el punto de vista interno, el sistema está diseñado siguiendo una arquitectura modular, donde cada parte se encarga de una responsabilidad concreta, lo que facilita tanto el desarrollo como el mantenimiento del proyecto.

### Visión funcional del sistema

Funcionalmente, CarHub permite a los usuarios interactuar con la plataforma a través de distintas funcionalidades principales. En primer lugar, el sistema cuenta con un módulo de autenticación, que permite a los usuarios registrarse, iniciar sesión y cerrar sesión de forma segura. Cada usuario tiene asociada una cuenta y un perfil, donde se almacena información adicional como su nombre, afiliación u otros datos relevantes.
Una vez autenticado, el usuario puede acceder a las funcionalidades relacionadas con los datasets. Estos datasets representan conjuntos de datos relacionados con coches y pueden incluir diferentes tipos de archivos, como modelos, descripciones o ficheros asociados. Cada dataset cuenta con una serie de metadatos que permiten describir su contenido, como el título, la descripción, etiquetas o información de publicación. Esto facilita que otros usuarios puedan entender rápidamente de qué trata un dataset antes de descargarlo o utilizarlo.
El sistema también incorpora mecanismos para registrar acciones importantes, como las visualizaciones y descargas de datasets y archivos. De esta forma, se puede llevar un control básico del uso que se hace de los datos almacenados en la plataforma. Aunque esta información no se explota de forma avanzada en esta versión del sistema, sienta las bases para futuras mejoras, como estadísticas de uso o rankings de datasets más consultados.
Otro aspecto funcional relevante es la gestión del perfil de usuario. Cada usuario puede acceder a su perfil y modificar ciertos datos personales. Además, el sistema relaciona automáticamente los datasets subidos con el usuario que los ha creado, lo que permite identificar fácilmente al autor de cada conjunto de datos.
En resumen, desde un punto de vista funcional, CarHub ofrece un conjunto de herramientas coherente para gestionar datasets de forma ordenada, proporcionando tanto funcionalidades básicas como otras más avanzadas orientadas a la trazabilidad y reutilización de los datos.

### Visión arquitectónica del sistema

Desde el punto de vista arquitectónico, CarHub se ha desarrollado como una aplicación web basada en Flask, utilizando Python como lenguaje principal. Se ha optado por una arquitectura modular, donde el sistema se divide en distintos módulos o subsistemas, cada uno con una responsabilidad clara. Esta decisión permite que el código esté mejor organizado y que cada parte del sistema pueda evolucionar de manera independiente.
El núcleo de la aplicación se encarga de la configuración general, el arranque del servidor y el registro de los distintos módulos. A partir de ahí, cada módulo define sus propias rutas, servicios, modelos y formularios, siguiendo una estructura común. Esta homogeneidad facilita mucho la lectura del código y reduce la complejidad a la hora de añadir nuevas funcionalidades.
La comunicación entre los distintos módulos se realiza de forma controlada, normalmente a través de servicios o repositorios, evitando dependencias innecesarias. Esto ayuda a mantener el sistema desacoplado y más fácil de mantener a largo plazo.

#### Módulo de autenticación

El módulo de autenticación es uno de los pilares del sistema. Se encarga de todo lo relacionado con la gestión de usuarios: registro, inicio de sesión, cierre de sesión y control del usuario autenticado. Internamente, este módulo incluye modelos que representan a los usuarios, servicios que encapsulan la lógica de autenticación y rutas que conectan estas funcionalidades con la interfaz web.
Además, el sistema está preparado para incorporar autenticación de doble factor, lo que demuestra que se ha pensado en la seguridad desde una fase temprana del desarrollo. Aunque esta funcionalidad no se explota completamente, la estructura del código permite activarla o ampliarla sin necesidad de rehacer el sistema.

#### Módulo de perfiles de usuario

Relacionado directamente con la autenticación se encuentra el módulo de perfiles de usuario. Este módulo se encarga de gestionar la información adicional asociada a cada usuario, separándola de los datos estrictamente necesarios para la autenticación. Esta separación es importante porque permite mantener el modelo de usuario más limpio y flexible.
Desde este módulo se gestionan acciones como la edición del perfil y la visualización de información personal. Además, se utiliza para mostrar información contextual al usuario, como los datasets que ha subido o su actividad dentro de la plataforma.

#### Módulo de datasets y metadatos

El módulo de datasets es el núcleo funcional de CarHub. Aquí se gestionan los conjuntos de datos, los archivos asociados y toda la información que los describe. Cada dataset se relaciona con distintos metadatos que permiten caracterizarlo correctamente, lo que resulta fundamental en una plataforma orientada a la reutilización de datos.
Este módulo se apoya en varios modelos de base de datos relacionados entre sí, lo que permite representar relaciones complejas, como la asociación entre datasets, archivos, autores y métricas. A nivel técnico, se ha prestado especial atención a mantener estas relaciones bien definidas para evitar inconsistencias en la base de datos.

#### Persistencia y base de datos

La persistencia de la información se realiza mediante una base de datos MariaDB, utilizando SQLAlchemy como capa de abstracción. Este enfoque permite trabajar con la base de datos de forma más cómoda desde Python, sin necesidad de escribir consultas SQL complejas de manera constante.
Para gestionar la evolución del esquema de la base de datos se ha utilizado Alembic, integrado a través de Flask-Migrate. A lo largo del proyecto se han creado múltiples migraciones para reflejar cambios en el modelo de datos, como la incorporación de nuevas tablas o la modificación de campos existentes. Este proceso ha sido especialmente relevante en un contexto de trabajo en equipo, donde varios desarrolladores realizan cambios en paralelo.

#### Cambios desarrollados en el proyecto

A lo largo del desarrollo de CarHub se han implementado diversos cambios y mejoras respecto a la idea inicial del sistema. Entre los más relevantes se encuentran:
- Implementación de un sistema completo de comunidades para los usuarios.
- Posibilidad de seguir usuarios y comunidades para recibir notificaciones de su actividad.
- Posibilidad de filtrar los datasets por las comunidades a las que pertenecen
- Registro de descargas y visualizaciones de datasets y archivos.
- Gestión de sesiones de usuario mediante una tabla específica.
- Soporte inicial para autenticación de doble factor.
- Posibilidad de ver el perfil de otro usuario.
- Modularización completa del sistema para facilitar su mantenimiento.
- Uso de migraciones para controlar la evolución de la base de datos.
- Incorporación de pruebas unitarias en módulos clave del sistema.

#### Relación entre subsistemas

Todos los subsistemas de CarHub están interconectados de forma coherente. El módulo público es accesible para cualquier persona que entre en la aplicación. El módulo de autenticación actúa como puerta de entrada al resto del sistema, el módulo de perfiles complementa la información del usuario, y el módulo de datasets utiliza esta información para asociar contenidos a sus autores. La base de datos actúa como elemento central que conecta todos estos componentes, garantizando la consistencia de la información.
En conjunto, el sistema presenta una arquitectura clara, bien estructurada y preparada para evolucionar. Aunque se trata de un proyecto académico, muchas de las decisiones tomadas reflejan problemas y soluciones habituales en sistemas reales, lo que aporta un valor añadido tanto al resultado final como al aprendizaje obtenido durante su desarrollo.

---

# Visión global del proceso de desarrollo
El desarrollo de CarHub no se ha realizado como un trabajo cerrado desde el principio, sino como un proceso progresivo en el que el sistema ha ido evolucionando poco a poco. Desde el inicio, el proyecto se ha planteado como una aplicación realista, en la que era necesario tomar decisiones técnicas, reorganizar partes del sistema y adaptarse a nuevos requisitos conforme avanzaba el desarrollo. Esto ha hecho que el proceso seguido sea bastante representativo de cómo se trabaja en proyectos de software reales.

Desde el principio se utilizó Git como sistema de control de versiones, alojando el repositorio en GitHub. Esta herramienta ha sido clave durante todo el desarrollo, ya que ha permitido trabajar en paralelo, mantener un historial claro de cambios y detectar errores introducidos en distintas fases del proyecto. Cada funcionalidad nueva o cambio relevante se ha ido incorporando mediante commits, lo que ha permitido llevar un seguimiento bastante preciso de la evolución del sistema.

## Desarrollo incremental y modular
El desarrollo de CarHub se ha basado en un enfoque incremental, es decir, no se intentó construir todo el sistema de una sola vez. En lugar de eso, se empezó por funcionalidades básicas, como la estructura del proyecto, la conexión con la base de datos y el sistema de usuarios, y a partir de ahí se fueron añadiendo nuevas características.

La modularización del sistema ha sido una de las decisiones más importantes durante el proceso. Cada módulo (notificaciones, comunidades, autenticación, perfiles, datasets, etc.) tiene su propio espacio dentro del proyecto, con sus rutas, modelos y servicios. Esto ha permitido que los distintos miembros del equipo pudieran trabajar en áreas diferentes sin interferirse constantemente, reduciendo conflictos y facilitando la integración de cambios.

Además, este enfoque ha hecho posible detectar errores de forma más localizada. Cuando algo fallaba, normalmente estaba claro en qué módulo se encontraba el problema, lo que simplifica mucho el proceso de depuración.

## Uso de herramientas durante el desarrollo
A lo largo del proyecto se han utilizado distintas herramientas que han marcado el ritmo y la forma de trabajar. Flask ha sido el núcleo de la aplicación, mientras que SQLAlchemy se ha utilizado para interactuar con la base de datos MariaDB. Esto ha permitido trabajar con modelos de datos de forma más cómoda y reducir errores típicos asociados al uso directo de SQL.

Para la gestión de la base de datos y sus cambios se ha utilizado Flask-Migrate junto con Alembic. Esta herramienta ha sido especialmente importante durante el desarrollo, ya que el esquema de la base de datos ha cambiado varias veces conforme se añadían nuevas funcionalidades. El uso de migraciones ha permitido aplicar estos cambios de forma controlada y mantener la coherencia entre el código y la base de datos.

También se han utilizado entornos virtuales de Python, lo que ha garantizado que todos los miembros del equipo trabajasen con las mismas dependencias y versiones de librerías. Esto ha evitado muchos problemas típicos relacionados con incompatibilidades entre entornos.

En cuanto a pruebas, se han desarrollado tests unitarios para validar el comportamiento de partes clave del sistema, especialmente en módulos críticos como el de autenticación. Aunque no se ha alcanzado una cobertura total, sí se ha puesto el foco en comprobar que las funcionalidades más sensibles se comportan correctamente.

## Gestión de cambios y evolución del sistema
Uno de los aspectos más interesantes del desarrollo de CarHub ha sido la gestión de cambios. A medida que el proyecto avanzaba, surgían nuevas necesidades o se detectaban problemas en decisiones tomadas anteriormente. En lugar de intentar evitar estos cambios, se han abordado como parte natural del proceso.

Por ejemplo, la gestión de usuarios empezó siendo muy básica, pero con el tiempo se vio la necesidad de separar la información del usuario y su perfil, añadir soporte para sesiones persistentes y preparar el sistema para autenticación de doble factor. Estos cambios implicaron modificaciones tanto en el código como en la base de datos, lo que puso a prueba la organización del proyecto y el uso de migraciones.

El uso de Git permitió abordar estos cambios de forma segura, creando commits claros y, en algunos casos, resolviendo conflictos derivados del trabajo en paralelo. Este proceso ha sido especialmente útil para entender la importancia de una buena gestión de la configuración y del historial de cambios.

## Paso a producción
El paso a producción, aunque simplificado en el contexto del proyecto, sigue una lógica clara. Primero se asegura que el código está actualizado en el repositorio, después se aplican las migraciones necesarias a la base de datos y, por último, se verifica que la aplicación arranca correctamente y que las funcionalidades principales siguen funcionando.

Este enfoque permite introducir cambios de forma controlada y reducir el riesgo de errores graves en producción. Aunque el proyecto no cuenta con un entorno de producción complejo, el proceso seguido es muy similar al que se utiliza en aplicaciones reales.

## Valoración del proceso
En conjunto, el proceso de desarrollo de CarHub ha sido iterativo, práctico y realista. Se han cometido errores, se han corregido decisiones iniciales y se ha aprendido a trabajar con herramientas y flujos propios del desarrollo profesional. El uso de control de versiones, migraciones, pruebas y modularización ha sido clave para llegar a un sistema funcional y coherente.

Más allá del resultado final, el mayor valor del proyecto está en el propio proceso seguido, que ha permitido experimentar de primera mano cómo evoluciona un sistema software y qué implica mantenerlo y adaptarlo a nuevos requisitos con el tiempo.

# Entorno de desarrollo
El entorno de desarrollo utilizado para el proyecto CarHub ha sido bastante estándar, pero bien definido desde el principio para evitar problemas de compatibilidad entre los distintos miembros del equipo. El objetivo principal ha sido que cualquiera del grupo pudiera clonar el repositorio, seguir una serie de pasos claros y tener la aplicación funcionando en local sin demasiadas complicaciones.

## Sistema operativo y herramientas base
El desarrollo se ha realizado sobre sistemas Linux, principalmente distribuciones basadas en Ubuntu. Como herramienta principal de desarrollo se ha utilizado Python, siendo la versión más común Python 3.12, aunque también se ha probado el sistema en versiones cercanas de Python 3 sin problemas significativos. El uso de una versión moderna de Python ha permitido trabajar con librerías actuales y mantener el código más limpio y actualizado.

El editor de código más utilizado ha sido Visual Studio Code, aunque no ha sido obligatorio. VS Code ha resultado especialmente útil por su integración con Git, el soporte para Python y Flask, y la facilidad para trabajar con entornos virtuales. Aun así, cada miembro del equipo ha podido usar el editor con el que se sintiera más cómodo.

## Entorno virtual y dependencias
Para gestionar las dependencias del proyecto se ha utilizado un entorno virtual de Python (venv). Esto ha sido clave para aislar las librerías del proyecto del resto del sistema y evitar conflictos entre versiones.

El procedimiento habitual ha sido crear el entorno virtual dentro del propio proyecto y activarlo antes de trabajar. Todas las dependencias necesarias se encuentran especificadas en el archivo `requirements.txt`, lo que facilita mucho la instalación del proyecto desde cero.

Entre las dependencias más importantes del sistema se encuentran:
- Flask, como framework principal de la aplicación web.
- Flask-SQLAlchemy, para la gestión de la base de datos.
- Flask-Migrate y Alembic, para el control de versiones del esquema de la base de datos.
- Flask-Login, para la gestión de sesiones de usuario.
- PyMySQL, como conector con la base de datos MariaDB.
- Pytest, para la ejecución de tests.

Gracias a este enfoque, todos los miembros del equipo han podido trabajar con el mismo conjunto de librerías, independientemente del sistema operativo utilizado.

## Base de datos y configuración
La base de datos utilizada en el proyecto es MariaDB, una elección bastante común y compatible con MySQL. Se ha trabajado con una base de datos local en cada entorno de desarrollo, configurada mediante variables de entorno.

La configuración del sistema se ha centralizado en un archivo `.env`, donde se definen aspectos como:
- El nombre de la base de datos.
- El usuario y la contraseña de MariaDB.
- El host y el puerto.
- Variables propias de Flask, como el entorno de ejecución o la clave secreta.

Este enfoque ha permitido que cada desarrollador tenga su propia configuración local sin necesidad de modificar el código fuente. Además, facilita mucho la separación entre entornos de desarrollo y pruebas.

## Instalación del sistema desde cero
Para instalar y ejecutar CarHub desde cero en un entorno local, los pasos a seguir son relativamente sencillos:
1. Clonar el repositorio del proyecto desde GitHub.
2. Crear y activar un entorno virtual de Python.
3. Instalar las dependencias del proyecto usando el archivo `requirements.txt`.
4. Configurar las variables de entorno necesarias, especialmente las relacionadas con la base de datos.
5. Crear la base de datos en MariaDB.
6. Ejecutar las migraciones para generar la estructura de tablas.
7. Lanzar la aplicación Flask en modo desarrollo.

Una vez completados estos pasos, la aplicación queda accesible desde el navegador y lista para ser utilizada.

## Subsistemas relacionados
Además del sistema principal, CarHub interactúa con varios subsistemas internos, como el gestor de autenticación, el manejo de perfiles de usuario y el sistema de gestión de datasets. Todos estos subsistemas forman parte del mismo proyecto y se integran mediante la arquitectura modular definida desde el inicio.

No se ha requerido el uso de servicios externos complejos para el funcionamiento básico del sistema, lo que ha simplificado bastante el entorno de desarrollo. Aun así, el proyecto está preparado para integrarse con servicios externos, como Zenodo, lo que se ha tenido en cuenta en el diseño del sistema.

## Valoración del entorno
En general, el entorno de desarrollo utilizado ha resultado estable y fácil de mantener. La combinación de Flask, Python, MariaDB y herramientas como Git y Flask-Migrate ha permitido centrarse en el desarrollo del sistema sin dedicar demasiado tiempo a resolver problemas de configuración.

Además, el hecho de contar con un entorno bien definido ha facilitado la incorporación de cambios y la resolución de errores, haciendo que el proceso de desarrollo sea más fluido y organizado.

## Ejercicio de propuesta de cambio
Para este ejercicio vamos a plantear un cambio muy realista y típico en cualquier sistema de almacenaje de datasets: poder ordenar los datasets por número de descargas.

- Al explorar los datasets subidos, poder seleccionar el número de descargas como método de orden.
- Se cubre con tests.
- Se integra en la rama principal siguiendo un flujo limpio de Git.

La idea es enseñar todo el ciclo completo, desde que alguien propone el cambio hasta que termina en producción (o al menos en trunk funcionando y probado).

## Conclusiones y trabajo futuro

### Conclusiones
El desarrollo de CarHub ha sido un trabajo largo y, en muchos momentos, más complejo de lo que parecía al inicio. A lo largo del proyecto se ha pasado de una idea general: crear una plataforma para la gestión de datasets relacionados con coches, a un sistema funcional, con una arquitectura clara, una base de datos bien estructurada y una organización del código pensada para poder crecer en el futuro. El resultado final es una aplicación que cumple los objetivos principales planteados al comienzo del proyecto y que puede considerarse una base sólida sobre la que seguir trabajando.

Uno de los principales aprendizajes ha sido entender la importancia de organizar bien el proyecto desde el principio. El uso de módulos separados (`notifications`, `community`, `auth`, `dataset`, `profile`, etc.) ha facilitado que cada parte del sistema tenga una responsabilidad clara, evitando dependencias innecesarias y haciendo más sencillo localizar errores o implementar nuevas funcionalidades. Esta estructura modular también ha ayudado a que el trabajo en equipo sea más ordenado, reduciendo conflictos y permitiendo que varios miembros trabajen en paralelo.

Otro aspecto clave ha sido el uso de control de versiones con Git y GitHub. Aunque al principio surgieron problemas con ramas, migraciones o conflictos, con el tiempo el equipo fue adoptando una forma de trabajo más disciplinada: creación de ramas por funcionalidad, commits más pequeños y mensajes más claros, y uso de la rama principal como referencia estable. Esto ha permitido mantener un historial de cambios comprensible y recuperar fácilmente versiones anteriores cuando algo no funcionaba como se esperaba.

También ha sido muy relevante el aprendizaje relacionado con la gestión de la base de datos y las migraciones. El uso de Flask-Migrate y Alembic ha demostrado ser fundamental para poder evolucionar el esquema de la base de datos sin romper el sistema ni perder información. Aunque la gestión de múltiples migraciones y “heads” ha generado dificultades, estos problemas han servido para comprender mejor cómo funcionan las herramientas y la importancia de mantener coherencia entre código, migraciones y estado real de la base de datos.

Desde el punto de vista funcional, CarHub permite gestionar usuarios, perfiles, datasets y archivos asociados de forma razonablemente completa. El sistema de autenticación, junto con funcionalidades como la gestión de sesiones o la posibilidad de extender el sistema con nuevas métricas y metadatos, demuestra que la aplicación está pensada para un uso realista y no solo como un ejercicio académico.

En conjunto, el proyecto ha servido no solo para desarrollar un sistema funcional, sino también para adquirir experiencia práctica en desarrollo backend, trabajo colaborativo, gestión de configuración y resolución de problemas reales que suelen aparecer en proyectos de software de tamaño medio.

### Trabajo futuro
Aunque CarHub cumple los objetivos marcados para este curso, existen muchas mejoras y ampliaciones que podrían desarrollarse en el futuro y que no se han abordado por falta de tiempo o por no ser prioritarias en esta fase.

- Una de las mejoras más claras sería ampliar la gestión de metadatos de los datasets, permitiendo campos más específicos, validaciones más avanzadas y una mayor estandarización de la información. Esto haría que los datasets fueran más fáciles de comparar y reutilizar por otros usuarios.
- Otra línea de trabajo importante sería mejorar la experiencia de usuario. Aunque la aplicación es funcional, la interfaz podría beneficiarse de un diseño más cuidado, una navegación más intuitiva y una mejor visualización de los datasets, métricas y estadísticas. Esto incluiría filtros avanzados, búsquedas más potentes y vistas más claras del contenido.
- También se podría profundizar en el sistema de permisos y roles, diferenciando entre distintos tipos de usuarios (administradores, usuarios avanzados, usuarios básicos, etc.). Esto permitiría un mayor control sobre quién puede modificar o eliminar determinados datasets o realizar acciones sensibles dentro del sistema.
- Desde el punto de vista técnico, sería interesante reforzar el sistema de testing, aumentando la cobertura de tests automáticos tanto unitarios como de integración. Esto ayudaría a detectar errores antes de que lleguen a producción y facilitaría la introducción de nuevos cambios sin miedo a romper funcionalidades existentes.
- Por último, de cara a un curso siguiente, CarHub podría evolucionar hacia una plataforma más completa, incorporando funcionalidades como integración con servicios externos, análisis automático de datasets, control de versiones de los datos o incluso herramientas de visualización y análisis más avanzadas.

En definitiva, CarHub no se considera un proyecto cerrado, sino una base sólida sobre la que seguir construyendo. Las mejoras propuestas permitirían transformar el sistema actual en una plataforma más potente, más usable y más cercana a un entorno de producción real, manteniendo todo lo aprendido durante este curso como punto de partida.
