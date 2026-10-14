# Testing

## 1. Accesos formales

| Documento | Acceso |
|---|---|
| Plan de Pruebas IEEE 829 (Docs / PDF) | https://drive.google.com/drive/folders/1XJe9pmXjDZ7wgoNAfDap_Yj6ebKeTi1F?usp=sharing |
| Planilla de Test Cases (Sheets, una hoja por módulo + clasificación AUT) | _(PEGAR LINK Sheets)_ |
| Matriz de trazabilidad US → TC → Test automatizado → Resultado → Bug | _(PEGAR LINK Matriz)_ |
| Evidencias (capturas / videos / reportes) | [Carpeta Drive](https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing) |
| Informe de Accesibilidad | [Accesibilidad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Accesibilidad) |
| APK bajo prueba | [Release v1.0](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/releases/tag/v1.0) |
| Kanban | [Proyecto 19](https://github.com/orgs/devcordoba/projects/19) |

## 2. Estrategia de automatización (pirámide)

| Capa | Qué se prueba | Herramienta | Cantidad (repo) | ¿Por qué se automatizó? |
|---|---|---|---|---|
| Unitaria JVM | Validadores, sesión, mappers, formatos, errores HTTP | JUnit (+ Mockito donde aplica) | ≥ 15 (hay ~56) | Repetitivas, deterministas, baratas |
| Integración de red | Parseo login/errores/timeouts sin red real | MockWebServer + Retrofit | ≥ 5 | Contrato cliente estable |
| API externa | Contrato HTTP de endpoints que usa la app | Postman + Newman | 1 colección | Caja negra contra deploy |
| UI instrumentada | 3 flujos críticos | Espresso + Screen Objects | 3 | Humo de navegación/negocio |
| Sistema | Permisos / otras apps | UI Automator | 0 — ver justificación | La app no pide permisos peligrosos en runtime |
| E2E Appium | APK como usuario final | Appium | Deseable / pendiente | Costo alto; smoke opcional |
| Accesibilidad | WCAG 2.2 AA mobile + Android | AccessibilityChecks + Scanner + TalkBack | Ver Informe ACC | Calidad no funcional |

**Qué no se automatiza:** exploratorias, usabilidad subjetiva, un solo uso, validación visual fina de diseño → manual en planilla.

## 3. Cómo ejecutar las pruebas

### Requisitos previos

- JDK 17 (o el del proyecto) y Android SDK
- Emulador o dispositivo API ≥ 24 (recomendado API 30)
- `local.properties` con `sdk.dir=...` (**sin secretos**; no subir)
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

> Historial CI: _(cuando exista workflow en `.github/workflows`, pegar link de Actions)_.

## 5. Accesibilidad

- Informe: [Accesibilidad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Accesibilidad)
- Issues `accesibilidad`: https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues?q=label%3Aaccesibilidad
- Criterio ATF: 0 errores en `AccessibilityChecks`; excepciones justificadas = bug

## 6. Casos manuales y seguridad

- Planilla Sheets: estados iniciales **Pendiente** hasta evidencia.
- Casos de seguridad (TC-SEC): una fila por integrante en la hoja Seguridad; frecuencia y responsable en la misma fila.
- Issues GitHub para defectos (`bug` / `accesibilidad`). Los IDs de caso manual viven en la planilla.

## 7. Trazabilidad y gestión

- Matriz: _(link)_
- Milestone Sprint 2: https://github.com/devcordoba/mano-a-mano-mobile-security-testing/milestone/2
- Issues AUT/ACC (requerimientos de automatización, no casos manuales): labels `automatizacion` / `accesibilidad`
- Kanban: bugs + Issues AUT/ACC con estado real; **Done solo con evidencia**

## 8. Reglas

1. No marcar Aprobado sin captura/video + build + dispositivo/API.
2. No declarar testing logrado solo por cerrar un Issue.
3. Un test automatizado pasa a Done tras PR revisado y ejecución en verde con reporte enlazado.
