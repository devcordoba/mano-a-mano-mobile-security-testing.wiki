# Testing

## 1. Accesos formales

| Documento | Acceso |
|---|---|
| Plan de Pruebas IEEE 829 (Docs / PDF) | https://drive.google.com/drive/folders/1XJe9pmXjDZ7wgoNAfDap_Yj6ebKeTi1F?usp=sharing |
| Planilla de Test Cases | https://docs.google.com/spreadsheets/d/1bYM9B_kyzSDDt-9H_QxVX2GxPG4dDW1vGQjHmeP1mgE/edit?usp=sharing |
| Matriz de trazabilidad | https://docs.google.com/spreadsheets/d/1KsFpHyAU--gWrPhY0UA38BaTII74Xxm6/edit?usp=sharing&ouid=108788864342246431843&rtpof=true&sd=true |
| Evidencias (capturas / videos / reportes) | [Carpeta Drive](https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing) |
| Informe de Accesibilidad | [Accesibilidad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Accesibilidad) |
| APK bajo prueba | [Release v1.0](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/releases/tag/v1.0) |
| Kanban | [Proyecto 19](https://github.com/orgs/devcordoba/projects/19) |

## 2. Estrategia de automatización

| Capa | Qué se prueba | Herramienta | Cantidad (repo) | ¿Por qué se automatizó? |
|---|---|---|---|---|
| Unitaria JVM | Validadores, sesión, mappers, formatos, errores HTTP | JUnit (+ Mockito donde aplica) | ≥ 15 (hay ~56) | Repetitivas, deterministas, baratas |
| Integración de red | Parseo login/errores/timeouts sin red real | MockWebServer + Retrofit | ≥ 5 | Contrato cliente estable |
| API externa | Contrato HTTP de endpoints que usa la app | Postman + Newman | 1 colección | Caja negra contra deploy |


## 3. Cómo ejecutar las pruebas

### Requisitos previos

- JDK 17 (o el del proyecto) y Android SDK
- Emulador o dispositivo API ≥ 24 (recomendado API 30)
- `local.properties` con `sdk.dir=...`
- Node.js + Newman para la colección API

### Comandos

```bash
# Unitarias JVM
./gradlew testDebugUnitTest

# Cobertura unitaria (si el plugin/reportes están habilitados)
./gradlew createDebugUnitTestCoverageReport

# Instrumentadas (emulador/dispositivo conectado)
./gradlew connectedDebugAndroidTest

# API (desde tests/api)
newman run ManoAMano-API.postman_collection.json -e ManoAMano-Deploy.postman_environment.json -r cli,htmlextra
```

# Justificación AUT-SYS-01 - UI Automator

**Código:** AUT-SYS-01  
**Issue:** https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/151  
**Fecha:** 13/10/2026  

## Decisión

**No se implementa un flujo UI Automator** en este incremento. Se documenta la justificación según el enunciado ABP (“si la app no tiene este tipo de interacción, se documenta la justificación en la planilla”).

## Por qué no aplica

1. La aplicación **no solicita en runtime** permisos peligrosos típicos (ubicación, cámara, notificaciones push del sistema) que generen un diálogo `PermissionController` del SO a automatizar.
2. Los intents de Contacto (`mailto:` / `tel:`) abren apps externas; eso se valida **manualmente** (casos CON-03-N / CON-04-N) porque depende del emulador/dispositivo y no es un permiso runtime de la app.
3. El costo de estabilizar resource-ids del sistema entre API levels supera el beneficio frente a los 3 flujos Espresso ya automatizados + casos manuales de contacto.

## Mitigación

| Riesgo | Mitigación |
|---|---|
| Regresión en mailto/tel | Casos manuales CON-03-N / CON-04-N en planilla |
| Permisos futuros | Si se agrega cámara/ubicación, crear AUT-SYS-02 con `UiDevice` + Screen Object `PermissionDialog` |

## Dependencia

`androidx.test.uiautomator:uiautomator` permanece en `app/build.gradle` para cuando aplique.
