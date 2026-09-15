**Mano a Mano** es una aplicación móvil orientada a conectar a personas interesadas en colaborar con organizaciones que ofrecen oportunidades de voluntariado.

La aplicación permitirá a los usuarios explorar convocatorias de voluntariado y encontrar propuestas de acuerdo con diferentes características, como ubicación, causa, tipo de actividad y disponibilidad.

Las organizaciones podrán publicar oportunidades, gestionar postulaciones y comunicarse con los voluntarios de manera más directa. De esta forma, Mano a Mano busca facilitar el acceso al voluntariado desde dispositivos móviles y favorecer la conexión entre las personas y las causas en las que desean participar.

Esta Wiki contiene la documentación correspondiente al desarrollo del proyecto como la planificación y seguimiento de los Sprints, las ceremonias Scrum, las pruebas, las decisiones de ciberseguridad y los incrementos realizados durante el desarrollo de la aplicación.



## Alcance del sistema

El sistema contempla las siguientes funcionalidades principales:

## Usuarios

- Registro de nuevos usuarios.
- Inicio de sesión.
- Gestión de la sesión del usuario.
- Consulta y actualización de información del perfil.
- Acceso a funcionalidades según el rol correspondiente.

## Oportunidades de voluntariado

- Visualización de oportunidades disponibles.
- Consulta del detalle de una oportunidad.
- Información relacionada con ubicación, causa, tipo de actividad y disponibilidad.
- Creación de oportunidades por parte de las organizaciones.
- Modificación de oportunidades.
- Eliminación de oportunidades.
- Gestión del estado de las oportunidades.

## Postulaciones

- Consulta de oportunidades disponibles para participar.
- Postulación de usuarios a oportunidades.
- Consulta del estado de las postulaciones.
- Gestión de postulaciones por parte de las organizaciones.

## Organizaciones

- Registro y acceso de organizaciones.
- Gestión de la información de la organización.
- Publicación de oportunidades de voluntariado.
- Administración de las oportunidades publicadas.
- Consulta y gestión de postulaciones recibidas.

## Comunicación y contacto

- Acceso a información de contacto del proyecto.
- Acceso a los medios de comunicación definidos para la aplicación.
- Incorporación de enlaces externos correspondientes a las redes o canales oficiales del proyecto.

## Seguridad

El sistema contemplará mecanismos de seguridad para proteger el acceso y la información gestionada, incluyendo:

- Autenticación de usuarios.
- Autorización según roles y permisos.
- Gestión segura de sesiones.
- Uso de **JWT** para la autenticación.
- Comunicación segura mediante **HTTPS/TLS**.
- Validación de los datos enviados al sistema.
- Protección de información sensible.
- Control de acceso a los recursos de la API.

## Exclusiones del alcance

El sistema no contempla, dentro del alcance definido para este proyecto:

- Funcionalidades que no estén contempladas en los requerimientos establecidos para el proyecto.



### El sistema se encuentra compuesto por los siguientes componentes principales:

1. **Aplicación móvil Android:** Interfaz de usuario, navegación entre pantallas, visualización y gestión de las funcionalidades disponibles para los usuarios.

2. **API REST – Backend Django:** Proporciona los servicios necesarios para la aplicación móvil, gestionando la lógica de negocio, autenticación, autorización, acceso a los datos y operaciones CRUD.

3. **Base de datos:** Almacena la información persistente del sistema, incluyendo usuarios, organizaciones, oportunidades de voluntariado y postulaciones.

---

## Equipo de desarrollo

| Nombre | Rol |
|--------|-----|
| Lanfranco Darel Caballero | Scrum Master / Developer |
| Gonzalo Quiroga | Product Owner / Developer |
| Gabriel Natale | Developer |
| Lucas Monzón | Developer |
| Ivo Konstantinow | Developer |
| Tomás Huespe | Developer |
| Kevin Agustín Astrada | Developer |

---

## Tecnologías

- **Aplicación móvil:** Android, Java
- **Backend:** Python, Django, Django REST Framework
- **Base de datos:** MySQL
- **Control de versiones:** Git y GitHub
- **Gestión ágil:** GitHub Issues / Projects (Kanban)

---

# Sprint 1 - Base de la aplicación completada

**Período:** Sprint 1

**Objetivo:** Desarrollar la base de la aplicación móvil, implementando la estructura inicial del proyecto, las interfaces, la identidad visual y la navegación entre las distintas pantallas.

## Descripción

Durante este Sprint se desarrolló el **incremento inicial de Mano a Mano**, estableciendo la estructura sobre la cual se desarrollarán las funcionalidades completas de la aplicación durante el Sprint 2.

