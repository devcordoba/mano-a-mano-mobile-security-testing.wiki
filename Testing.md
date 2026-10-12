# Plan de Pruebas

**Proyecto asociado:** Mano a Mano – Aplicación móvil de voluntariado  
**Sprint:** Sprint 1 – Base de la aplicación completada
**Período:** Sprint 1  
**Versión:** 1.0

---

# 1. Objetivo del trabajo

Elaborar un **Plan de Pruebas de Software** para verificar y validar el correcto funcionamiento del incremento desarrollado durante el **Sprint 1** de **Mano a Mano**, aplicación móvil orientada a conectar personas interesadas en realizar actividades de voluntariado con organizaciones que ofrecen oportunidades de participación.

Durante este Sprint se desarrolló principalmente la estructura inicial de la aplicación, sus interfaces, identidad visual y navegación entre las diferentes pantallas.

Los objetivos principales de las pruebas del Sprint 1 son:

- Verificar que la aplicación se compile y ejecute correctamente.
- Validar la correcta visualización de las interfaces implementadas.
- Verificar la navegación entre las diferentes `Activities`.
- Validar el flujo de navegación definido para la aplicación.
- Verificar la transferencia de información entre `Activities`.
- Comprobar la correcta visualización de las oportunidades utilizando datos de ejemplo.
- Verificar el acceso a la pantalla de detalle de una oportunidad.
- Validar el funcionamiento de la pantalla de contacto.
- Verificar el regreso desde las pantallas secundarias hacia la pantalla anterior.
- Evaluar aspectos básicos de usabilidad, legibilidad y coherencia visual.
- Identificar y documentar defectos encontrados durante la ejecución de las pruebas.

---

# 2. Alcance

El presente Plan de Pruebas contempla exclusivamente las funcionalidades y componentes implementados durante el **Sprint 1**.

Las pruebas se concentran principalmente en la aplicación móvil Android y en su comportamiento visual y navegable.

Se consideran dentro del alcance:

- Estructura inicial de la aplicación.
- Inicio de la aplicación mediante Splash.
- Pantalla de Login.
- Pantalla de Registro.
- Pantalla principal (`Main`).
- Visualización de oportunidades mediante datos de ejemplo.
- Pantalla de detalle de una oportunidad.
- Pantalla de Contacto.
- Navegación entre `Activities`.
- Transferencia de información entre `Activities`.
- Regreso entre pantallas.
- Presentación visual de los elementos.
- Coherencia de la identidad visual.
- Usabilidad básica.
- Compilación y ejecución de la aplicación.

Quedan fuera del alcance del Sprint 1 las funcionalidades que serán implementadas posteriormente, entre ellas:

- Integración con la API REST.
- Conexión con la base de datos remota.
- Persistencia de información.
- Operaciones CRUD.
- Autenticación funcional.
- Implementación de JWT.
- Autorización por roles.
- Comunicación con servicios externos.
- Gestión real de usuarios y oportunidades.

Estas funcionalidades serán evaluadas en el Sprint 2 cuando formen parte del incremento correspondiente.

## Componentes

| Componente | Tecnología | Cobertura en Sprint 1 |
|---|---|---|
| Aplicación móvil | Android / Java | Interfaces, Activities, navegación y transferencia de información. |
| Datos de prueba | Datos de ejemplo | Representación de oportunidades en la interfaz. |
| Backend | Python / Django / Django REST Framework | Fuera del alcance del Sprint 1. |
| Base de datos | MySQL | Fuera del alcance del Sprint 1. |
| API REST | Django REST Framework | Fuera del alcance del Sprint 1. |

---

# 3. Estructura del Plan de Pruebas

Esta versión del documento establece la planificación de las pruebas correspondientes al incremento desarrollado durante el **Sprint 1**.

## 3.1. Introducción

**Mano a Mano** es una aplicación móvil Android orientada a facilitar el acceso a oportunidades de voluntariado y conectar a personas interesadas en participar con organizaciones.

Durante el Sprint 1 se desarrolló la base visual y navegable de la aplicación.

El incremento incluye:

- Estructura inicial del proyecto Android.
- Configuración de la aplicación.
- Activities principales.
- Layouts y recursos.
- Identidad visual.
- Pantalla Splash.
- Pantalla Login.
- Pantalla Registro.
- Pantalla Main.
- Pantalla Detalle.
- Pantalla Contacto.
- Navegación entre pantallas.
- Transferencia de información entre Activities.
- Datos de ejemplo para representar oportunidades.

