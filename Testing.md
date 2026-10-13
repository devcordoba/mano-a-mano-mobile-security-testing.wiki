# Testing

El **Plan de Pruebas** es un documento formal **IEEE 829**. No vive en esta Wiki.

El plan formal y la planilla de casos están en documentos externos (Google Docs / Google Sheets). Esta página solo enlaza esos accesos.

## Accesos formales

| Documento | Acceso |
|---|---|
| Plan de Pruebas IEEE 829 (Docs / PDF) | _(pegar enlace Google Docs del plan v1.0)_ |
| Planilla de Test Cases (una hoja por módulo) | _(pegar enlace Google Sheets)_ |
| Matriz de trazabilidad RF/US/TC | _(pegar enlace)_ |
| Evidencias (capturas / videos) | [Carpeta Drive](https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing) |
| APK bajo prueba | [Release v1.0](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/releases/tag/v1.0) |

> Cuando el equipo publique Docs y Sheets, reemplazar las filas “_(pegar enlace…)_” por los links definitivos.

## Reglas de la reentrega

1. El plan formal **no** se escribe en la Wiki. Acá solo hay enlaces.
2. La planilla tiene **una hoja por módulo**. Los casos arrancan en **Pendiente**.
3. No se marca **Aprobado** sin evidencia (captura o microvideo + build + dispositivo/API level).
4. En GitHub Issues / Kanban se cargan **solo bugs** detectados (`label: bug`). Los IDs de caso (`LOG-01`, `INI-03-N`, etc.) viven en la planilla, no como issues `#TC-*` en el tablero.
5. El Kanban no se usa para declarar “testing logrado” por cerrar casos de prueba.

## Alcance de la planificación v1.0

La planificación cubre el producto publicado en `main` / tag `v1.0` (interfaz, API, JWT, CRUD, mensajes, contacto, organización, accesibilidad básica).

Detalle de módulos, criterios de aceptación/rechazo, riesgos, entorno, cronograma y casos (positivos y negativos) está en el **Plan** y en la **Planilla**, no en esta página.

## Defectos

Los fallos encontrados al ejecutar se registran como Issues con label `bug`, severidad y evidencia, y se gestionan en el [Kanban del módulo](https://github.com/orgs/devcordoba/projects/19).
