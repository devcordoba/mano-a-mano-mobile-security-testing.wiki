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

# Sprint 2 - Aplicación funcional, integrada

**Período:** Sprint 2 – Evidencia 3  
**Cierre:** **13/10/2026 – 23:59**  
**Milestone:** [Sprint 2 - Aplicación funcional, integrada](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/milestone/2)

**Objetivo:** Integrar la aplicación móvil con la API REST, completar autenticación JWT, CRUD, mensajería, contacto persistente, seguridad, testing automatizado y accesibilidad, dejando el incremento listo para publicación en `main`.

---

## Descripción

Durante este Sprint se desarrolló el **incremento funcional de Mano a Mano**, conectando la aplicación Android con el backend Django desplegado y reemplazando los datos de ejemplo del Sprint 1 por información real obtenida desde la API.

El trabajo abarcó la autenticación y la gestión de sesión, los flujos de voluntario y de organización, la persistencia remota, las validaciones de seguridad en el cliente, la preparación de la pirámide de pruebas y el registro de las ceremonias Scrum correspondientes a la Evidencia 3.

La API utilizada por la app en debug es:

https://mano-a-mano-deploy.vercel.app/

---

## Alcance del Sprint

### Integración y persistencia

- Configuración de Retrofit / OkHttp con URL base por `BuildConfig`.
- Interceptor que agrega el token JWT en las solicitudes autenticadas.
- `SessionManager` para guardar y limpiar la sesión local.
- Obtención de oportunidades, causas y tipos de actividad desde el servidor.
- Envío y consulta de postulaciones, mensajes, contacto, perfil y organización.
- Indicadores de carga y manejo de errores de red en pantallas principales.

### Autenticación, registro y roles

- Login real contra la API con mensaje ante credenciales incorrectas.
- Registro con validación de email y contraseña robusta (más de 8 caracteres, mayúscula, minúscula, número y símbolo).
- Cierre de sesión y retorno a modo visitante.
- Experiencia diferenciada para visitante, voluntario y organización.
- Perfil con nombre, correo y rol; redirección a Login sin sesión y regreso a Inicio al cancelar.

### Funcionalidades de producto

- Listado, búsqueda y filtros de oportunidades remotas.
- Detalle de oportunidad con transferencia de información entre Activities.
- Postulación autenticada.
- Bandeja de mensajes, respuesta e indicador de no leídos.
- Formulario de Contacto persistido en el backend.
- Panel de organización: alta/edición de datos y CRUD de ofertas (crear, editar, pausar/activar, eliminar, imagen).
- Panel de ayuda y recursos multimedia (imágenes) en la aplicación.

### Testing

- Plan de pruebas ampliado para el Sprint 2 (ver página Testing).
- Casos de prueba funcionales TC-15 a TC-28.
- Casos de seguridad TC-SEC-01 a TC-SEC-07 (uno por integrante).
- Suite unitaria JVM (más de 15 tests) y dependencias Mockito, MockWebServer, Espresso y Accessibility.
- Issues AUT-UNIT, AUT-NET, AUT-API, AUT-UI, AUT-SYS y ACC en el Milestone.
- Matriz de trazabilidad US → TC → test automatizado → resultado → bug (enlace en Enlaces y accesos / planilla).

### Ciberseguridad

- Actualización de políticas con frecuencia de revisión y responsables.
- Autenticación JWT y autorización por roles comprobadas desde la app.
- Control de sesiones y mensajes de error sin exponer secretos.
- Comunicación HTTPS con el backend desplegado.
- Documentación en la sección Ciberseguridad de la Wiki.
- Video explicativo de autenticación y autorización (enlace en Enlaces y accesos).

### Accesibilidad y usabilidad

- Ampliación de áreas táctiles y mejora de foco en controles principales (US15).
- Auditoría prevista con Accessibility Scanner, TalkBack y AccessibilityChecks.
- Informe y checklist en la página Accesibilidad.
- Issues ACC-01 y ACC-02 en el Milestone.

### Diseño e identidad visual

