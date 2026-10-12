**Mano a Mano** es una aplicación móvil orientada a conectar a personas interesadas en colaborar con organizaciones que ofrecen oportunidades de voluntariado.

La aplicación permitirá a los usuarios explorar convocatorias de voluntariado y encontrar propuestas de acuerdo con diferentes características, como ubicación, causa, tipo de actividad y disponibilidad.

Las organizaciones podrán publicar oportunidades, gestionar postulaciones y comunicarse con los voluntarios de manera más directa. De esta forma, Mano a Mano busca facilitar el acceso al voluntariado desde dispositivos móviles y favorecer la conexión entre las personas y las causas en las que desean participar.

Esta Wiki contiene la documentación correspondiente al desarrollo del proyecto como la planificación y seguimiento de los Sprints, las ceremonias Scrum, las pruebas, las decisiones de ciberseguridad y los incrementos realizados durante el desarrollo de la aplicación.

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


## Secciones

- [Documento IEEE 830](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Documento-IEEE-830)
- [Ciberseguridad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Ciberseguridad)
- [Testing](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Testing)
- [Accesibilidad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Accesibilidad)
- [Enlaces y accesos externos](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Enlaces-y-accesos)
- [Bitácora / Planning Poker](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/bitacora)
- [Capturas de la App](https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing)
- [Video Sprint 1 (navegación)](https://drive.google.com/file/d/1EdbaQEW-LK48YrcuYD6zCrCFe5PcmbW2/view?usp=drive_link)
- [Tablero Kanban](https://github.com/orgs/devcordoba/projects/19)
- [Milestone Sprint 2](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/milestone/2)
- [Repositorio del proyecto](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/)
- API desplegada: https://mano-a-mano-deploy.vercel.app/

---

## Esquema de branching

El proyecto utilizará Gitflow como modelo de branching para organizar el desarrollo y las entregas del proyecto.

Ramas principales:

main
develop
feature/*
release/*

# Planificación del proyecto

El proyecto consiste en el desarrollo de una aplicación móvil basada en la solución desarrollada previamente en el módulo Programador Web. La aplicación tiene como objetivo permitir a los usuarios consultar oportunidades de voluntariado y gestionar las funcionalidades correspondientes al sistema mediante una interfaz adaptada a dispositivos móviles.

La aplicación móvil se integra con una API REST desarrollada en Django, que proporciona acceso a la información persistida en la base de datos.

El desarrollo se organiza mediante dos Sprints, cada uno asociado a un incremento concreto del producto y a su correspondiente evidencia de evaluación.

---

# Organización de los Sprints

| Sprint | Evidencia | Período | Objetivo principal |
|---|---|---|---|
| **Sprint 0** |             |                      | Etapa inicial de análisis, diseño y preparación |
| **Sprint 1** | Evidencia 2 | Hasta el **15/09 – 23:59** | Construcción de la base de la aplicación, interfaces y navegación |
| **Sprint 2** | Evidencia 3 | Hasta el **13/10 – 23:59** | Integración con API, persistencia, funcionalidades y seguridad |

---

# Sprint 0 – Análisis y planificación

El Sprint 0 corresponde a la etapa inicial de análisis, diseño y preparación del proyecto. En esta etapa se establecieron las bases necesarias para organizar el desarrollo de los Sprints posteriores.

## Actividades realizadas

- Análisis del proyecto desarrollado previamente.
- Definición y actualización del alcance de la aplicación móvil.
- Identificación de requisitos funcionales y no funcionales.
- Elaboración de las Historias de Usuario.
- Definición de criterios de aceptación.
- Descomposición de las Historias de Usuario en tareas técnicas.
- Organización inicial del Product Backlog.
- Definición del esquema de branching.
- Creación de Issues y Milestones en GitHub.
- Configuración del tablero Kanban.
- Definición de la estructura documental de la Wiki.
- Planificación inicial de las pruebas.
- Definición inicial de las políticas de ciberseguridad.

## Artefactos

Los resultados de esta etapa se encuentran documentados en:

- Documento IEEE830 / ERS.
- Product Backlog.
- Historias de Usuario.
- Criterios de aceptación.
- Issues y tareas técnicas.
- Esquema de branching.
- Plan inicial de pruebas.
- Documentación inicial de ciberseguridad.


# Sprint 1 - Base de la aplicación completada

**Período:** Sprint 1

**Objetivo:** Desarrollar la base de la aplicación móvil, implementando la estructura inicial del proyecto, las interfaces, la identidad visual y la navegación entre las distintas pantallas.

---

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

### Testing

Durante este Sprint se prepara la estrategia inicial de pruebas:

- Plan de Pruebas.
- Definición de los casos de prueba.
- Dos casos de prueba por integrante.
- Identificación de los requisitos que serán validados.
- Registro de evidencias.
- Preparación del reporte de bugs.
- Organización del tablero Kanban para la gestión de incidencias.

### Ciberseguridad

Durante este Sprint se establece la base de seguridad del proyecto:

- Identificación de riesgos y amenazas relevantes.
- Definición de políticas de seguridad.
- Diseño conceptual de la autenticación.
- Selección y fundamentación de JWT u otro mecanismo equivalente.
- Definición inicial de políticas de contraseñas.
- Definición de políticas de gestión de sesiones.
- Definición de permisos y roles.
- Consideración de HTTPS/TLS.
- Definición de criterios de auditoría.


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

- **US01 - Implementar estructura base de la aplicación móvil.**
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

### Daily - 09/09/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Revisar el avance inicial del Sprint y coordinar las tareas de desarrollo.

**Realizado:**

- Configuración inicial del proyecto Android.
- Organización de la estructura de Activities y recursos.
- Definición de la identidad visual inicial.
- Implementación de la pantalla `Splash`.
- Inicio de la navegación entre pantallas.

**Próximo trabajo:**

- Implementar las pantallas `Login` y `Registro`.
- Continuar con la estructura de navegación.
- Ajustar los componentes visuales.

**Impedimentos:**

- Sin impedimentos.

---

### Daily - 10/09/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Revisar el avance de las funcionalidades previstas y coordinar las tareas pendientes.

**Realizado:**

- Implementación de las pantallas `Login` y `Registro`.
- Desarrollo de la pantalla principal `Main`.
- Incorporación de datos de ejemplo.
- Ajustes de diseño y distribución de componentes.

**Próximo trabajo:**

- Implementar la pantalla `Detalle`.
- Implementar la pantalla `Contacto`.
- Completar la navegación entre las Activities.

**Impedimentos:**

- Sin impedimentos.

---

### Daily - 11/09/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Verificar el avance de las pantallas restantes y de la navegación.

**Realizado:**

- Implementación de las pantallas `Detalle` y `Contacto`.
- Integración de la navegación entre las distintas Activities.
- Implementación del traspaso de información entre pantallas.
- Corrección de detalles visuales.

**Próximo trabajo:**

- Realizar pruebas funcionales de navegación.
- Corregir errores detectados.
- Preparar el incremento para la Review.

**Impedimentos:**

- Se requirieron ajustes menores en la navegación y organización de las Activities.

---

### Daily - 12/09/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Validar el incremento desarrollado y detectar errores pendientes.

**Realizado:**

- Finalización de las funcionalidades previstas para el Sprint 1.
- Pruebas de navegación entre pantallas.
- Verificación de los principales recorridos de usuario.
- Corrección de errores menores.

**Próximo trabajo:**

- Preparar las evidencias del Sprint.
- Revisar la documentación.
- Preparar la presentación del incremento.

**Impedimentos:**

- Sin impedimentos.

---

### Daily - 13/09/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Preparar el cierre del Sprint y las actividades de Review y Retrospective.

**Realizado:**

- Revisión general del incremento.
- Preparación de capturas y video.
- Organización de la documentación.
- Revisión de tareas pendientes.
- Identificación de mejoras para el siguiente Sprint.

**Próximo trabajo:**

- Presentar el incremento durante la Sprint Review.
- Realizar la Retrospective.
- Definir acciones de mejora para el Sprint 2.

**Impedimentos:**

- Sin impedimentos.

---

# Sprint Review

**Sprint:** Sprint 1  
**Participantes:** Equipo de desarrollo 
**Fecha:** 14/09/2026 
**Duración:** 45'  
**Modalidad:** Virtual

## Objetivo

La Sprint Review tuvo como objetivo inspeccionar el incremento desarrollado durante el Sprint 1, validar el cumplimiento del alcance establecido y recoger observaciones para orientar el desarrollo del siguiente Sprint.

## Incremento presentado

Durante la Review se presentó la versión funcional correspondiente al Sprint 1, incluyendo:

- Pantalla `Splash`.
- Pantalla `Login`.
- Pantalla `Registro`.
- Pantalla `Main`.
- Pantalla `Detalle`.
- Pantalla `Contacto`.
- Navegación entre las diferentes pantallas.
- Regreso entre `Activities`.
- Traspaso de información entre pantallas.
- Identidad visual de la aplicación.
- Datos de ejemplo para representar las oportunidades de voluntariado.

## Validación

Se verificaron los principales recorridos de navegación de la aplicación y el funcionamiento de las pantallas incluidas dentro del alcance del Sprint.

El incremento cumplió con el objetivo establecido para esta etapa, proporcionando una base funcional sobre la cual continuar el desarrollo.

## Feedback recibido

Durante la Review se analizaron aspectos relacionados con:

- Navegación y experiencia de usuario.
- Organización de las pantallas.
- Consistencia visual.
- Funcionalidades pendientes.
- Próximos pasos de desarrollo y pruebas.

## Decisiones y acuerdos

Como resultado de la Review, se acordó continuar con el desarrollo de las funcionalidades previstas para el Sprint 2, incorporando progresivamente la integración con los servicios correspondientes y las pruebas funcionales y de seguridad.

## Evidencias

- Capturas de las principales pantallas: [Ir a Google Drive](https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing)
- Video de recorrido de la aplicación. [Video de la app](https://drive.google.com/file/d/1EdbaQEW-LK48YrcuYD6zCrCFe5PcmbW2/view?usp=drive_link)
- Repositorio del proyecto: [Github mano-a-mano](https://github.com/devcordoba/mano-a-mano-mobile-security-testing)
- Documentación correspondiente al Sprint [Apartado actual](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki)

---

# Sprint Retrospective

**Sprint:** Sprint 1  
**Participantes:** Equipo de desarrollo  
**Fecha:** 15/09/2026
**Duración:** 30'
**Modalidad:** Virtual

## Objetivo

La Retrospective tuvo como objetivo analizar el desarrollo del Sprint 1, identificar prácticas que funcionaron correctamente, detectar dificultades y establecer acciones concretas de mejora para el siguiente Sprint.

## ¿Qué funcionó bien?

- Se logró establecer la estructura inicial de la aplicación.
- Se implementaron las principales pantallas previstas.
- Se definió una identidad visual común.
- Se implementó la navegación entre las diferentes Activities.
- Se realizaron pruebas sobre los principales recorridos de la aplicación.
- Se generaron evidencias del trabajo realizado.
- Se estableció una base adecuada para continuar el desarrollo.

## ¿Qué se puede mejorar?

- Mejorar la estimación y distribución de las tareas.
- Realizar pruebas de manera más temprana durante el desarrollo.
- Mantener actualizada la documentación durante todo el Sprint.
- Mejorar la coordinación entre desarrollo, testing y documentación.
- Definir criterios de aceptación más claros antes de comenzar cada funcionalidad.

## Acciones de mejora

Para el Sprint 2 se establecieron las siguientes acciones:

| Acción | Responsable | Prioridad |
|---|---|---|
| Mejorar la planificación de tareas | Equipo | Alta |
| Incorporar pruebas durante el desarrollo | Equipo de testing/desarrollo | Alta |
| Mantener actualizada la documentación | Equipo | Media |
| Definir criterios de aceptación antes de implementar | Equipo | Alta |
| Incorporar progresivamente pruebas de seguridad | Equipo de seguridad/testing | Alta |

## Resultado de la Retrospective

El equipo identificó como principal objetivo para el Sprint 2 mejorar la coordinación entre desarrollo, testing y documentación, incorporando las pruebas de manera progresiva y evitando concentrarlas al final del Sprint.

Las acciones definidas serán utilizadas como referencia durante la planificación y ejecución del Sprint 2.


# Evidencias generales del Sprint

Como evidencia del trabajo realizado durante el Sprint 1 se incluyen:

- Capturas de las diferentes pantallas: [Ir a Google Drive](https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing)
- Evidencias de navegación: [Ver video](https://drive.google.com/file/d/1EdbaQEW-LK48YrcuYD6zCrCFe5PcmbW2/view?usp=drive_link)
- Evidencias del traspaso de información entre `Activities`: Dentro de [Capturas](https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing) revisar Paso de info de Login a Main 1.png y Paso de info de Login a Main 2.png
- Video de recorrido de la aplicación: [Ver video](https://drive.google.com/file/d/1EdbaQEW-LK48YrcuYD6zCrCFe5PcmbW2/view?usp=drive_link)
- Testing: [Ir a apartado Testing](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Testing)
- Documentación de las decisiones de ciberseguridad: [Ir a plan de seguridad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Ciberseguridad)
- Issues y Tasks correspondientes al trabajo realizado: [Tablero Kanban](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/projects)

## Estado del Sprint

**Resultado:** **Completado**

**Observaciones:** Se generaron las pantallas necesarias y base sólida para implementar conexión CRUD, base de datos y una app funcional planificada para el Sprint 2.

El incremento desarrollado durante este Sprint constituye la base sobre la cual se implementarán las funcionalidades completas de **Mano a Mano** durante el Sprint 2.


---

# Sprint 2 - Aplicación funcional, integrada (Evidencia 3)

**Período:** desde el cierre del Sprint 1 hasta el **13/10/2026 – 23:59**  
**Milestone:** [Sprint 2 - Aplicación funcional, integrada](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/milestone/2)  
**Importante ABP:** solo se corrige lo publicado en la rama **`main`**. Los avances en `develop` / `feature` / `release` deben integrarse a `main` mediante release antes del cierre.

## Objetivo

Entregar la aplicación móvil **conectada a la API REST**, con CRUD funcional (oportunidades/ofertas y usuarios/perfil), seguridad (JWT, contraseñas, roles, sesiones, HTTPS), calidad (testing automatizado + accesibilidad), documentación Wiki, release APK y videos.

## Alcance desarrollado (incremento)

### Aplicaciones móviles

- Login / registro reales contra API (JWT).
- Listado de oportunidades desde servidor.
- Detalle y postulación.
- Perfil de usuario.
- Mensajes (lectura / respuesta / no leídos).
- Contacto con envío persistido.
- Panel organización: datos + CRUD de ofertas (crear, editar, pausar/activar, eliminar).
- Política de contraseña robusta en registro.
- Navegación coherente (incl. retorno a Inicio desde Login/Perfil sin sesión).
- Mejoras de usabilidad / áreas táctiles (US15).

### Testing

- Planilla y casos TC-15…TC-28 + TC-SEC por integrante.
- Automatización: AUT-UNIT (presente), AUT-NET / AUT-API / AUT-UI / AUT-SYS (issues y dependencias; completar suites/colección).
- Accesibilidad: ACC-01 / ACC-02 + página [Accesibilidad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Accesibilidad).

### Ciberseguridad

- Políticas actualizadas con frecuencia y responsables.
- Interrelación con requerimientos del proyecto.
- Casos SEC y video de auth/autorización (link pendiente de publicar).
- Detalle en [Ciberseguridad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Ciberseguridad).

### Proyecto II / Gitflow

- Ramas: `main` ← `develop` ← `release/*` ← `feature/<integrante>-sprint2`.
- Issues US/TK/TC/AUT/ACC/ceremonias en Milestone Sprint 2.
- Kanban: https://github.com/orgs/devcordoba/projects/19
- **Pendiente de cierre:** merge release → `main`, GitHub Release (APK/ZIP), README actualizado en `main`, IEEE830 actualizado.

## User Stories del Sprint

| US | Título |
|---|---|
| US06 | [#92](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/92) Login y sesión |
| US07 | [#93](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/93) Oportunidades en Inicio |
| US08 | [#94](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/94) Detalle y postulación |
| US09 | [#95](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/95) Perfil |
| US10 | [#96](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/96) Mensajes |
| US11 | [#97](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/97) Contacto |
| US12 | [#98](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/98) Organización y ofertas |
| US13 | [#99](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/99) Contraseña segura |
| US14 | [#100](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/100) Pruebas trazables |
| US15 | [#101](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/101) Accesibilidad táctil |

Cada US incluye **Criterios de Aceptación** y pasos de **Cómo probarlo** en el cuerpo del Issue.

---

# Planning – Sprint 2

**Issue:** [#140](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/140)  
**Fecha:** 16/09/2026  
**Participantes:** Equipo de desarrollo  
**Herramienta de estimación:** Planning Poker ([scrum-poker.org](https://scrum-poker.org)) — ver [Bitácora](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/bitacora)

## Objetivo del Sprint

Integrar la app con la API, completar CRUD y flujos autenticados, automatizar pruebas por capas, cerrar accesibilidad y ciberseguridad, y publicar en `main` con release.

## Trabajo seleccionado

- US06–US15 y tareas TK40–TK59.
- Requerimientos AUT-* y ACC-*.
- Casos TC-15…TC-28 y TC-SEC-01…07.
- Ceremonias Planning, Daily, Review, Retrospective.
- Actualización Wiki, IEEE830, README, APK/Release.

## Acuerdos

- Seguir Gitflow: feature → release → develop → main (solo `main` para corrección).
- Redactar US con criterios de aceptación claros (acción Retrospective Sprint 1).
- Documentar evidencias en Testing y Ciberseguridad durante el Sprint, no solo al final.

---

# Daily – Sprint 2

Registro resumido de dailies del equipo (ampliable con fechas adicionales).

### Daily - 18/09/2026

**Realizado:** Arranque integración API / login JWT; organización de ramas feature Sprint 2.  
**Próximo:** Listado de oportunidades remotas; SessionManager.  
**Impedimentos:** Coordinar URL de backend desplegado.

### Daily - 25/09/2026

**Realizado:** Avance en catálogo, detalle y postulación; perfil.  
**Próximo:** Mensajes y contacto persistente.  
**Impedimentos:** Ajustes de contratos API.

### Daily - 02/10/2026

**Realizado:** Mensajes, no leídos; panel organización / ofertas.  
**Próximo:** Validación contraseñas; testing unitario; accesibilidad.  
**Impedimentos:** Ninguno crítico.

### Daily - 09/10/2026

**Realizado:** Contacto API; fixes de navegación Perfil→Login; preparación tests y documentación.  
**Próximo:** Completar AUT-NET/API/UI, Wiki Sprint 2, videos, merge a `main`, Release.  
**Impedimentos:** Cierre de evidencias y release pendiente.

### Daily - 12/10/2026

**Realizado:** Actualización Issues (criterios ABP), Wiki Sprint 2 (Testing, Ciberseguridad, Accesibilidad, ceremonias).  
**Próximo:** Ejecutar/completar automatización faltante, videos, APK, merge `main`.  
**Impedimentos:** Entregables de evidencia aún abiertos (colección Postman, Espresso, video, Release).

---

# Sprint Review – Sprint 2

**Issue:** [#141](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/141)  
**Fecha:** 13/10/2026 (cierre Evidencia 3)  
**Participantes:** Equipo de desarrollo  
**Modalidad:** Virtual  
**Duración:** ~45'

## Incremento a demostrar

1. Registro / login desde la app con JWT.
2. Función protegida usando el token (perfil, mensajes o postulación).
3. Listado y detalle de oportunidades reales.
4. CRUD organización / ofertas.
5. Contacto persistido.
6. Contraseña robusta.
7. Roles (voluntario vs organización).
8. Estado de testing y accesibilidad.

## Evidencias

- Capturas Drive: [carpeta](https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing)
- Video demo grupal ≤ 3 min: _(completar enlace)_
- Video ciberseguridad auth/autorización: _(completar enlace)_
- API: https://mano-a-mano-deploy.vercel.app/
- Repositorio: https://github.com/devcordoba/mano-a-mano-mobile-security-testing

## Feedback y acuerdos

- Completar merge a `main` y Release APK antes del límite de corrección.
- Cerrar gaps de automatización documentados en Testing.md.
- Mantener IEEE830 y README alineados al incremento.

---

# Sprint Retrospective – Sprint 2

**Issue:** [#142](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/142)  
**Fecha:** 13/10/2026  
**Duración:** ~30'  
**Idea Board:** _(completar enlace Ideaboardz, ejemplo de formato: https://ideaboardz.com/)_

## ¿Qué funcionó bien?

- Integración real con API y JWT en la app.
- CRUD de organización/ofertas y flujos de voluntario.
- Issues y Milestone Sprint 2 cargados con códigos US/TK/TC/AUT/ACC.
- Dependencias de testing (JUnit, Mockito, MockWebServer, Espresso, Accessibility) en el módulo app.
- Suite unitaria por encima del mínimo de 15 tests.

## ¿Qué se puede mejorar?

- Adelantar la automatización de red/UI/API (no dejarla al final).
- Publicar evidencias (videos, planilla, matriz) en paralelo al desarrollo.
- Integrar a `main` con releases más frecuentes (la corrección solo mira `main`).
- Completar Informe de Accesibilidad con capturas Scanner/TalkBack.

## Acciones de mejora

| Acción | Responsable | Prioridad |
|---|---|---|
| Completar AUT-NET, AUT-API, AUT-UI y reportes | Testing + desarrollo | Alta |
| Merge release → main + GitHub Release (APK) | Scrum Master + equipo | Alta |
| Publicar videos demo y ciberseguridad | Todo el equipo | Alta |
| Cerrar Accesibilidad.md con evidencias y bugs | Testing / ACC | Alta |
| Actualizar IEEE830 y README en main | PO + equipo | Media |

---

# Evidencias generales del Sprint 2

- Wiki Testing (Sprint 1 + Sprint 2): [Testing](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Testing)
- Wiki Ciberseguridad: [Ciberseguridad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Ciberseguridad)
- Wiki Accesibilidad: [Accesibilidad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Accesibilidad)
- Enlaces externos: [Enlaces y accesos](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Enlaces-y-accesos)
- Kanban: https://github.com/orgs/devcordoba/projects/19
- Milestone: https://github.com/devcordoba/mano-a-mano-mobile-security-testing/milestone/2

## Estado del Sprint

**Resultado:** En cierre (documentación Wiki y gestión de Issues actualizadas; falta cerrar entregables de `main`: Release APK, videos, suites AUT-NET/API/UI, planilla/matriz Drive).

**Observación crítica ABP:** al momento de actualizar esta Wiki, el incremento funcional del Sprint 2 está integrado principalmente en **`develop`**. Debe realizarse el **release a `main`** para que la corrección lo considere.
