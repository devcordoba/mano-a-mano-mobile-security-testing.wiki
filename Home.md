# Bienvenido a la Wiki de Mano a Mano

**Mano a Mano** es una aplicación móvil orientada a conectar a personas interesadas en colaborar con organizaciones que ofrecen oportunidades de voluntariado.

La aplicación permitirá a los usuarios explorar convocatorias de voluntariado y encontrar propuestas de acuerdo con diferentes características, como ubicación, causa, tipo de actividad y disponibilidad.

Las organizaciones podrán publicar oportunidades, gestionar postulaciones y comunicarse con los voluntarios de manera más directa. De esta forma, Mano a Mano busca facilitar el acceso al voluntariado desde dispositivos móviles y favorecer la conexión entre las personas y las causas en las que desean participar.

Esta Wiki contiene la documentación correspondiente al desarrollo del proyecto como la planificación y seguimiento de los Sprints, las ceremonias Scrum, las pruebas, las decisiones de ciberseguridad y los incrementos realizados durante el desarrollo de la aplicación.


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