El trabajo se centró principalmente en la construcción de la interfaz y la experiencia de navegación de la aplicación, dejando preparada la estructura necesaria para incorporar posteriormente la comunicación con el backend, la persistencia de datos y las funcionalidades **CRUD**.

## Alcance del Sprint

Durante el Sprint 1 se realizaron las siguientes actividades:

### Estructura de la aplicación


- Creación y configuración inicial del proyecto Android.
- Configuración del identificador y nombre de la aplicación.
- Creación e implementación de las principales `Activities`.
- Desarrollo de los layouts correspondientes a las diferentes pantallas.
- Organización de los recursos y componentes utilizados por la aplicación.
- Incorporación de los recursos gráficos definidos para el proyecto.
- Implementación de la estructura de navegación entre las pantallas.
- Implementación del traspaso de información entre `Activities`.
- Verificación de compilación y ejecución de la aplicación.

### Diseño e identidad visual

Se definió y aplicó la identidad visual inicial de **Mano a Mano**, contemplando:

- Logo de la aplicación.
- Paleta de colores.
- Distribución visual de los elementos.
- Tipografías y estilos utilizados en las interfaces.
- Componentes visuales comunes entre las diferentes pantallas.
- Diseño orientado al uso desde dispositivos móviles.
- Coherencia visual entre las distintas `Activities`.

### Pantallas implementadas

Durante este Sprint se desarrollaron las principales pantallas que conforman la estructura inicial de la aplicación:

- **Splash:** pantalla inicial de la aplicación.
- **Login:** pantalla destinada al acceso de los usuarios.
- **Registro:** pantalla destinada al inicio del proceso de creación de una cuenta.
- **Main:** pantalla principal desde la cual se presentan las oportunidades.
- **Detalle:** pantalla destinada a mostrar la información de una oportunidad seleccionada.
- **Contacto:** pantalla destinada a presentar la información de contacto del proyecto.

### Datos utilizados durante el Sprint

Durante este Sprint se utilizaron datos de ejemplo para representar las oportunidades en la interfaz de la aplicación.

Estos datos permiten visualizar el funcionamiento de las pantallas y del flujo de navegación sin requerir todavía una conexión con la **API** ni una base de datos remota.

La utilización de datos reales y la persistencia de información quedan previstas para el Sprint 2.

## Resultado del Sprint

Al finalizar el Sprint 1 se obtuvo una versión funcional de la estructura visual y navegable de la aplicación móvil.

La aplicación permite recorrer las principales pantallas y comprobar el flujo definido, incluyendo el acceso a las diferentes secciones y el traspaso de información entre pantallas.

El incremento permite disponer de una base estable para continuar con la implementación de las funcionalidades del producto durante el Sprint 2.

## Fuera del alcance del Sprint

Las siguientes funcionalidades no forman parte del alcance del Sprint 1 y serán desarrolladas durante el Sprint 2:

- Integración con la **API REST**.
- Conexión con la base de datos remota.
- Obtención de datos reales.
- Operaciones **CRUD**.
- Persistencia de información.
- Autenticación funcional.
- Implementación de **JWT**.
- Autorización según roles y permisos.
- Funcionalidades completas de usuarios y oportunidades.

## Evidencias

Las evidencias del incremento desarrollado se encuentran documentadas mediante las capturas de las diferentes pantallas de la aplicación y el video de recorrido de navegación correspondiente al Sprint.

Las pruebas, casos de prueba y sus respectivas evidencias se encuentran documentadas en la sección **Testing**.

Las decisiones y documentación relacionadas con seguridad se encuentran en la sección **Ciberseguridad**.


# Planning

## Objetivo del Sprint

El objetivo definido para el Sprint 1 fue desarrollar la base de la aplicación móvil, dejando implementadas las principales interfaces, la identidad visual y la navegación necesaria para continuar posteriormente con la integración de las funcionalidades.

## Trabajo seleccionado

Durante la planificación se seleccionaron las User Stories correspondientes al alcance del Sprint 1:

- **US01 — Implementar estructura base de la aplicación móvil.**
- **US02 - Implementar pantallas de acceso y registro.**
- **US03 - Implementar pantalla principal y detalle de una oportunidad.**
- **US04 - Implementar pantalla de contacto**
- **US05 - Implementar navegación entre Activities**

Las User Stories fueron descompuestas en Tasks/Sub-Issues para organizar el trabajo necesario durante el Sprint.

## Sprint Backlog

El Sprint Backlog se encuentra compuesto por las User Stories y las Tasks asociadas definidas para el Sprint.

Cada elemento fue gestionado mediante el repositorio del proyecto, utilizando Issues y Sub-Issues para realizar el seguimiento del trabajo.