Por lo tanto, las pruebas de este Sprint estarán orientadas principalmente a verificar la **interfaz, navegación, flujo de usuario y comportamiento visual**.

La integración con la API REST, la persistencia, las operaciones CRUD y los mecanismos de autenticación y seguridad funcional serán evaluados durante el Sprint 2.

---

## 3.2. Requerimientos a validar

Los requerimientos considerados para las pruebas del Sprint 1 son aquellos relacionados directamente con el incremento desarrollado. Los identificadores corresponden a los definidos en las secciones 3.1 y 3.2 del **Documento IEEE 830** del proyecto, a fin de mantener la trazabilidad entre requerimientos, User Stories y casos de prueba.

### Requerimientos Funcionales

| ID | Descripción | User Story | Test Cases |
| :-: | :-- | :-: | :-: |
| RF-19 | Presentar una pantalla de inicio al abrir la aplicación | US01 | TC-01 |
| RF-01 | Registrar nuevos usuarios | US02 | TC-03 |
| RF-02 | Iniciar sesión en la aplicación | US02 | TC-02 |
| RF-05 | Visualizar oportunidades de voluntariado disponibles | US03 | TC-05 |
| RF-20 | Buscar y filtrar oportunidades de voluntariado | US03 | TC-06 |
| RF-06 | Consultar el detalle de una oportunidad | US03 | TC-07 |
| RF-15 | Consultar información de contacto del proyecto | US04 | TC-09 |
| RF-16 | Acceder a los medios de comunicación y enlaces oficiales | US04 | TC-10 |
| RF-21 | Navegar entre las pantallas de la aplicación | US05 | TC-04, TC-12 |
| RF-22 | Regresar desde una pantalla hacia la anterior | US05 | TC-11, TC-13 |
| RF-23 | Transferir información entre pantallas de la aplicación | US03, US05 | TC-08 |

### Requerimientos No Funcionales

| ID | Descripción | Test Cases |
| :-: | :-- | :-: |
| RNF-01 | Interfaz clara, coherente y adecuada para dispositivos móviles | TC-02, TC-14 |
| RNF-07 | Separación entre interfaz móvil, lógica de negocio y persistencia | Revisión técnica |
| RNF-10 | Navegación coherente y regreso entre pantallas | TC-12, TC-13 |
| RNF-11 | Compatibilidad con dispositivos Android 5.0 (API 21) o superior | TC-01 |
| RNF-12 | Mantener la identidad visual definida para el proyecto | TC-14 |
| RNF-13 | Cumplimiento de criterios de accesibilidad: contraste de texto y áreas táctiles | TC-02, TC-14 |
| RNF-14 | Las pantallas superadas del flujo no permanecen accesibles con el botón Atrás | TC-13 |

### Requerimientos fuera del alcance del Sprint 1

Los siguientes requerimientos serán validados durante el Sprint 2, cuando formen parte del incremento correspondiente:

RF-03, RF-04, RF-07 a RF-14, RF-17, RF-18, RNF-02, RNF-03, RNF-04, RNF-05, RNF-06 y RNF-09.

Corresponden a la integración con la API REST, la persistencia de datos, las operaciones CRUD, la autenticación funcional mediante JWT y el control de acceso por roles.

---

# 3.3. Estrategia de pruebas

La estrategia de pruebas del Sprint 1 estará basada principalmente en **pruebas manuales**, debido a que el incremento se encuentra centrado en la construcción de la interfaz y la navegación de la aplicación.

## A. Tipos de pruebas a realizar

| Tipo de prueba | Descripción | Herramienta / Método |
|---|---|---|
| Pruebas funcionales | Verificar que las funcionalidades implementadas funcionen de acuerdo con los requisitos. | Planilla de pruebas manuales |
| Pruebas de navegación | Verificar el recorrido entre las diferentes Activities. | Ejecución manual |
| Pruebas de interfaz | Verificar la correcta visualización de los elementos de cada pantalla. | Android Studio / dispositivo o emulador |
| Pruebas de transferencia de datos | Verificar que la información seleccionada se transfiera correctamente entre Activities. | Ejecución manual |
| Pruebas de usabilidad | Verificar claridad, legibilidad y facilidad de navegación. | Revisión manual |
| Pruebas exploratorias | Detectar comportamientos inesperados durante el uso de la aplicación. | Ejecución manual |
| Pruebas de regresión | Verificar que modificaciones realizadas durante el Sprint no afecten funcionalidades previamente implementadas. | Planilla de pruebas |

## B. Justificación del enfoque