Se mantuvo la identidad visual definida en el Sprint 1 (logo, paleta, tipografías y componentes comunes), ajustando layouts de listados, formularios, mensajes y paneles para el uso real con datos del servidor y estados de carga.

### Pantallas del incremento

- **Splash**
- **Login** (JWT)
- **Registro** (política de contraseña)
- **Main** (oportunidades API)
- **Detalle** (postulación)
- **Contacto** (envío persistido)
- **Perfil**
- **Mensajes**
- **Panel usuario / Panel organización** (CRUD ofertas)
- **Ayuda**

---

## Resultado del Sprint

Al finalizar el Sprint 2 se obtuvo una versión de la aplicación móvil **integrada con la API**, capaz de autenticar usuarios, consultar y gestionar datos remotos, y ofrecer los flujos principales de voluntario y organización.

El incremento permite demostrar registro o login, uso del token en una función protegida, listado real de oportunidades, postulación, mensajes, contacto, CRUD de ofertas y las bases de testing y ciberseguridad documentadas en la Wiki.

## Fuera del alcance inmediato / pendientes de cierre de evidencia

Los siguientes puntos forman parte del cierre formal de la Evidencia 3 y se gestionan en paralelo a la documentación:

- Publicación del incremento en la rama **`main`** mediante release (única rama considerada para corrección).
- GitHub Release con APK/ZIP descargable.
- Video demo grupal (máximo 3 minutos) y video de ciberseguridad.
- Completar suites AUT-NET / AUT-API / AUT-UI y evidencias Scanner/TalkBack en Drive.
- Actualización final del IEEE830 y de la planilla de Test Cases Sprint 2 en Drive.

## Evidencias

- Capturas de pantallas: [Google Drive](https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing)
- Testing: [Wiki Testing](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Testing)
- Ciberseguridad: [Wiki Ciberseguridad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Ciberseguridad)
- Accesibilidad: [Wiki Accesibilidad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Accesibilidad)
- Enlaces externos y accesos: [Enlaces y accesos](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Enlaces-y-accesos)
- README del repositorio: [README.md](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/blob/develop/README.md)
- API: https://mano-a-mano-deploy.vercel.app/
- Kanban: https://github.com/orgs/devcordoba/projects/19

---

# Planning

## Objetivo del Sprint

El objetivo definido para el Sprint 2 fue entregar la aplicación móvil integrada con el backend, con autenticación JWT, CRUD, mensajería, contacto, seguridad aplicada, pruebas por capas y documentación de ceremonias para la Evidencia 3.

## Trabajo seleccionado

Durante la planificación se seleccionaron las User Stories del Sprint 2:

- **US06** – Iniciar sesión y mantener la cuenta abierta ([#92](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/92))
- **US07** – Ver oportunidades publicadas en el inicio ([#93](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/93))
- **US08** – Ver detalle y postularse ([#94](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/94))
- **US09** – Ver datos de perfil ([#95](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/95))
- **US10** – Leer y responder mensajes ([#96](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/96))
- **US11** – Enviar consulta desde Contacto ([#97](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/97))
- **US12** – Administrar organización y ofertas ([#98](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/98))
- **US13** – Contraseña segura al registrarse ([#99](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/99))
- **US14** – Pruebas listas y trazables ([#100](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/100))
- **US15** – Botones cómodos de tocar / accesibilidad ([#101](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/101))

Las User Stories se descompusieron en Tasks TK40–TK59 y se complementaron con Issues AUT-*, ACC-*, TC y ceremonias.

**Planning Poker:** registrado en la [Bitácora](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/bitacora) · Issue [#140](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/140)

## Sprint Backlog

El Sprint Backlog está compuesto por las User Stories, Tasks, casos de prueba, requerimientos de automatización/accesibilidad y ceremonias del Milestone Sprint 2.

Cada elemento se gestiona con Issues en el repositorio de la app móvil y se visualiza en el Kanban (Product Backlog, To Do, In Progress, Testing QA, Done).

## Criterios de planificación

Para la planificación se consideraron:

- Alcance de la Evidencia 3 (app integrada, CRUD, seguridad, testing, Wiki, release).
- Dependencia de la API desplegada y de los contratos Django.
- Acciones de mejora salidas de la Retrospective del Sprint 1 (criterios de aceptación claros, pruebas durante el desarrollo, documentación continua).
- Obligación de publicar el incremento en `main` para la corrección.
- Distribución de trabajo entre integrantes (features por desarrollador y casos SEC por persona).

## Objetivo del incremento

Al finalizar el Sprint se esperaba contar con una aplicación Android que autentique usuarios con JWT, consuma y persista datos reales, permita CRUD de ofertas para organizaciones, ofrezca mensajes y contacto, y deje documentadas las pruebas, la ciberseguridad y las ceremonias Scrum.

---

# Daily

### Daily - 16/09/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Arrancar el Sprint 2 tras el Planning y alinear ramas feature.

**Realizado:**

- Confirmación del alcance US06–US15.
- Creación/actualización de Issues y Milestone Sprint 2.
- Apertura de ramas `feature/<integrante>-sprint2`.
- Definición de la URL del backend a utilizar en debug.

**Próximo trabajo:**

- Implementar cliente Retrofit y SessionManager.
- Avanzar login JWT.

**Impedimentos:**

- Coordinar ambiente desplegado estable para pruebas conjuntas.

---

### Daily - 18/09/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Avanzar autenticación e integración base.

**Realizado:**

- Cliente HTTP y configuración de `MANO_API_BASE_URL`.
- Login contra API y almacenamiento de token.
- Inicio de listado remoto de oportunidades.

**Próximo trabajo:**

- Detalle y postulación.
- Perfil autenticado.

**Impedimentos:**

- Ajustes menores de contratos JSON.

---

### Daily - 22/09/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Completar flujos de voluntario.

**Realizado:**

- Detalle de oportunidad con datos de API.
- Postulación autenticada.
- Pantalla de perfil y control de sesión.

**Próximo trabajo:**

- Mensajes.
- Contacto persistente.

**Impedimentos:**

- Sin impedimentos críticos.

---

### Daily - 25/09/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Mensajería y navegación protegida.

**Realizado:**

- Bandeja de mensajes y respuesta.
- Indicador de no leídos.
- Redirección a Login desde funciones protegidas.

**Próximo trabajo:**

- Panel de organización y CRUD de ofertas.
- Validaciones de registro.

**Impedimentos:**

- Pruebas con cuentas de distintos roles.

---

### Daily - 29/09/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** CRUD de organización/ofertas.

**Realizado:**

- Alta y edición de organización.
- Publicación, edición, pausa/activación y eliminación de ofertas.
- Manejo de imagen en publicaciones.

**Próximo trabajo:**

- Contacto API.
- Política de contraseña en registro.
- Mejoras de formularios y carga.

**Impedimentos:**

- Detalles de actualización de imagen al editar.

---

### Daily - 02/10/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Contacto, seguridad de entrada y usabilidad.

**Realizado:**

- Envío de consultas de Contacto al backend.
- Validación de contraseña robusta y email en registro.
- Avisos de campos y estados de carga en formularios.

**Próximo trabajo:**

- Suite de tests unitarios.
- Ajustes de accesibilidad (áreas táctiles / foco).
- Fixes de navegación Perfil → Login → Inicio.

**Impedimentos:**

- Sin impedimentos.

---

### Daily - 06/10/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Calidad y accesibilidad.

**Realizado:**

- Ampliación de tests unitarios (mensajes, oportunidades, formatos).
- Incorporación/confirmación de dependencias Mockito, MockWebServer, Espresso, Accessibility.
- Mejoras de botones y foco (US15).
- Fix de retorno a Inicio al cancelar Login desde Perfil.

**Próximo trabajo:**

- Issues AUT/ACC y documentación Wiki.
- Casos TC y TC-SEC.
- Preparación de Review y Release.

**Impedimentos:**

- Completar colección Postman y flujos Espresso antes del cierre.

---

### Daily - 09/10/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Cierre funcional y preparación de evidencias.

**Realizado:**

- Estabilización de flujos críticos (login, catálogo, contacto, organización).
- Revisión de mensajes vacíos y etiquetas de formularios.
- Organización de capturas y pendientes de video.

**Próximo trabajo:**

- Actualizar Wiki Sprint 2 completa.
- Alinear Issues con criterios de aceptación ABP.
- Preparar release hacia `main` y APK.

**Impedimentos:**

- Videos y Release aún pendientes de publicación.

---

### Daily - 12/10/2026

**Participantes:** Equipo de desarrollo  
**Objetivo:** Documentación, trazabilidad y cierre de gestión.

**Realizado:**

- Actualización de US/TK/TC/AUT/ACC con criterios y pasos de prueba.
- Publicación de páginas Wiki: Testing Sprint 2, Ciberseguridad, Accesibilidad, Enlaces.
- Registro de ceremonias Planning, Review y Retrospective.
- Actualización del README del repositorio con flujo Sprint 2.

**Próximo trabajo:**

- Review formal del incremento.
- Retrospective e Idea Board.
- Merge a `main`, Release APK y links finales de videos/planilla.

**Impedimentos:**

- Entregables de evidencia externa (Drive/Release) en cierre.

---

# Sprint Review

**Sprint:** Sprint 2  
**Issue:** [#141](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/141)  
**Participantes:** Equipo de desarrollo  
**Fecha:** 13/10/2026  
**Duración:** 45'  
**Modalidad:** Virtual

## Objetivo

Inspeccionar el incremento del Sprint 2, validar la integración con la API, la autenticación JWT, los CRUD y los flujos de seguridad, y acordar el cierre de evidencias para la corrección en `main`.

## Incremento presentado

Durante la Review se presenta la versión funcional correspondiente al Sprint 2, incluyendo:

- Splash y navegación base heredada del Sprint 1.
- Login JWT y cierre de sesión.
- Registro con contraseña robusta.
- Main con oportunidades reales desde la API.
- Detalle y postulación autenticada.
- Perfil y control de acceso sin sesión.
- Mensajes (lectura, respuesta, no leídos).
- Contacto con persistencia en backend.
- Organización y CRUD de ofertas.
- Uso del token en solicitudes protegidas.
- Indicadores de carga y validaciones de formularios.
- Avances de testing unitario y dependencias de automatización.
- Documentación Wiki de Testing, Ciberseguridad y Accesibilidad.

## Validación

Se verifican los recorridos principales:

1. Registro o login desde la app.
2. Acceso a una función protegida con token.
3. Listado → detalle → postulación.
4. Mensajes o perfil.
5. Contacto enviado.
6. Organización: publicar / pausar oferta.
7. Intento fallido de login y rechazo de contraseña débil.

El incremento cumple el objetivo funcional del Sprint 2; el cierre administrativo (main, APK, videos) queda como acuerdo de entrega.

## Feedback recibido

- Priorizar la publicación en `main` porque es la única rama de corrección.
- Completar evidencias de automatización de red/UI/API y Scanner/TalkBack.
- Mantener IEEE830 y planilla de Test Cases alineados al incremento.
- Incluir en el video grupal a todo el equipo y no superar los 3 minutos.

## Decisiones y acuerdos

- Realizar release `develop` → `main` con APK adjunto en GitHub Releases.
- Publicar en Wiki los links definitivos de videos, planilla Sprint 2, matriz e Ideaboardz.
- Dejar Issues AUT/ACC en Testing (QA) hasta tener reportes en verde o justificación documentada.
- Conservar el formato de US con Criterios de Aceptación + pasos de prueba.

## Evidencias

- Capturas: [Google Drive](https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing)
- Video demo Sprint 2: ver [Enlaces y accesos](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Enlaces-y-accesos)
- Video ciberseguridad: ver mismo apartado
- Repositorio: https://github.com/devcordoba/mano-a-mano-mobile-security-testing
- API: https://mano-a-mano-deploy.vercel.app/
- Documentación del Sprint: este apartado de la Wiki

---

# Sprint Retrospective

**Sprint:** Sprint 2  
**Issue:** [#142](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/142)  
**Participantes:** Equipo de desarrollo  
**Fecha:** 13/10/2026  
**Duración:** 30'  
**Modalidad:** Virtual  
**Idea Board:** [Ideaboardz – Sprint 2 Mano a Mano](https://ideaboardz.com/for/Sprint2ManoAMano/0000000) *(reemplazar por el tablero real del equipo al crear/compartir el enlace definitivo)*

## Objetivo

Analizar el desarrollo del Sprint 2, identificar prácticas efectivas, detectar dificultades y definir acciones concretas de mejora hacia la defensa del proyecto.

## ¿Qué funcionó bien?

- Se logró la integración real con la API y el uso de JWT desde la app.
- Se implementaron los flujos de voluntario y el CRUD de organización/ofertas.
- El equipo trabajó con ramas feature por integrante y releases hacia develop.
- Se cargaron Issues US/TK/TC/AUT/ACC/ceremonias en el Milestone Sprint 2.
- La suite unitaria superó el mínimo de 15 tests.
- La Wiki quedó organizada por Testing, Ciberseguridad, Accesibilidad y enlaces externos.
- Se corrigieron problemas de navegación (Perfil sin sesión) y de UX en formularios.

## ¿Qué se puede mejorar?

- Adelantar la automatización de red, UI y colección Postman (no concentrarla al final).
- Publicar capturas, planilla y videos en Drive de forma continua.
- Integrar a `main` con mayor frecuencia para no acumular riesgo de entrega.
- Completar el Informe de Accesibilidad con Scanner y TalkBack antes del límite.
- Unificar criterios de DoD de Issues con el lenguaje de prueba del usuario final.

## Acciones de mejora

| Acción | Responsable | Prioridad |
|---|---|---|
| Completar AUT-NET, AUT-API, AUT-UI y adjuntar reportes | Testing + desarrollo | Alta |
| Release a `main` + APK en GitHub Releases | Scrum Master + equipo | Alta |
| Publicar videos demo y ciberseguridad; pegar links en Wiki | Todo el equipo | Alta |
| Cerrar Accesibilidad.md con evidencias y bugs/justificación | Testing / ACC | Alta |
| Actualizar IEEE830, planilla Sprint 2 y matriz de trazabilidad | PO + testing | Media |
| Crear Ideaboardz definitivo y reemplazar el enlace placeholder | Scrum Master | Media |

## Resultado de la Retrospective

El equipo reconoce como logro central la app integrada y usable con API real, y como principal riesgo el cierre administrativo de la evidencia (`main`, APK, videos y reportes). Las acciones definidas se ejecutan de inmediato para no quedar fuera de la fecha de corrección.

---

# Evidencias generales del Sprint

Como evidencia del trabajo realizado durante el Sprint 2 se incluyen:

- Capturas de pantallas y flujos: [Drive](https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing)
- README actualizado con funcionalidades y flujo: [README.md](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/blob/develop/README.md)
- Testing (plan, pirámide, TC, AUT): [Testing](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Testing)
- Ciberseguridad (políticas, SEC, JWT): [Ciberseguridad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Ciberseguridad)
- Accesibilidad: [Accesibilidad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Accesibilidad)
- Enlaces externos obligatorios: [Enlaces y accesos](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Enlaces-y-accesos)
- Issues y Tasks: [Milestone Sprint 2](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/milestone/2)
- Tablero Kanban: https://github.com/orgs/devcordoba/projects/19
- Bitácora / Planning Poker: [bitacora](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/bitacora)

## Estado del Sprint

**Resultado:** **Completado a nivel de incremento funcional y documentación de ceremonias**

**Observaciones:** La aplicación del Sprint 2 queda integrada con la API, con autenticación JWT, CRUD, mensajes, contacto y bases de testing/ciberseguridad documentadas. Para la corrección docente debe consolidarse el mismo incremento en la rama **`main`** con Release APK y los links finales de videos/planilla en la Wiki.
