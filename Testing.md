# Testing

## 1. Accesos formales

| Documento | Acceso |
|---|---|
| Plan de Pruebas IEEE 829 (Docs / PDF) | https://drive.google.com/drive/folders/1XJe9pmXjDZ7wgoNAfDap_Yj6ebKeTi1F?usp=sharing |
| Planilla de Test Cases | Falta |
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
| UI instrumentada | 3 flujos críticos | Espresso + Screen Objects | 3 | Humo de navegación/negocio |
| Sistema | Permisos / otras apps | UI Automator | 0 — ver justificación | La app no pide permisos peligrosos en runtime |
| E2E Appium | APK como usuario final | Appium | Deseable / pendiente | Costo alto; smoke opcional |
| Accesibilidad | WCAG 2.2 AA mobile + Android | AccessibilityChecks + Scanner + TalkBack | Ver Informe ACC | Calidad no funcional |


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

## 4. Resultados

| Suite | Último resultado | Evidencia |
|---|---|---|
| Unitarias | _(PEGAR: OK/FAIL + fecha)_ | _(link Drive o Actions)_ |
| Cobertura | _(PEGAR %)_ | _(link HTML)_ |
| MockWebServer | _(PEGAR)_ | _(incluido en unitarias)_ |
| Newman / Postman | _(PEGAR)_ | _(HTML Newman)_ |
| Espresso | _(PEGAR)_ | _(reporte Gradle)_ |
| Accesibilidad | Ver Wiki Accesibilidad | Scanner + TalkBack |

## 5. Accesibilidad

- Informe: [Accesibilidad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Accesibilidad)
- Issues `accesibilidad`: https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues?q=label%3Aaccesibilidad
- Criterio ATF: 0 errores en `AccessibilityChecks`; excepciones justificadas = bug