Durante el Sprint 1 la aplicación todavía no cuenta con la integración con el backend ni con persistencia de datos.

Por este motivo, las pruebas se concentran en comprobar que la estructura desarrollada cumpla con los requisitos definidos para este incremento.

Se priorizan:

- Navegación.
- Interfaz.
- Presentación de información.
- Transferencia entre Activities.
- Flujo de usuario.
- Usabilidad.
- Coherencia visual.

Las pruebas relacionadas con API REST, base de datos, CRUD, autenticación, JWT, autorización y seguridad funcional serán incorporadas en el Sprint 2.

## C. Entorno de pruebas

**Aplicación:** Android / Java.

**Entorno de desarrollo:** Android Studio.

**Dispositivo de prueba:** dispositivo Android físico y/o emulador.

**Sistema operativo:** Android.

**Control de versiones:** Git / GitHub.

**Datos:** datos de ejemplo cargados en la aplicación.

La configuración específica del dispositivo o emulador utilizado deberá registrarse junto con las evidencias de las pruebas.

---

# 3.4. Diseño de casos de prueba

Los casos de prueba del Sprint 1 estarán orientados a verificar las User Stories y tareas implementadas durante el Sprint.

Cada caso de prueba deberá incluir como mínimo:

- ID del caso de prueba.
- User Story o requisito relacionado.
- Módulo o funcionalidad.
- Descripción.
- Precondiciones.
- Pasos a ejecutar.
- Datos de entrada.
- Resultado esperado.
- Resultado obtenido.
- Estado.
- Evidencia.
- Observaciones.

## Estructura del Test Case

| Campo | Descripción |
|---|---|
| ID | Identificador único del caso de prueba. |
| User Story | User Story relacionada con el caso. |
| Módulo | Pantalla o funcionalidad evaluada. |
| Descripción | Qué se desea verificar. |
| Precondiciones | Condiciones necesarias antes de comenzar. |
| Pasos | Acciones que debe realizar el tester. |
| Datos de entrada | Información utilizada durante la prueba. |
| Resultado esperado | Comportamiento que debería producirse. |
| Resultado obtenido | Comportamiento observado durante la ejecución. |
| Estado | Aprobado / Fallido / Bloqueado. |
| Evidencia | Captura, video u otra evidencia. |
| Observaciones | Información adicional o acciones correctivas. |

Los casos serán registrados en la **Planilla de Test Cases** correspondiente y relacionados con las User Stories del Sprint 1.

---

# 3.5. Registro de resultados

Los resultados de los casos de prueba deberán registrarse en la planilla correspondiente.

Cada caso deberá indicar:

- **Aprobado:** el resultado obtenido coincide con el resultado esperado.
- **Fallido:** el resultado obtenido no coincide con el resultado esperado.
- **Bloqueado:** la prueba no puede ejecutarse debido a una dependencia o defecto previo.

También deberán incorporarse, cuando corresponda:

- Capturas de pantalla.
- Videos o microvideos.
- Observaciones.
- Descripción del defecto encontrado.
- Referencia al Issue correspondiente cuando exista un bug.

Cuando una prueba resulte **Fallida** y corresponda a un defecto del sistema, se deberá registrar el bug en GitHub Issues y asignarlo al tablero Kanban correspondiente.

---

# 4. Módulos considerados en el Sprint 1

## 4.1. Inicio de la aplicación

Se verificará el comportamiento inicial de la aplicación.

Ejemplos:

- Inicio correcto de la aplicación.
- Visualización de Splash.
- Continuidad del flujo hacia la pantalla correspondiente.
- Ausencia de errores críticos durante el inicio.

---

## 4.2. Login y Registro

Se verificará la presentación y navegación de las pantallas de acceso y registro.

Ejemplos:

- Visualización de Login.
- Visualización de Registro.
- Presencia de los campos y controles definidos.
- Legibilidad de los elementos.
- Navegación Login → Registro.
- Navegación Registro → Login.

**Nota:** durante el Sprint 1 se verifica la interfaz y navegación. La autenticación funcional será implementada y probada posteriormente.

---

## 4.3. Pantalla principal y oportunidades

Se verificará la presentación de las oportunidades utilizando los datos de ejemplo definidos para el Sprint.

Ejemplos:

- Acceso a Main.
- Visualización de las oportunidades.
- Correcta presentación de la información.
- Selección de una oportunidad.
- Acceso a la pantalla de detalle.

---

## 4.4. Detalle de una oportunidad

Se verificará el flujo entre la pantalla principal y el detalle.