## Criterios de planificación

Para la planificación se consideraron:

- Alcance establecido para el Sprint 1.
- Dependencias entre las diferentes pantallas.
- Necesidad de implementar primero la estructura y navegación.
- Identidad visual definida para la aplicación.
- Requerimientos establecidos para el proyecto.
- Trabajo necesario para dejar preparada la aplicación para el Sprint 2.

## Objetivo del incremento

Al finalizar el Sprint se esperaba contar con una aplicación Android navegable, con las principales pantallas implementadas, identidad visual definida y estructura preparada para incorporar posteriormente la comunicación con el backend.

---

# Daily

Las reuniones Daily se utilizaron para realizar el seguimiento del avance del Sprint, identificar impedimentos y coordinar las tareas entre los integrantes del equipo.

En cada reunión se revisó:

- Trabajo realizado desde la Daily anterior.
- Trabajo previsto para continuar.
- Impedimentos o dificultades encontradas.
- Coordinación entre los integrantes.
- Estado de las Tasks del Sprint Backlog.

## Registro de Dailies

### Daily - [Fecha]

**Realizado:**

- [Trabajo realizado durante la jornada.]

**Próximo trabajo:**

- [Trabajo previsto.]

**Impedimentos:**

- [Impedimentos encontrados o "Sin impedimentos".]

### Daily - [Fecha]

**Realizado:**

- [Trabajo realizado durante la jornada.]

**Próximo trabajo:**

- [Trabajo previsto.]

**Impedimentos:**

- [Impedimentos encontrados o "Sin impedimentos".]

> Agregar aquí las demás Dailies realizadas durante el Sprint.

---

# Review

## Objetivo

La Sprint Review tuvo como objetivo presentar el incremento desarrollado durante el Sprint 1 y verificar el cumplimiento del alcance definido.

## Incremento presentado

Durante la Review se presentó la versión de la aplicación correspondiente al Sprint 1, incluyendo:

- Pantalla `Splash`.
- Pantalla `Login`.
- Pantalla `Registro`.
- Pantalla `Main`.
- Pantalla `Detalle`.
- Pantalla `Contacto`.
- Navegación entre las diferentes pantallas.
- Regreso entre `Activities`.
- Traspaso de información entre pantallas.
- Identidad visual definida.
- Datos de ejemplo utilizados para representar las oportunidades.

## Resultado

El incremento permitió demostrar la estructura visual y navegable de la aplicación y dejó preparada la base para la incorporación de las funcionalidades correspondientes al Sprint 2.

## Evidencias

Se incorporan como evidencias:

- Capturas de las principales pantallas.
- Video de recorrido de la aplicación.
- [Enlace al video, si corresponde.]

## Observaciones

[Registrar aquí las observaciones o comentarios recibidos durante la Review.]

---

# Retrospective

## Objetivo

La Retrospective tuvo como objetivo analizar el desarrollo del Sprint 1, identificar aspectos positivos, dificultades encontradas y oportunidades de mejora para el siguiente Sprint.

## Aspectos positivos

- Se logró establecer la estructura inicial de la aplicación.
- Se implementaron las principales pantallas previstas.
- Se definió una identidad visual común.
- Se implementó la navegación entre las diferentes `Activities`.
- Se dejó preparada la estructura para continuar con la integración del backend.

## Aspectos a mejorar

- [Aspecto identificado por el equipo.]
- [Aspecto identificado por el equipo.]
- [Aspecto identificado por el equipo.]

## Acciones para Sprint 2

A partir de lo observado durante el Sprint 1, se establecieron las siguientes acciones de mejora:

- [Acción de mejora.]
- [Acción de mejora.]
- [Acción de mejora.]

---


# Evidencias generales del Sprint

Como evidencia del trabajo realizado durante el Sprint 1 se incluyen:

- Capturas de las diferentes pantallas:
- Evidencias de navegación:
- Evidencias del traspaso de información entre `Activities`:
- Video de recorrido de la aplicación:
- Testing: [Ir a apartado Testing](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Testing)
- Documentación de las decisiones de ciberseguridad: [Ir a apartado Ciberseguridad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Ciberseguridad)
- Issues y Tasks correspondientes al trabajo realizado: [Tablero Kanban](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/projects)

## Estado del Sprint

**Resultado:** **Completado**

**Observaciones:** Se generaron las pantallas necesarias y base sólida para implementar conexión CRUD, base de datos y una app funcional planificada para el Sprint 2.

El incremento desarrollado durante este Sprint constituye la base sobre la cual se implementarán las funcionalidades completas de **Mano a Mano** durante el Sprint 2.