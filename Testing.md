# Plan de Pruebas de Software

**Proyecto:** Mano a Mano  
**Fecha:** 14/09/2026  
**Versión:** 1.0

---

# Tabla de contenido

1. [Historial de Versiones](#1-historial-de-versiones)
2. [Información del Proyecto](#2-información-del-proyecto)
3. [Aprobaciones](#3-aprobaciones)
4. [Resumen Ejecutivo](#4-resumen-ejecutivo)
5. [Alcance de las Pruebas](#5-alcance-de-las-pruebas)
   - [Elementos de Pruebas](#51-elementos-de-pruebas)
   - [Nuevas Funcionalidades a Probar](#52-nuevas-funcionalidades-a-probar)
   - [Pruebas de Regresión](#53-pruebas-de-regresión)
   - [Funcionalidades a No Probar](#54-funcionalidades-a-no-probar)
6. [Enfoque de Pruebas (Estrategia)](#6-enfoque-de-pruebas-estrategia)
7. [Criterios de Aceptación o Rechazo](#7-criterios-de-aceptación-o-rechazo)
8. [Criterios de Suspensión](#8-criterios-de-suspensión)
9. [Criterios de Reanudación](#9-criterios-de-reanudación)
10. [Entregables](#10-entregables)
11. [Recursos](#11-recursos)
    - [Requerimientos de Entornos - Hardware](#111-requerimientos-de-entornos---hardware)
    - [Requerimientos de Entornos - Software](#112-requerimientos-de-entornos---software)
    - [Herramientas de Pruebas Requeridas](#113-herramientas-de-pruebas-requeridas)
    - [Personal](#114-personal)
    - [Entrenamiento](#115-entrenamiento)
12. [Planificación y Organización](#12-planificación-y-organización)
    - [Procedimientos para las Pruebas](#121-procedimientos-para-las-pruebas)
    - [Matriz de Responsabilidades](#122-matriz-de-responsabilidades)
    - [Cronograma](#123-cronograma)
13. [Premisas](#13-premisas)
14. [Dependencias y Riesgos](#14-dependencias-y-riesgos)
15. [Referencias](#15-referencias)
16. [Glosario](#16-glosario)

---

# 1. Historial de Versiones

| Fecha | Versión | Autor | Organización | Descripción |
|---|---|---|---|---|
| 14/09/2026 | 1.0 | Equipo de desarrollo | Mano a Mano | Elaboración inicial del Plan de Pruebas de Software correspondiente al Sprint 1. |

---

# 2. Información del Proyecto

| Campo | Información |
|---|---|
| Empresa / Organización | Proyecto académico ISPC |
| Proyecto | Mano a Mano |
| Fecha de preparación | 14/09/2026 |
| Cliente | Módulo: Programador de Aplicaciones para Móviles - ISPC |
| Patrocinador principal | - |
| Gerente / Líder de Proyecto | Equipo de desarrollo |
| Gerente / Líder de Pruebas de Software | Equipo de desarrollo |

---

# 3. Aprobaciones

| Nombre y Apellido | Cargo | Departamento u Organización | Fecha | Firma |
|---|---|---|---|---|
| Lanfranco Darel Caballero | Scrum Master / Developer | Mano a Mano - ISPC | 14/09/2026 | - |
| Gonzalo Quiroga | Product Owner / Developer | Mano a Mano - ISPC | 14/09/2026 | - |

---

# 4. Resumen Ejecutivo

El presente documento define el **Plan de Pruebas de Software** para la aplicación móvil **Mano a Mano**, desarrollada en el marco del Módulo: Programador de Aplicaciones para Móviles de la Tecnicatura Superior en Desarrollo Web y Aplicaciones Digitales del ISPC.

El propósito del plan es establecer el alcance, estrategia, recursos, responsabilidades, criterios y procedimientos necesarios para verificar el correcto funcionamiento del incremento desarrollado durante el **Sprint 1**.

Durante este Sprint se desarrolló la estructura base de la aplicación Android, las principales interfaces, la identidad visual y la navegación entre las distintas `Activities`.

Las pruebas del Sprint 1 se concentran principalmente en la verificación funcional de las interfaces y los flujos de navegación. También se verificará la transferencia de información entre Activities y la correcta visualización de los datos de ejemplo utilizados durante esta etapa.

La integración con la API REST, la persistencia de datos, las operaciones CRUD, la autenticación funcional, JWT y la autorización por roles forman parte del alcance previsto para el **Sprint 2**, por lo que no constituyen funcionalidades ejecutables dentro del alcance funcional del presente Sprint.

El plan contempla pruebas funcionales, de navegación, de interfaz y de usabilidad básica, junto con el registro de evidencias y defectos encontrados durante la ejecución.

---

# 5. Alcance de las Pruebas

Las pruebas estarán orientadas a verificar que las funcionalidades implementadas durante el Sprint 1 cumplan con los criterios de aceptación definidos para las User Stories correspondientes.

El alcance comprende:

- Inicio y ejecución de la aplicación.
- Pantalla Splash.
- Pantalla Login.
- Pantalla Registro.
- Pantalla Main.
- Visualización de oportunidades mediante datos de ejemplo.
- Pantalla Detalle.
- Transferencia de información entre Activities.
- Pantalla Contacto.
- Navegación entre Activities.
- Regreso desde las pantallas secundarias.
- Coherencia visual de las interfaces.
- Visualización correcta de los componentes de la interfaz.

## 5.1 Elementos de Pruebas

Los principales elementos que serán sometidos a pruebas son:

| Elemento | Descripción |
|---|---|
| Splash | Pantalla inicial de la aplicación. |
| Login | Pantalla de acceso de usuarios. |
| Registro | Pantalla destinada al proceso inicial de registro. |
| Main | Pantalla principal donde se presentan las oportunidades. |
| Detalle | Pantalla que muestra la información de una oportunidad seleccionada. |
| Contacto | Pantalla con información de contacto del proyecto. |
| Navegación | Flujo entre las diferentes Activities. |
| Transferencia de datos | Información enviada desde Main hacia Detalle. |
| Identidad visual | Logo, colores, estilos y distribución de componentes. |

---

## 5.2 Nuevas Funcionalidades a Probar

Desde el punto de vista del usuario, durante el Sprint 1 se probarán las siguientes funcionalidades:

### Acceso a la aplicación

El usuario debe poder iniciar la aplicación y visualizar correctamente la pantalla inicial.

### Acceso a Login

El usuario debe poder acceder a la pantalla de inicio de sesión y visualizar correctamente los campos y controles definidos.

### Acceso a Registro

El usuario debe poder acceder a la pantalla de registro desde el flujo correspondiente y visualizar los elementos definidos.

### Visualización de oportunidades

El usuario debe poder visualizar oportunidades utilizando los datos de ejemplo incorporados durante el Sprint 1.

### Consulta del detalle

El usuario debe poder seleccionar una oportunidad y acceder a una pantalla donde se muestre la información correspondiente.

### Transferencia de información

La información seleccionada en la pantalla principal debe ser transferida correctamente hacia la pantalla de detalle.

### Regreso a la pantalla anterior

El usuario debe poder regresar desde Detalle hacia Main y desde las demás Activities cuando corresponda.

### Acceso a Contacto

El usuario debe poder acceder a la pantalla de contacto y visualizar correctamente la información disponible.

### Navegación general

El usuario debe poder recorrer las pantallas implementadas siguiendo el flujo definido para la aplicación.

---

## 5.3 Pruebas de Regresión

Las pruebas de regresión tienen como objetivo verificar que los cambios realizados durante el desarrollo no hayan afectado funcionalidades previamente implementadas.

Para el Sprint 1 se consideran principalmente las siguientes pruebas:

- Verificar que la aplicación continúe iniciándose correctamente después de cada modificación.
- Verificar que la navegación previamente implementada continúe funcionando.
- Verificar que Login y Registro mantengan su correcta visualización.
- Verificar que Main continúe mostrando las oportunidades de ejemplo.
- Verificar que el acceso a Detalle continúe funcionando.
- Verificar que la transferencia de información hacia Detalle no se vea afectada.
- Verificar que el regreso desde Detalle hacia Main continúe funcionando.
- Verificar que Contacto continúe siendo accesible.
- Verificar que los cambios visuales no produzcan errores en otras Activities.

Las pruebas de regresión se repetirán cuando una modificación pueda afectar directa o indirectamente alguna de estas funcionalidades.

---

## 5.4 Funcionalidades a No Probar

Durante el Sprint 1 no se ejecutarán pruebas funcionales sobre características que todavía no forman parte del incremento implementado.

| Funcionalidad | Motivo |
|---|---|
| Integración con API REST | Prevista para Sprint 2. |
| Conexión con base de datos remota | Prevista para Sprint 2. |
| Persistencia de información | No implementada durante Sprint 1. |
| CRUD de oportunidades | Previsto para Sprint 2. |
| Registro real de usuarios | La pantalla de Registro es únicamente parte de la interfaz durante Sprint 1. |
| Autenticación funcional | Prevista para Sprint 2. |
| JWT | Previsto para Sprint 2. |
| Autorización por roles | Prevista para Sprint 2. |
| Gestión real de postulaciones | Prevista para Sprint 2. |
| Comunicación real con organizaciones | Fuera del incremento del Sprint 1. |

El riesgo asumido consiste en que estas funcionalidades aún no han sido validadas funcionalmente. Su validación se realizará durante el Sprint 2 una vez implementada la integración con el backend.

---

# 6. Enfoque de Pruebas (Estrategia)

La estrategia de pruebas del Sprint 1 estará basada principalmente en pruebas funcionales y de interfaz.

Se utilizarán los siguientes tipos de pruebas:

### Pruebas funcionales

Permitirán comprobar que las funcionalidades implementadas respondan de acuerdo con los criterios de aceptación definidos para cada User Story.

### Pruebas de navegación

Permitirán verificar que los usuarios puedan desplazarse correctamente entre las Activities y regresar a la pantalla anterior cuando corresponda.

### Pruebas de interfaz

Permitirán comprobar la correcta visualización de los componentes, textos, imágenes, botones, campos y demás elementos visuales.

### Pruebas de usabilidad

Permitirán verificar que la navegación y presentación de las interfaces sean claras y comprensibles para el usuario.

### Pruebas de transferencia de información

Permitirán verificar que los datos seleccionados en Main sean enviados correctamente hacia Detalle.

### Pruebas de regresión

Se ejecutarán después de modificaciones que puedan afectar funcionalidades previamente verificadas.

### Pruebas exploratorias

Se realizarán recorridos libres de la aplicación para detectar comportamientos no contemplados inicialmente en los casos de prueba.

---

# 7. Criterios de Aceptación o Rechazo

Una funcionalidad será considerada **aceptada** cuando:

- Cumpla los criterios de aceptación definidos para la User Story.
- La navegación correspondiente funcione correctamente.
- Los elementos de la interfaz sean visibles y utilizables.
- La aplicación no presente errores críticos durante la ejecución.
- La información transferida entre Activities sea correcta.
- Las pruebas funcionales asociadas sean satisfactorias.
- Las evidencias correspondientes hayan sido registradas.

Una funcionalidad será considerada **rechazada** cuando:

- No cumpla uno o más criterios de aceptación.
- Impida continuar con el flujo principal de la aplicación.
- Produzca errores que provoquen el cierre inesperado de la aplicación.
- No permita acceder a una Activity requerida.
- Transfiera información incorrecta entre pantallas.
- Presente defectos que afecten significativamente la utilización de la aplicación.

---

# 8. Criterios de Suspensión

Las pruebas podrán suspenderse temporalmente cuando:

- La aplicación no pueda iniciar o ejecutarse.
- Exista un error crítico que impida continuar con la ejecución.
- Una funcionalidad necesaria para ejecutar otros casos de prueba se encuentre bloqueada.
- Se produzcan errores recurrentes que impidan obtener resultados confiables.
- El entorno de pruebas no se encuentre disponible.

La suspensión deberá registrarse junto con el motivo y los casos de prueba afectados.

---

# 9. Criterios de Reanudación

Las pruebas podrán reanudarse cuando:

- Se haya corregido el defecto que provocó la suspensión.
- La aplicación vuelva a iniciar y ejecutarse correctamente.
- El entorno de pruebas vuelva a estar disponible.
- La funcionalidad bloqueante haya sido corregida.
- Se haya generado una nueva versión de la aplicación disponible para pruebas.

Luego de la reanudación se deberán repetir los casos afectados por la suspensión.

---

# 10. Entregables

Como resultado del proceso de pruebas se generarán o actualizarán los siguientes entregables:

- Plan de Pruebas de Software.
- Casos de prueba.
- Evidencias de ejecución.
- Registro de resultados.
- Reporte de bugs.
- Evidencias de defectos encontrados.
- Registro de correcciones.
- Resultados de pruebas de regresión.
- Documentación de pruebas incorporada a la Wiki del proyecto.

---

# 11. Recursos

## 11.1 Requerimientos de Entornos - Hardware

Para ejecutar las pruebas se requiere:

- Computadora de desarrollo con capacidad para ejecutar Android Studio.
- Dispositivo Android físico.
- Conectividad de red cuando sea necesaria para obtener recursos del proyecto.
- Espacio de almacenamiento suficiente para el proyecto, herramientas y evidencias.
- Recursos necesarios para ejecutar el emulador Android en caso de utilizarlo.

---

## 11.2 Requerimientos de Entornos - Software

El entorno de pruebas contempla:

- Sistema operativo compatible con Android Studio.
- Android Studio.
- Android SDK.
- Java/JDK compatible con el proyecto.
- Aplicación Android Mano a Mano.
- Git.
- GitHub.
- Dispositivo físico android.
- Herramientas de captura de pantalla para registrar evidencias.

Durante el Sprint 1 no se requiere disponer de la API REST ni de la base de datos remota para ejecutar las pruebas funcionales correspondientes al incremento.

---

## 11.3 Herramientas de Pruebas Requeridas

Las principales herramientas y técnicas utilizadas son:

| Herramienta / Técnica | Utilización |
|---|---|
| Android Studio | Compilación, ejecución y depuración de la aplicación. |
| Dispositivo Android | Pruebas sobre hardware real cuando se encuentre disponible. |
| Git / GitHub | Control de versiones y seguimiento del desarrollo. |
| GitHub Issues | Registro y seguimiento de tareas y defectos. |
| GitHub Projects | Gestión del flujo de trabajo mediante Kanban. |
| Capturas de pantalla | Registro de evidencias. |
| Pruebas manuales | Verificación funcional y de navegación. |

---

## 11.4 Personal

El proceso de pruebas será realizado por los integrantes del equipo de desarrollo, distribuyendo las actividades de acuerdo con las necesidades del Sprint.

| Integrante | Rol | Participación en pruebas |
|---|---|---|
| Lanfranco Darel Caballero | Scrum Master / Developer | Coordinación y ejecución de pruebas. |
| Gonzalo Quiroga | Product Owner / Developer | Validación de criterios de aceptación y pruebas funcionales. |
| Gabriel Nata | Developer | Ejecución de pruebas y registro de resultados. |
| Lucas Monzón | Developer | Ejecución de pruebas y validación funcional. |
| Ivo Konstantinow | Developer | Ejecución de pruebas y validación de interfaz. |
| Tomás Huespe | Developer | Testing, documentación y registro de evidencias. |
| Kevin Agustín Astrada | Developer | Ejecución de pruebas y validación funcional. |

---

## 11.5 Entrenamiento

No se requiere un entrenamiento especializado para ejecutar las pruebas del Sprint 1.

Los integrantes deben conocer:

- Funcionamiento básico de Android Studio.
- Ejecución de aplicaciones Android.
- Uso básico de Git y GitHub.
- Flujo de trabajo mediante Issues y Kanban.
- Procedimiento para registrar casos de prueba.
- Procedimiento para registrar evidencias y bugs.

---

# 12. Planificación y Organización

## 12.1 Procedimientos para las Pruebas

Las pruebas se realizarán siguiendo el siguiente procedimiento:

1. Identificar la funcionalidad que será probada.
2. Verificar los criterios de aceptación de la User Story correspondiente.
3. Preparar el entorno de prueba.
4. Ejecutar el caso de prueba.
5. Registrar el resultado obtenido.
6. Comparar el resultado obtenido con el resultado esperado.
7. Registrar evidencias mediante capturas o registros correspondientes.
8. Registrar un bug cuando exista una diferencia entre el resultado esperado y el obtenido.
9. Corregir el defecto cuando corresponda.
10. Ejecutar nuevamente la prueba.
11. Realizar pruebas de regresión cuando los cambios puedan afectar funcionalidades previamente verificadas.
12. Registrar el resultado final en la documentación del proyecto.

---

## 12.2 Matriz de Responsabilidades

| Actividad | Scrum Master | Product Owner | Developers |
|---|---|---|---|
| Definir alcance de pruebas | R | A | C |
| Preparar casos de prueba | R | C | R |
| Ejecutar pruebas | R | R | R |
| Validar criterios de aceptación | C | A | R |
| Registrar bugs | R | C | R |
| Corregir defectos | C | C | R |
| Ejecutar regresión | R | C | R |
| Validar resultado final | C | A | R |
| Documentar evidencias | R | C | R |

**Referencias:**  
- **R:** Responsable de ejecutar la actividad.
- **A:** Responsable de aprobar o validar.
- **C:** Consultado durante la actividad.

---

## 12.3 Cronograma

| Actividad | Sprint | Fecha / período | Resultado esperado |
|---|---|---|---|
| Elaboración del Plan de Pruebas | Sprint 1 | Durante el Sprint | Plan documentado |
| Diseño de casos de prueba | Sprint 1 | Durante el Sprint | Casos definidos |
| Pruebas de interfaces | Sprint 1 | Durante el Sprint | Interfaces verificadas |
| Pruebas de navegación | Sprint 1 | Durante el Sprint | Flujo de navegación validado |
| Pruebas de transferencia de información | Sprint 1 | Durante el Sprint | Datos entre Activities verificados |
| Registro de evidencias | Sprint 1 | Durante el Sprint | Evidencias documentadas |
| Registro y corrección de bugs | Sprint 1 | Durante el Sprint | Defectos gestionados |
| Pruebas de regresión | Sprint 1 | Durante el Sprint | Funcionalidades previamente implementadas verificadas |
| Cierre del plan | Sprint 1 | 15/09/2026 | Resultados documentados |

---

# 13. Premisas

Para la ejecución del presente Plan de Pruebas se consideran las siguientes premisas:

- La aplicación podrá ser compilada y ejecutada correctamente.
- El entorno de desarrollo estará disponible durante la ejecución de las pruebas.
- Los integrantes del equipo tendrán acceso al repositorio de GitHub.
- Se dispondrá de dispositivo físico Android para ejecutar la aplicación.
- Los datos utilizados durante el Sprint 1 serán datos de ejemplo.
- La integración con el backend no será necesaria para las pruebas funcionales del Sprint 1.
- Las funcionalidades correspondientes al backend serán verificadas durante el Sprint 2.
- Los casos de prueba y evidencias serán documentados en la Wiki del proyecto.
- Los defectos encontrados serán registrados y gestionados mediante las herramientas utilizadas por el equipo.

---

# 14. Dependencias y Riesgos

| Riesgo / Dependencia | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Cambios en las interfaces durante el Sprint | Media | Medio | Ejecutar pruebas de regresión después de modificaciones relevantes. |
| Errores de navegación entre Activities | Media | Alto | Probar sistemáticamente los recorridos definidos. |
| Errores en la transferencia de información | Media | Alto | Verificar los datos enviados y recibidos entre Activities. |
| Problemas de compilación | Baja | Alto | Realizar compilaciones periódicas durante el desarrollo. |
| Incompatibilidad con determinados dispositivos Android | Media | Medio | Realizar pruebas en un dispositivo físico Android. |
| Disponibilidad limitada de dispositivos físicos | Media | Medio | Utilizar el emulador Android como entorno alternativo. |
| Cambios de alcance durante el Sprint | Media | Medio | Gestionar los cambios mediante el Product Backlog y el seguimiento del Sprint. |
| Integración futura con API | Media | Alto | Mantener separada la interfaz de la comunicación con el backend. |
| Disponibilidad de los integrantes | Media | Medio | Redistribuir las tareas y responsabilidades cuando sea necesario. |

---

# 15. Referencias

Para la elaboración y ejecución del presente Plan de Pruebas se consideran como referencias:

- **ERS / IEEE 830 de Mano a Mano.**
- **Product Backlog de Mano a Mano.**
- **Sprint Backlog del Sprint 1.**
- User Stories US-01 a US-05.
- Criterios de aceptación de las User Stories.
- Definition of Done del Sprint 1.
- Wiki del proyecto Mano a Mano.
- GitHub Issues del proyecto.
- GitHub Projects / Kanban.
- Documentación de arquitectura y diseño del proyecto.
- Documentación correspondiente al Sprint 1.
- Planificación y evidencias de las pruebas realizadas.

---

# 16. Glosario

| Término | Definición |
|---|---|
| **Mano a Mano** | Aplicación móvil orientada a conectar personas interesadas en realizar voluntariado con organizaciones que ofrecen oportunidades. |
| **Android** | Sistema operativo móvil sobre el cual se desarrolla la aplicación. |
| **Activity** | Componente de Android utilizado para representar una pantalla o interacción dentro de la aplicación. |
| **API REST** | Interfaz que permitirá la comunicación entre la aplicación móvil y el backend. |
| **Backend** | Componente del sistema encargado de la lógica de negocio, servicios y acceso a los datos. |
| **CRUD** | Operaciones de crear, consultar, modificar y eliminar información. |
| **Django** | Framework utilizado para el desarrollo del backend. |
| **Django REST Framework** | Framework utilizado para implementar servicios REST en Django. |
| **MySQL** | Sistema de gestión de base de datos utilizado por el proyecto. |
| **JWT** | Mecanismo previsto para la autenticación mediante tokens. |
| **Sprint** | Iteración de trabajo dentro de Scrum durante la cual se desarrolla un incremento del producto. |
| **User Story** | Descripción de una necesidad o funcionalidad desde la perspectiva del usuario. |
| **Task** | Tarea concreta utilizada para implementar una User Story. |
| **Caso de prueba** | Conjunto de condiciones, pasos y resultados esperados utilizados para verificar una funcionalidad. |
| **Prueba funcional** | Prueba destinada a verificar que una funcionalidad se comporte de acuerdo con sus requisitos. |
| **Prueba de regresión** | Prueba destinada a verificar que cambios realizados no hayan afectado funcionalidades existentes. |
| **Bug** | Defecto o comportamiento incorrecto detectado durante una prueba. |
| **Evidencia** | Registro que permite demostrar el resultado de una prueba, como una captura de pantalla. |
| **Testing** | Proceso de evaluación del software para detectar defectos y verificar el cumplimiento de los requisitos. |
| **Kanban** | Método visual utilizado para gestionar y visualizar el flujo de trabajo. |
| **GitHub** | Plataforma utilizada para alojar el repositorio, gestionar Issues y organizar el proyecto. |
| **Definition of Done** | Condiciones que deben cumplirse para considerar terminada una User Story o tarea. |