Ejemplos:

- Seleccionar una oportunidad.
- Abrir la pantalla Detalle.
- Transferir la información correspondiente.
- Mostrar correctamente la información recibida.
- Regresar desde Detalle hacia Main.
- Verificar el flujo completo **Main → Detalle → Main**.

---

## 4.5. Pantalla de Contacto

Se verificará la disponibilidad y presentación de la información de contacto.

Ejemplos:

- Acceso a Contacto.
- Visualización de la información de contacto.
- Correcta presentación de los elementos gráficos.
- Regreso a la pantalla anterior.

---

## 4.6. Navegación general

Se verificará el recorrido general de la aplicación.

Ejemplos:

- Navegación desde Splash.
- Acceso a Login.
- Acceso a Registro.
- Acceso a Main.
- Acceso a Contacto.
- Acceso a Detalle.
- Regreso entre Activities.
- Ausencia de elementos de navegación sin destino.
- Correcto funcionamiento del flujo general.

---

## 4.7. Interfaz, usabilidad y coherencia visual

Se verificará que las diferentes pantallas mantengan una presentación coherente.

Se considerarán:

- Identidad visual definida para el proyecto.
- Logo.
- Paleta de colores.
- Tipografías.
- Distribución de elementos.
- Legibilidad.
- Coherencia entre pantallas.
- Tamaño y disposición de controles.
- Facilidad de navegación.
- Uso adecuado de los elementos de la interfaz.

---

# 5. Entregables

Como parte del proceso de pruebas del Sprint 1 se deberán disponer los siguientes elementos:

1. **Plan de Pruebas de Software.**
2. **Planilla de Test Cases.**
3. **Evidencias de ejecución.**
4. **Reporte de Bugs**, en caso de detectarse defectos.
5. **Issues de bugs cargados en GitHub.**
6. **Tablero Kanban con los bugs asignados.**
7. Documentación correspondiente dentro de la **Wiki del repositorio**.

La sección **Testing** de la Wiki deberá permitir identificar claramente:

- Plan de Pruebas.
- Planilla de Test Cases.
- Evidencias.
- Reporte de Bugs.
- Estado de las pruebas.
- Bugs registrados y su correspondiente gestión en el Kanban.

---

# 6. Criterios de evaluación

La calidad del proceso de pruebas del Sprint 1 será evaluada considerando:

- Correcta identificación de las funcionalidades desarrolladas.
- Cobertura de las User Stories del Sprint.
- Calidad y claridad de los casos de prueba.
- Definición correcta de precondiciones.
- Definición clara de resultados esperados.
- Registro de los resultados obtenidos.
- Incorporación de evidencias.
- Correcta identificación y documentación de bugs.
- Correspondencia entre los bugs detectados y los Issues de GitHub.
- Gestión de los bugs mediante el tablero Kanban.
- Verificación de la navegación entre Activities.
- Verificación de la transferencia de información.
- Evaluación de la interfaz y usabilidad.
- Presentación formal de la documentación.

---

# 7. Actualización del documento

El Plan de Pruebas es un **documento vivo** y podrá actualizarse a medida que avance el desarrollo del proyecto.

Para el Sprint 1, cualquier modificación relevante sobre las interfaces, navegación o funcionalidades implementadas deberá reflejarse en los casos de prueba correspondientes.

El documento podrá ampliarse en el Sprint 2 cuando se incorporen nuevas funcionalidades, tales como:

- Integración con la API REST.
- Persistencia de datos.
- Operaciones CRUD.
- Autenticación.
- JWT.
- Autorización por roles.
- Comunicación entre aplicación, backend y base de datos.
- Pruebas de seguridad.
- Pruebas de integración.

Los cambios deberán quedar reflejados tanto en la **Planilla de Test Cases** como en la documentación de Testing de la Wiki.


# 8. Planilla de Test Cases - SPRINT 1

## TC-01 - Visualización de la pantalla inicial.
Campo | Descripción
-- | --
ID | TC-01
User Story | US01 – Base de la aplicación
Módulo | Splash / Inicio
Descripción | Verificar que la aplicación presente correctamente la pantalla inicial al ser ejecutada.
Precondiciones | La aplicación se encuentra instalada en el dispositivo o emulador.
Pasos | 1. Ejecutar la aplicación.2. Observar la pantalla inicial.3. Esperar la transición hacia la siguiente pantalla.
Datos de entrada | No aplica.
Resultado esperado | La pantalla inicial se visualiza correctamente y la aplicación continúa su flujo de inicio sin errores.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | Sin observaciones.

