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

## 3.2. Requerimientos funcionales a validar

Los requerimientos que serán considerados para las pruebas del Sprint 1 son aquellos relacionados directamente con el incremento desarrollado.

- **RF-01:** Acceso inicial a la aplicación.
- **RF-02:** Visualización de la pantalla de Login.
- **RF-03:** Visualización de la pantalla de Registro.
- **RF-04:** Navegación entre Login y Registro.
- **RF-05:** Visualización de oportunidades en la pantalla principal.
- **RF-06:** Acceso al detalle de una oportunidad.
- **RF-07:** Transferencia de información desde Main hacia Detalle.
- **RF-08:** Regreso desde Detalle hacia Main.
- **RF-09:** Acceso a la pantalla de Contacto.
- **RF-10:** Regreso desde Contacto hacia la pantalla anterior.
- **RF-11:** Navegación entre las diferentes Activities.
- **RF-12:** Presentación coherente de los elementos visuales de la aplicación.

Estos requerimientos serán validados mediante los casos de prueba definidos para el Sprint.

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