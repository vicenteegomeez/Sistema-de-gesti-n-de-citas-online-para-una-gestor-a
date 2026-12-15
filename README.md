# Sistema de gestión de citas online para una gestoría

## Índice

- [Introducción](#introducción)
- [1. Título](#1-título)
- [2. Descripción](#2-descripción)
- [3. Justificación](#3-justificación)
- [4. Objetivos](#4-objetivos)
- [5. Lenguajes de programación y tecnologías](#5-lenguajes-de-programación-y-tecnologías)
- [6. Prototipo de interfaz de usuario](#6-prototipo-de-interfaz-de-usuario)
- [7. Gestor de bases de datos](#7-gestor-de-bases-de-datos)
- [8. Entornos de aplicación del proyecto](#8-entornos-de-aplicación-del-proyecto)
- [9. Fases de desarrollo](#9-fases-de-desarrollo)
- [10. Módulos del ciclo formativo relacionados](#10-módulos-del-ciclo-formativo-relacionados)
- [11. Presupuestos](#11-presupuestos)
- [12. Anexos y bibliografía](#12-anexos-y-bibliografía)

---

## Introducción

El propósito de este documento es presentar el anteproyecto del futuro Proyecto Intermodular. Este anteproyecto es un paso fundamental, ya que servirá como una investigación preliminar del caso planteado. Su correcta elaboración es crucial para definir los conceptos clave y establecer las bases sólidas necesarias para el desarrollo del proyecto final.

Cada anteproyecto debe ser aprobado por el profesor para poder iniciar la fase de ejecución del proyecto final. En las siguientes secciones, se detallarán los puntos clave de esta investigación, los cuales se presentarán en el índice de contenidos:

- Título.
- Descripción.
- Justificación.
- Objetivos.
- Lenguajes de programación y tecnologías.
- Prototipo de interfaz de usuario.
- Gestor de bases de datos.
- Entornos de aplicación del proyecto.
- Fases de desarrollo.
- Módulos del ciclo formativo relacionados.
- Anexos y bibliografía.

## 1. Título

**Sistema de gestión de citas online para una gestoría.**

## 2. Descripción

El proyecto consiste en desarrollar una aplicación web que permita gestionar las citas de una gestoría desde un único sistema. Los clientes podrán consultar los horarios disponibles y solicitar una cita sin tener que llamar por teléfono. También podrán consultar sus citas y solicitar cambios o cancelaciones según las condiciones que establezca la gestoría.

Los trabajadores dispondrán de un área privada desde la que podrán consultar el calendario general, revisar las citas asignadas y administrar los horarios disponibles. La aplicación web contará con una base de datos centralizada para almacenar la información de clientes, trabajadores, citas y disponibilidad.

## 3. Justificación

En la gestoría donde trabaja mi padre, sobre todo en las semanas de más trabajo, reciben muchas llamadas para pedir o cambiar citas. Actualmente utilizan agendas de papel o Google Calendar, lo que les obliga a dedicar bastante tiempo al teléfono y puede provocar errores o falta de coordinación entre compañeros.

La aplicación web propuesta pretende centralizar esta información y facilitar que los propios clientes consulten la disponibilidad y envíen una solicitud de cita. De esta forma, se reducirían las llamadas relacionadas con las reservas y los trabajadores podrían consultar un calendario común. La herramienta también podría adaptarse a otros negocios que trabajen mediante cita previa.

Actualmente existen herramientas que permiten organizar citas y reservas online, como Google Calendar, Calendly y SimplyBook.me. Google Calendar facilita la creación y el uso compartido de calendarios, mientras que Calendly y SimplyBook.me ofrecen funciones orientadas a que los usuarios seleccionen horarios y reserven servicios.

Otra mejora prevista sería reunir en un mismo entorno las funciones que actualmente se realizan de forma separada: la consulta de disponibilidad, la solicitud de citas por parte de los clientes y la gestión interna por parte de los trabajadores. Los empleados dispondrán de un calendario común donde podrán revisar las citas, confirmar solicitudes, cambiar horarios y cancelar reservas. De esta forma, se evitará que la información quede repartida entre agendas de papel, calendarios individuales y llamadas telefónicas, reduciendo posibles errores de organización. Además, al ser un desarrollo propio, se pueden modificar los formularios, los tipos de trámite, los permisos y las reglas de reserva cuando la gestoría lo necesite, sin depender de la configuración estándar de una plataforma externa.

Por tanto, la ventaja principal del proyecto es la personalización y la integración del proceso de trabajo. Se buscará que la aplicación sea sencilla de utilizar para los clientes y práctica para los trabajadores.

La principal diferencia será su adaptación a las necesidades concretas de una gestoría. En lugar de plantear un sistema de reservas genérico, se organizarán los trámites que ofrece el negocio, los trabajadores que pueden atender cada tipo de gestión y los horarios en los que está disponible cada uno. De esta manera, el cliente no solo elegirá una hora libre, sino que podrá solicitar una cita teniendo en cuenta el tipo de trámite que necesita realizar. El sistema podrá mostrar la disponibilidad correspondiente y asignar la solicitud al trabajador adecuado, según las reglas que se definan durante el análisis.

## 4. Objetivos

El objetivo principal es desarrollar e implantar una aplicación web que centralice la gestión de citas de una gestoría y facilite la consulta de disponibilidad tanto a los clientes como a los trabajadores.

Los objetivos específicos son:

- Diseñar e implementar una página web accesible desde un navegador, con una zona para clientes y otra zona privada para trabajadores.
- Crear una base de datos que almacene clientes, trabajadores, horarios y citas, manteniendo correctamente las relaciones entre ellos.
- Permitir que los clientes consulten los horarios disponibles y envíen solicitudes de cita.
- Permitir que los trabajadores consulten, confirmen, modifiquen y cancelen citas desde un calendario común.
- Configurar un servidor web para alojar la aplicación y permitir el acceso desde la red definida para el proyecto.
- Implantar autenticación y permisos para que cada usuario acceda únicamente a las funciones que le correspondan.
- Configurar copias de seguridad de la base de datos y comprobar que es posible recuperar la información.
- Realizar pruebas para comprobar el funcionamiento de la aplicación, la gestión de horarios y la protección de los datos.

## 5. Lenguajes de programación y tecnologías

### HTML y CSS

HTML lo utilizaré para estructurar las páginas, los formularios y los elementos del calendario. CSS para definir la presentación para que la aplicación sea clara y se adapte a distintos tamaños de pantalla.

### PHP

PHP lo utilizaré para programar la parte del servidor. Se encargará de procesar los formularios, comprobar los datos introducidos, gestionar las sesiones de usuario y comunicarse con la base de datos.

### MySQL

MySQL va a ser el sistema gestor de bases de datos propuesto para almacenar clientes, trabajadores, citas y horarios. Permitirá realizar consultas y mantener la información organizada.

### Ubuntu Server y Apache

Utilizaré Ubuntu Server como sistema operativo del servidor. Apache se encargará de servir las páginas web y gestionar las peticiones de los navegadores.

### Bash y VirtualBox

Bash se utilizará para realizar tareas de administración y automatización en Linux, como consultar el estado de los servicios y ejecutar copias de seguridad. VirtualBox permitirá crear máquinas virtuales para instalar el servidor y realizar pruebas sin modificar el ordenador principal.

## 6. Prototipo de interfaz de usuario

A continuación se muestran los prototipos iniciales de la aplicación. Representan algunas de las pantallas que podrán utilizar los clientes y los trabajadores.

### Selección del trámite

![Prototipo de selección de trámite](img/prototipo-seleccion-tramite.png)

### Selección del horario

![Prototipo de selección de horario](img/prototipo-seleccion-horario.png)

### Confirmación de la cita

![Prototipo de confirmación de cita](img/prototipo-confirmacion.png)

### Calendario del equipo de trabajo

![Prototipo del calendario del equipo](img/prototipo-calendario-equipo.png)

## 7. Gestor de bases de datos

El sistema gestor de bases de datos que se utilizará será MySQL. La base de datos almacenará la información de los clientes, trabajadores, citas y horarios.

El modelo Entidad-Relación representa las entidades principales y las relaciones entre ellas.

![Modelo Entidad-Relación](img/modelo-entidad-relacion.png)

## 8. Entornos de aplicación del proyecto

Para desarrollar y probar el proyecto se utilizará un entorno virtualizado. Crearé una máquina virtual con Ubuntu, para ello utilizaré Virtual Box, donde instalaré y configuraré Apache, PHP y MySQL. Esta máquina actuará como servidor de la aplicación. El equipo físico lo utilizaré como estación de trabajo para escribir el código, administrar el servidor y comprobar el funcionamiento desde un navegador.

En cuanto a la red, configuraré un adaptador de red virtual en VirtualBox que permita la comunicación entre el equipo cliente y el servidor. Durante las pruebas se comprobará que la página web responde correctamente y que los servicios necesarios están activos.

También realizaré pruebas de acceso con distintos usuarios para comprobar que la zona privada no queda disponible para cualquier visitante. Se configurarán copias de seguridad de la base de datos en una ubicación distinta de los datos principales y comprobaré su recuperación.

El hardware necesario dependerá del número de máquinas virtuales y de los recursos disponibles en el equipo. Para el entorno de pruebas se reservarán memoria RAM, espacio de almacenamiento y capacidad de procesador suficientes para ejecutar Ubuntu Server y los servicios web y de base de datos.

## 9. Fases de desarrollo

### 1. Planificación inicial

Se definirá el alcance del proyecto, sus objetivos y las funciones que tendrá la aplicación. También se recopilará información sobre el funcionamiento de la gestoría, los tipos de citas que ofrece y las necesidades de los trabajadores y clientes. Se identificarán los recursos de hardware y software necesarios.

### 2. Análisis y diseño

Se establecerán los requisitos funcionales y de seguridad. Se diseñará la estructura de la aplicación, las pantallas principales, la base de datos y la red del entorno de pruebas. En esta fase se elaborará el modelo Entidad-Relación y un primer prototipo de la interfaz.

### 3. Desarrollo e implementación

Se instalará el sistema operativo del servidor y se configurarán Apache, PHP y MySQL. A continuación, se desarrollarán las páginas y las funciones necesarias para registrar usuarios, consultar disponibilidad y gestionar las citas. También se implementarán los permisos de acceso.

### 4. Pruebas y validación

Se comprobará que los clientes pueden solicitar citas y que los trabajadores pueden gestionarlas. Se realizarán pruebas con distintos horarios para evitar reservas duplicadas o fuera de la disponibilidad establecida. También se revisará el acceso a las zonas privadas, el funcionamiento de la base de datos y la recuperación de copias de seguridad.

### 5. Despliegue y puesta en marcha

Cuando las pruebas sean satisfactorias, se preparará el entorno donde se ejecutará la aplicación. Se revisará la configuración del servidor y de la red, y se comprobará el acceso desde los dispositivos previstos. Se documentará el despliegue en el entorno virtual de pruebas.

### 6. Mantenimiento y soporte

Se documentarán las tareas necesarias para mantener el sistema, como revisar los servicios, actualizar el software, comprobar las copias de seguridad y solucionar posibles errores.

## 10. Módulos del ciclo formativo relacionados

### Módulos de primer curso

**Fundamentos de Hardware:** recursos de procesador, memoria RAM y almacenamiento necesarios para ejecutar el servidor y atender las peticiones de los usuarios.

**Gestión de Bases de Datos:** conocimientos de diseño de bases de datos relacionales, creación de tablas, claves primarias y externas y realización de consultas para gestionar clientes, trabajadores, horarios y citas.

**Implantación de Sistemas Operativos:** instalación y configuración de Ubuntu como sistema operativo del servidor, realizando las tareas básicas de administración.

**Lenguajes de Marcas y Sistemas de Gestión de Información:** HTML y CSS para estructurar y presentar las páginas web y los formularios.

**Planificación y Administración de Redes:** red del entorno virtual y comprobación de la comunicación entre el cliente y el servidor. También el acceso desde otras redes.

**Digitalización:** el proyecto transforma un proceso que se realiza mediante llamadas y agendas en un procedimiento digital y centralizado.

**Sostenibilidad:** la reducción de llamadas y del uso de papel puede mejorar el aprovechamiento del tiempo y de los recursos de la gestoría.

**Itinerario Personal para la Empleabilidad I:** la planificación, la organización de tareas, la comunicación con la empresa y la identificación de las necesidades de los usuarios.

### Módulos de segundo curso

**Administración de Sistemas Operativos:** creación de usuarios y asignación de permisos en el servidor para controlar el acceso a los recursos.

**Administración de Sistemas Gestores de Bases de Datos:** instalación, configuración y administración de MySQL.

**Implantación de Aplicaciones Web:** realización de la aplicación en el servidor web y comprobación de su funcionamiento desde los navegadores de los clientes.

**Seguridad y Alta Disponibilidad:** aplicación de medidas para proteger el acceso a la aplicación y a los datos personales, asignación de los permisos y configuración de copias de seguridad para poder recuperar la información.

**Servicios de Red e Internet:** configuración del servicio web y estudio del envío de avisos por correo electrónico cuando se solicite, confirme, modifique o cancele una cita.

**Inglés:** utilización de vocabulario técnico en inglés relacionado con servidores, redes, bases de datos, desarrollo web y seguridad.

**Itinerario Personal para la Empleabilidad II:** técnicas de organización y seguimiento del proyecto, habilidades de comunicación para atender las necesidades de la gestoría y presentar la solución.

## 11. Presupuestos

### A. **HARDWARE**

| **Recurso**                                        | **Precio estimado** |
| -------------------------------------------------- | ------------------- |
| Ordenador de sobremesa                             | 650€                |
| Monitor                                            | 120€                |
| Teclado y ratón                                    | 25€                 |
| Disco duro externo de 1tb para copias de seguridad | 60€                |

### B. **SOFTWARE**

| **Software**             | **Precio** |
| ------------------------ | ---------- |
| Ubuntu Server/Desktop    | 0€         |
| Apache                   | 0€         |
| PHP                      | 0€         |
| MySQL                    | 0€         |
| VirtualBox               | 0€         |
| Visual Studio Code       | 0€         |
| Navegador web            | 0€         |

### C. **SERVICIOS Y ALOJAMIENTO**

| **Recurso**           | **Precio estimado** |
| --------------------- | ------------------- |
| Dominio web           | 12€/año             |
| Servidor VPS          | 6€/mes              |
| Certificado SSL       | 0€                  |
| Conexión a internet   | 30€/mes             |

## 12. Anexos y bibliografía

### Anexos

- [Vista previa del prototipo](https://www.figma.com/make/3YIQ8QnSdxf5Fnxybbj44S/Gesti%C3%B3n-de-citas-online?fullscreen=1&t=TcD0zNXSRIfJuXjb-1&code-node-id=0-6)
- [Repositorio de GitHub](https://github.com/vicenteegomeez/Sistema-de-gesti-n-de-citas-online-para-una-gestor-a.git)
- [Proyecto en Jira](https://vicentegv.atlassian.net/jira/software/projects/KAN/boards/1?filter=&groupBy=none&atlOrigin=eyJpIjoiMjk4ODBjYTE3YzI3NGViNmIxNDVjNzUyM2I5NzhmOWIiLCJwIjoiaiJ9)
- [Index proyecto](https://vicenteegomeez.github.io/Sistema-de-gesti-n-de-citas-online-para-una-gestor-a/)

### Bibliografía y recursos de consulta

La documentación técnica se consultará en las páginas oficiales de los proyectos y herramientas utilizadas. Entre las fuentes previstas se encuentran:

- [Apache HTTP Server](https://httpd.apache.org/docs/)
- [MySQL](https://dev.mysql.com/doc/)
- [PHP](https://www.php.net/manual/es/)
- [Ubuntu Server](https://ubuntu.com/server/docs)
- [VirtualBox](https://www.virtualbox.org/wiki/Documentation)
- [Google Calendar](https://calendar.google.com/)
- [Calendly](https://calendly.com/)
- [SimplyBook.me](https://simplybook.me/)