## TC-02 - Visualización del formulario de Login
Campo | Descripción
-- | --
ID | TC-02
User Story | US02 – Login y Registro
Módulo | Login
Descripción | Verificar que la pantalla de Login se encuentre disponible y presente correctamente sus elementos principales.
Precondiciones | La aplicación se encuentra instalada y ejecutándose.
Pasos | 1. Acceder a la pantalla de Login.2. Observar los campos disponibles.3. Verificar la presencia de los controles correspondientes.
Datos de entrada | No aplica.
Resultado esperado | La pantalla de Login se muestra correctamente, con sus campos y controles visibles, legibles y organizados.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | Sin observaciones.

## TC-03 - Acceso a la pantalla de registro
Campo | Descripción
-- | --
ID | TC-03
User Story | US02 – Login y Registro
Módulo | Registro
Descripción | Verificar que el usuario pueda acceder a la pantalla de Registro y visualizar los campos definidos.
Precondiciones | La pantalla de Login se encuentra disponible.
Pasos | 1. Acceder a Login.2. Seleccionar la opción para registrarse.3. Observar la pantalla de Registro.4. Verificar los campos y controles disponibles.
Datos de entrada | No aplica.
Resultado esperado | Se muestra correctamente la pantalla de Registro con los campos y controles definidos para el usuario.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | Sin observaciones.

## TC-04 - Navegación entre login y usuario
Campo | Descripción
-- | --
ID | TC-04
User Story | US02 – Login y Registro
Módulo | Login / Registro
Descripción | Verificar que el usuario pueda desplazarse correctamente entre las pantallas de Login y Registro.
Precondiciones | La aplicación se encuentra ejecutándose y la pantalla de Login está disponible.
Pasos | 1. Acceder a Login.2. Seleccionar la opción de Registro.3. Verificar que se muestre Registro.4. Utilizar la opción disponible para regresar a Login.
Datos de entrada | No aplica.
Resultado esperado | La navegación entre Login y Registro funciona correctamente y cada pantalla se muestra sin errores.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | Sin observaciones.

## TC-05 - Visualización de oportunidades
Campo | Descripción
-- | --
ID | TC-05
User Story | US03 – Main y detalle
Módulo | Main / Oportunidades
Descripción | Verificar que la pantalla principal muestre correctamente las oportunidades disponibles mediante datos de ejemplo.
Precondiciones | La aplicación se encuentra ejecutándose y el usuario puede acceder a la pantalla Main.
Pasos | 1. Acceder a Main.2. Observar el listado de oportunidades.3. Verificar que las oportunidades se presenten correctamente.
Datos de entrada | Datos de oportunidades de ejemplo incluidos en la aplicación.
Resultado esperado | Se muestra el listado de oportunidades de manera correcta, ordenada y legible.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | La prueba utiliza datos de ejemplo y no requiere conexión con API.

## TC-06 - Búsqueda de oportunidades
Campo | Descripción
-- | --
ID | TC-06
User Story | US03 – Main y detalle
Módulo | Main / Búsqueda
Descripción | Verificar que la funcionalidad de búsqueda permita localizar oportunidades mediante los datos disponibles.
Precondiciones | La pantalla Main se encuentra disponible y contiene oportunidades de ejemplo.
Pasos | 1. Acceder a Main.2. Seleccionar el campo de búsqueda.3. Ingresar un término correspondiente a una oportunidad existente.4. Observar los resultados mostrados.
Datos de entrada | Término de búsqueda correspondiente a una oportunidad de ejemplo.
Resultado esperado | Se muestran las oportunidades relacionadas con el término ingresado.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | Sin observaciones.

## TC-07 - Acceso al detalle de oportunidad
Campo | Descripción
-- | --
ID | TC-07
User Story | US03 – Main y detalle
Módulo | Detalle de oportunidad
Descripción | Verificar que el usuario pueda acceder al detalle de una oportunidad desde el listado principal.
Precondiciones | Main se encuentra disponible y contiene al menos una oportunidad de ejemplo.
Pasos | 1. Acceder a Main.2. Seleccionar una oportunidad del listado.3. Observar la pantalla de detalle.
Datos de entrada | Una oportunidad de ejemplo seleccionada del listado.
Resultado esperado | Se abre la pantalla de detalle y se muestra correctamente la información correspondiente a la oportunidad seleccionada.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | Sin observaciones.

