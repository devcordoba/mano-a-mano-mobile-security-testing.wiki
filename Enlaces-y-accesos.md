# Enlaces externos y accesos (obligatorio ABP)

Documentación de aplicaciones y servicios externos necesarios para visualizar o probar el proyecto, aunque sea en modo lectura.

| Recurso | URL | Acceso / notas |
|---|---|---|
| Repositorio app móvil | https://github.com/devcordoba/mano-a-mano-mobile-security-testing | Organización `devcordoba` |
| Repositorio backend / web | https://github.com/devcordoba/mano-a-mano | API Django + frontend web |
| API / backend desplegado | https://mano-a-mano-deploy.vercel.app/ | Usado por la app (`MANO_API_BASE_URL` en debug) |
| Tablero Kanban | https://github.com/orgs/devcordoba/projects/19 | Product Backlog → Done |
| Documento IEEE 830 | [Drive / Docs](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Documento-IEEE-830) | Permisos de lectura/comentarios |
| Plan de seguridad (Word/PDF) | https://drive.google.com/file/d/1ziQ4INJLEOa_cm9IDy8VsdISjEwFRVrq/view | Lectura |
| Planilla Test Cases Sprint 1 | https://docs.google.com/spreadsheets/d/1uBMhdVY9GxsyJlR800rtxhWvceTuhLVBA418kNF3ubE/edit?usp=drive_link | Lectura |
| Planilla Test Cases Sprint 2 | _(completar enlace Drive de la planilla actualizada con columnas Tipo / Capa / Automatizable / Herramienta / ID)_ | Lectura |
| Matriz de Trazabilidad | _(completar enlace)_ | US → TC → Test automatizado → Resultado → Bug |
| Capturas App | https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing | Lectura |
| Video Sprint 1 (navegación) | https://drive.google.com/file/d/1EdbaQEW-LK48YrcuYD6zCrCFe5PcmbW2/view?usp=drive_link | Lectura |
| Video demo Sprint 2 (≤ 3 min, todo el equipo) | _(completar)_ | Lectura |
| Video ciberseguridad (auth/autorización) | _(completar)_ | Lectura |
| Release APK / ZIP en GitHub Releases | _(crear Release en `main` al cierre)_ | Descarga pública |
| Idea Board Retrospectiva Sprint 2 | _(completar Ideaboardz)_ | Público sin registro |
| Maqueta Figma (referencia) | https://www.figma.com/community/file/1222572972305353157 | Comunidad |

### Cuentas de prueba (solo demo docente – no secretos de producción)

Fuente: comando `seed_demo` del backend (`Backend/api/management/commands/seed_demo.py`).  
**Contraseña común de todos los usuarios demo:** `Mano2026!`

API: https://mano-a-mano-deploy.vercel.app/

#### Voluntarios

| Usuario | Contraseña | Nombre | Email | Notas |
|---|---|---|---|---|
| `ana_voluntaria` | `Mano2026!` | Ana Méndez | ana.mendez@email.com | Voluntaria (educación) |
| `lucas_ayuda` | `Mano2026!` | Lucas Rivera | lucas.rivera@email.com | Voluntario (medio ambiente) |
| `sofia_solidaria` | `Mano2026!` | Sofía López | sofia.lopez@email.com | Voluntaria (salud) |
| `diego_mananas` | `Mano2026!` | Diego Sosa | diego.sosa@email.com | Voluntario (inclusión) |
| `valentina_findes` | `Mano2026!` | Valentina Torres | valentina.torres@email.com | Voluntaria (animales/cultura) |
| `marcos_tec` | `Mano2026!` | Marcos Vega | marcos.vega@email.com | Voluntario (tecnología/educación) |

#### Organizaciones

| Usuario | Contraseña | Organización | Email cuenta | Notas |
|---|---|---|---|---|
| `fundacion_manos` | `Mano2026!` | Fundación Manos Unidas | contacto@fundacionmanos.org.ar | CRUD de ofertas / educación |
| `verde_urbano` | `Mano2026!` | Verde Urbano ONG | hola@verdeurbano.org | Medio ambiente |
| `hospital_norte` | `Mano2026!` | Hospital Comunitario Norte | voluntarios@hospitalnorte.gob.ar | Salud |
| `red_inclusion` | `Mano2026!` | Red Inclusión Buenos Aires | info@redinclusion.org.ar | Inclusión |
| `refugio_patitas` | `Mano2026!` | Refugio Patitas | adopciones@refugiopatitas.org | Animales |
| `cultura_barrio` | `Mano2026!` | Cultura en Barrio | proyectos@culturabarrio.art | Cultura y arte |

#### Resumen rápido para login en la app

| Para probar… | Entrar con |
|---|---|
| Flujo voluntario (perfil, postularse, mensajes) | `ana_voluntaria` / `Mano2026!` |
| Flujo organización (CRUD ofertas) | `fundacion_manos` / `Mano2026!` |
| Otro voluntario | `lucas_ayuda` / `Mano2026!` |

> Estas credenciales son **solo de demo/seed** para docentes y pruebas.  
> No publicar tokens, `SECRET_KEY`, contraseñas de base de datos ni API keys de producción en la Wiki.