## TC-08 - Transferencia correcta de información al detalle
Campo | Descripción
-- | --
ID | TC-08
User Story | US03 – Main y detalle
Módulo | Main / Detalle
Descripción | Verificar que la información de la oportunidad seleccionada sea la misma que se presenta en su pantalla de detalle.
Precondiciones | Main contiene oportunidades de ejemplo.
Pasos | 1. Acceder a Main.2. Identificar una oportunidad y registrar visualmente sus datos.3. Seleccionarla.4. Comparar la información mostrada en el detalle con la información de la oportunidad seleccionada.
Datos de entrada | Datos de una oportunidad de ejemplo.
Resultado esperado | La información mostrada en el detalle corresponde correctamente a la oportunidad seleccionada, sin mezclar datos con otra oportunidad.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | Sin observaciones.

## TC-09 - Acceso a la pantalla de contacto
Campo | Descripción
-- | --
ID | TC-09
User Story | US04 – Contacto
Módulo | Contacto
Descripción | Verificar que el usuario pueda acceder a la pantalla de Contacto desde la navegación definida.
Precondiciones | La aplicación se encuentra ejecutándose y la navegación principal está disponible.
Pasos | 1. Acceder a la navegación principal.2. Seleccionar la opción "Contacto".3. Observar la pantalla mostrada.
Datos de entrada | No aplica.
Resultado esperado | Se accede correctamente a la pantalla de Contacto y se muestra su información sin errores.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | Sin observaciones.

## TC-10 - Consulta de medios de contacto
Campo | Descripción
-- | --
ID | TC-10
User Story | US04 – Contacto
Módulo | Contacto
Descripción | Verificar que la pantalla de Contacto presente correctamente la información y los medios disponibles para comunicarse con el proyecto.
Precondiciones | La pantalla de Contacto se encuentra disponible.
Pasos | 1. Acceder a Contacto.2. Observar la información presentada.3. Identificar los medios de contacto disponibles.4. Seleccionar un medio de contacto disponible.
Datos de entrada | Información de contacto configurada en la aplicación.
Resultado esperado | La información de contacto se muestra correctamente y el medio seleccionado permite iniciar la acción de comunicación correspondiente, cuando el dispositivo dispone de la aplicación necesaria.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | La prueba no requiere conexión con API.

## TC-11 - Regreso desde el detalle a MAIN 
Campo | Descripción
-- | --
ID | TC-11
User Story | US03 – Main y detalle
Módulo | Detalle / Navegación
Descripción | Verificar que el usuario pueda regresar correctamente desde el detalle de una oportunidad hacia la pantalla principal.
Precondiciones | El usuario se encuentra visualizando el detalle de una oportunidad.
Pasos | 1. Acceder al detalle de una oportunidad.2. Utilizar la opción de regreso disponible.3. Observar la pantalla resultante.
Datos de entrada | Una oportunidad de ejemplo.
Resultado esperado | El usuario regresa correctamente a Main y puede visualizar nuevamente el listado de oportunidades.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | Sin observaciones.

## TC-12 - Navegación entre pantallas principales
Campo | Descripción
-- | --
ID | TC-12
User Story | US05 – Navegación de Activities
Módulo | Navegación general
Descripción | Verificar que las pantallas definidas para el Sprint 1 sean accesibles mediante los mecanismos de navegación establecidos.
Precondiciones | La aplicación se encuentra instalada y funcionando.
Pasos | 1. Iniciar la aplicación.2. Acceder a las pantallas disponibles del Sprint 1 mediante los controles de navegación.3. Verificar cada destino.4. Repetir el recorrido utilizando las opciones disponibles.
Datos de entrada | No aplica.
Resultado esperado | Las pantallas definidas para el Sprint 1 son accesibles y cada elemento de navegación conduce a su destino correspondiente.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | Sin observaciones.

## TC-13 - Regreso mediante navegación del dispositivo
Campo | Descripción
-- | --
ID | TC-13
User Story | US05 – Navegación de Activities
Módulo | Navegación general
Descripción | Verificar que el botón o gesto de regreso del dispositivo permita volver a la pantalla anterior de forma coherente.
Precondiciones | El usuario se encuentra en una pantalla secundaria del Sprint 1.
Pasos | 1. Acceder a una pantalla secundaria.2. Utilizar el mecanismo de regreso del dispositivo.3. Observar la pantalla resultante.4. Repetir la prueba desde otra pantalla secundaria.
Datos de entrada | No aplica.
Resultado esperado | La aplicación regresa a la pantalla anterior correspondiente sin cerrar inesperadamente la aplicación ni producir errores de navegación.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | Sin observaciones.

## TC-14 - Coherencia visual y legilibilidad
Campo | Descripción
-- | --
ID | TC-14
User Story | US05 – Navegación de Activities
Módulo | Interfaz / Usabilidad
Descripción | Verificar que las pantallas del Sprint 1 mantengan una presentación visual coherente, clara y legible.
Precondiciones | La aplicación se encuentra instalada y las pantallas del Sprint 1 están disponibles.
Pasos | 1. Recorrer las principales pantallas de la aplicación.2. Observar textos, botones, campos, iconos y elementos de navegación.3. Verificar la legibilidad de los contenidos.4. Comparar la coherencia visual entre las diferentes pantallas.
Datos de entrada | No aplica.
Resultado esperado | Los elementos visuales son legibles, están correctamente organizados y mantienen una identidad visual coherente entre las pantallas del Sprint 1.
Resultado obtenido | Pendiente de ejecución.
Estado | Pendiente
Evidencia | Pendiente
Observaciones | Registrar cualquier inconsistencia visual detectada durante la ejecución.

# 9. Distribución de Test Cases entre los integrantes

Integrante | ID | Test Case | Descripción breve
-- | -- | -- | --
Lanfranco Darel Caballero | TC-01 | Visualización de pantalla inicial | Verificar la correcta visualización de la pantalla inicial al ejecutar la aplicación.
  | TC-08 | Transferencia de información al detalle | Verificar que la información de la oportunidad seleccionada se transfiera correctamente al detalle.
Gonzalo Quiroga | TC-02 | Visualización del formulario de Login | Verificar la correcta presentación de los campos y controles del Login.
  | TC-04 | Navegación Login / Registro | Verificar la navegación correcta entre las pantallas de Login y Registro.
Gabriel Natale | TC-09 | Acceso a la pantalla de Contacto | Verificar que el usuario pueda acceder correctamente a la pantalla Contacto.
  | TC-10 | Consulta de medios de contacto | Verificar la presentación y disponibilidad de los medios de contacto.
Lucas Monzón | TC-05 | Visualización de oportunidades | Verificar que las oportunidades de ejemplo se visualicen correctamente en Main.
  | TC-11 | Regreso desde detalle a Main | Verificar que el usuario pueda regresar correctamente desde el detalle hacia Main.
Ivo Konstantinow | TC-06 | Búsqueda de oportunidades | Verificar que la búsqueda permita localizar oportunidades disponibles.
  | TC-13 | Regreso mediante navegación del dispositivo | Verificar el funcionamiento del mecanismo de regreso del dispositivo.
Tomás Huespe | TC-03 | Acceso a la pantalla de Registro | Verificar la correcta presentación de la pantalla y sus campos de registro.
  | TC-14 | Coherencia visual y legibilidad | Verificar la coherencia visual, organización y legibilidad de las pantallas.
Kevin Agustín Astrada | TC-07 | Acceso al detalle de oportunidad | Verificar que se pueda acceder correctamente al detalle de una oportunidad.
  | TC-12 | Navegación entre pantallas principales | Verificar que las pantallas del Sprint 1 sean accesibles mediante la navegación definida.

# 10. Enlace a la [Planilla de Test Cases - SPRINT 1](https://docs.google.com/spreadsheets/d/1uBMhdVY9GxsyJlR800rtxhWvceTuhLVBA418kNF3ubE/edit?usp=drive_link)






---

# Plan de Pruebas y Automatización – SPRINT 2 (Evidencia 3)

**Sprint:** Sprint 2 – Aplicación funcional, integrada  
**Cierre ABP:** 13/10 – 23:59  
**Milestone:** [Sprint 2](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/milestone/2)

## Objetivo

Pasar de pruebas principalmente manuales (Sprint 1) a **automatización por capas** + **accesibilidad**, con trazabilidad:

**Historia de Usuario → Caso de prueba → Test automatizado (Clase#método) → Resultado → Bug**

## Estrategia de automatización (pirámide)

| Capa | Qué se prueba | Herramienta | Mínimo ABP | Estado actual del repo |
|---|---|---|---|---|
| Unitaria local (JVM) | Modelos, validadores, utilidades | JUnit + Mockito | 15 tests | ~25 `@Test` en `app/src/test` (MensajeFormato, MensajesNoLeidos, Oportunidad, Bandeja…) |
| Integración de red | API parseo/errores/timeouts sin red real | MockWebServer + Retrofit | 5 tests | Dependencia agregada · **suite a completar** → [#148 AUT-NET-01](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/148) |
| API externa | Contrato HTTP | Postman + Newman | 1 colección v2.1 | **Pendiente** `tests/api/` → [#149 AUT-API-01](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/149) |
| UI instrumentada | Flujos críticos | Espresso + Screen Objects | 3 flujos | Dependencias Espresso/Accessibility · **flujos a completar** → [#150 AUT-UI-01](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/150) |
| Sistema | Permisos / otras apps | UI Automator | 1 flujo o justificación | [#151 AUT-SYS-01](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/151) |
| E2E (deseable) | APK como usuario | Appium | 1 smoke | Deseable |
| Accesibilidad | Scanner + TalkBack + AT Checks | ACC-01 / ACC-02 | Pantallas principales | [Accesibilidad.md](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Accesibilidad) |

### Qué se automatiza y qué no

- **Sí:** validaciones deterministas, parseo, login fallido simulado, contadores de no leídos, contratos API.
- **No (justificar en planilla):** exploratorias, usabilidad subjetiva, demos de un solo uso.

## Cómo ejecutar las pruebas

### Requisitos previos

- JDK compatible con el proyecto Android
- Android SDK + emulador (API level del `minSdk`/`targetSdk` del proyecto)
- Android Studio
- `local.properties` **local** (no subir secretos; ya está en `.gitignore` cuando corresponde)
- Newman (para colección Postman), cuando exista `tests/api/`

### Comandos orientativos

```bash
# Unitarias / JVM
./gradlew test

# Instrumentadas (emulador o dispositivo)
./gradlew connectedAndroidTest

# Newman (cuando exista la colección)
newman run tests/api/mano-a-mano.postman_collection.json -e tests/api/entorno.json --reporters cli,htmlextra
```

## Issues de automatización y accesibilidad (Sprint 2)

| Código | Issue |
|---|---|
| AUT-UNIT-01 | [#136](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/136) |
| AUT-NET-01 | [#148](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/148) |
| AUT-API-01 | [#149](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/149) |
| AUT-UI-01 | [#150](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/150) |
| AUT-SYS-01 | [#151](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/151) |
| ACC-01 | [#139](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/139) |
| ACC-02 | [#152](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/152) |

## Casos de prueba funcionales Sprint 2 (TC-15 … TC-28)

Redactados desde el punto de vista de quien prueba la app (pasos reales). Ver Issues:

[#122](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/122) … [#135](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/135)

## Casos de prueba de seguridad (1 por integrante)

Ver [Ciberseguridad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Ciberseguridad) · Issues TC-SEC-01 … TC-SEC-07 (#153–#159).

## Planilla de Test Cases Sprint 2 (columnas ABP)

Actualizar la planilla agregando:

- Tipo de testing (funcional, negativa, regresión, smoke, integración, accesibilidad, compatibilidad)
- Capa (unitaria, red, instrumentada, sistema, E2E, API)
- ¿Automatizable? Sí/No + justificación
- Herramienta e ID del test (Clase#método)

**Enlace planilla Sprint 2:** _(completar Google Sheet y pegar aquí)_  
**Matriz de Trazabilidad:** _(completar enlace)_

## Resultados y reportes

| Artefacto | Ubicación |
|---|---|
| Reporte unitario / cobertura | Artifacts Gradle / Drive _(completar)_ |
| Reporte instrumentado HTML | `app/build/reports/androidTests/` |
| Newman HTML | _(completar)_ |
| GitHub Actions | _(si se configura pipeline)_ |
| Bugs | Issues etiqueta `bug` / `accesibilidad` en Kanban |

## Kanban (columnas mínimas ABP)

[Project #19](https://github.com/orgs/devcordoba/projects/19)

Product Backlog · To Do (Sprint Backlog) · In Progress · Testing (QA) · Done

Un test automatizado pasa a **Done** solo con PR revisado e integración en verde hacia la rama de entrega (`main` al cierre).

## Entregables Testing Sprint 2 (checklist)

1. [ ] Planilla TC actualizada (Tipo/Capa/Automatizable/Herramienta/ID)
2. [x] Suite unitaria ≥ 15 tests (AUT-UNIT) — presente en `develop`
3. [ ] AUT-NET (≥ 5) + colección Postman/Newman (AUT-API)
4. [ ] Espresso ≥ 3 flujos (AUT-UI) + AUT-SYS o justificación
5. [ ] Informe Accesibilidad + ≥ 3 bugs o justificación
6. [x] Milestone Sprint 2 + Issues códigos AUT/ACC + esta página Testing.md
7. [ ] Evidencias y reportes linkeados
