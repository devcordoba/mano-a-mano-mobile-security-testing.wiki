# Ciberseguridad – Mano a Mano (App móvil + Backend)

**Repositorio de gestión (app móvil):** [mano-a-mano-mobile-security-testing](https://github.com/devcordoba/mano-a-mano-mobile-security-testing)  
**Backend / API:** [mano-a-mano](https://github.com/devcordoba/mano-a-mano) · Deploy: https://mano-a-mano-deploy.vercel.app/

## Documentos base

- **Plan de seguridad (Evidencia 2 / Sprint 1):** [Drive – Plan de seguridad](https://drive.google.com/file/d/1ziQ4INJLEOa_cm9IDy8VsdISjEwFRVrq/view)
- Documentación técnica ampliada del equipo (si aplica): mantener sincronizada con este apartado al cerrar el Sprint 2.

---

# Sprint 1 – Definición

Durante el Sprint 1 se diseñaron las políticas de seguridad, se fundamentó el uso de **JWT** y se identificaron riesgos del backend (secretos, DEBUG, CORS, endpoints, control de acceso por ID, dependencias).

---

# Sprint 2 – Actualización y evidencias (Evidencia 3)

En este Sprint se **aplican y verifican** las medidas: autenticación JWT en app + API, contraseñas robustas, autorización por roles, control de sesiones, HTTPS hacia el backend desplegado, y casos de prueba de seguridad (uno por integrante).

## 1. Políticas de seguridad actualizadas

Para cada política: descripción, monitoreo/auditoría, frecuencia y responsable(s).

### P1 – Contraseñas robustas

**Política:** En el registro, la contraseña debe tener más de 8 caracteres, incluir mayúsculas, minúsculas, números y caracteres especiales. El backend y la app rechazan contraseñas débiles.

**Monitoreo / auditoría:** Revisar validaciones de registro antes de cada entrega y al modificar formularios.

**Frecuencia:** Antes de cada merge a `main` / cierre de Sprint.

**Responsables:** Kevin Agustín Astrada, Lanfranco Darel Caballero.

**Evidencia en producto:** US13, TC-20, TC-SEC-03 · validación en Registro (app) y reglas del backend.

---

### P2 – Autenticación con JWT

**Política:** El ingreso se valida con JWT (u equivalente fundamentado en Sprint 1). La app almacena el token de sesión y lo envía en el header `Authorization: Bearer <token>` en las peticiones protegidas.

**Monitoreo / auditoría:** Probar login + función protegida; revisar que requests sin token reciban 401.

**Frecuencia:** Semanal y antes de cada entrega.

**Responsables:** Lanfranco Darel Caballero, Tomás Huespe (prueba API 401).

**Evidencia:** US06, TC-15, TC-SEC-01, TC-SEC-06 · `RetrofitClient` + `SessionManager` en la app · endpoints JWT en Django.

---

### P3 – Autorización según roles y permisos

**Política:** Cada usuario solo accede a funciones y datos de su rol. Un voluntario/usuario común no usa funciones administrativas de organización ni modifica datos de terceros.

**Monitoreo / auditoría:** Probar con cuenta voluntario vs organización; revisar permisos del backend.

**Frecuencia:** Antes de cada entrega.

**Responsables:** Lucas Monzón, Gonzalo Quiroga.

**Evidencia:** US09, US12, TC-SEC-04 · paneles según rol en la app.

---

### P4 – Control de sesiones

**Política:** La sesión se mantiene mientras el usuario está autenticado. Al cerrar sesión se elimina el token local y no se puede usar lo protegido. Intentos fallidos de login informan sin revelar detalles sensibles.

**Monitoreo / auditoría:** Probar cierre de sesión y acceso posterior a Perfil/Mensajes.

**Frecuencia:** Semanal.

**Responsables:** Ivo Konstantinow, Gonzalo Quiroga.

**Evidencia:** US06, TC-16, TC-SEC-02, TC-SEC-05.

---

### P5 – Gestión de secretos

**Política:** Claves y credenciales se obtienen de variables de entorno / configuración local (`local.properties`, entorno Vercel). No deben quedar secretos reales en el código ni en la Wiki.

**Auditoría:** Antes de merge a `main`, revisar que no se hayan agregado secretos al repositorio (`.gitignore` incluye `.env` / `local.properties` según corresponda).

**Frecuencia:** En cada Pull Request a `main`/`develop`.

**Responsables:** Todo el equipo; revisión final Scrum Master (Lanfranco Darel Caballero).

**Evidencia:** `BuildConfig.MANO_API_BASE_URL` configurable · sin passwords de BD en código.

---

### P6 – Transporte seguro (HTTPS / TLS)

**Política:** La app se comunica con el backend desplegado por HTTPS.

**Monitoreo:** Verificar URL base `https://mano-a-mano-deploy.vercel.app/` en builds de prueba.

**Frecuencia:** En cada release.

**Responsables:** Lanfranco Darel Caballero, Gabriel Natale.

---

### P7 – Registros, monitoreo y auditoría

**Política:** El backend debe registrar eventos relevantes (intentos de login fallidos, accesos denegados, acciones sensibles) con fecha/hora, usuario/id, acción, recurso y resultado. **No** registrar contraseñas, tokens ni datos privados innecesarios.

**Monitoreo:** Revisar logs una vez por semana o antes de cada entrega.

**Responsables:** Astrid/equipo backend según disponibilidad del grupo; en app móvil: Lanfranco + integrante de testing asignado a seguridad.

**Evidencia:** Documentar en este apartado el enlace a capturas o fragmentos de log (sin secretos) al cerrar el Sprint.

---

### P8 – Mensajes de error seguros

**Política:** Los errores mostrados al usuario no exponen tokens, stack traces ni secretos.

**Frecuencia:** En pruebas de regresión de seguridad.

**Responsables:** Kevin Agustín Astrada (TC-SEC-07).

---

## 2. Interrelación Ciberseguridad ↔ Proyecto (requerimientos)

| Requerimiento / US | Política | Implementación que lo demuestra |
|---|---|---|
| RF login / US06 | P2 JWT, P4 sesiones | Login real + token en requests |
| RF registro / US13 | P1 contraseñas | Validación robusta en registro |
| RF perfil / mensajes | P3 roles, P4 sesiones | Acceso solo autenticado |
| RF organización / ofertas (CRUD) | P3 roles | Solo rol organización |
| RF contacto | Validación de entrada | Email/asunto requeridos |
| Despliegue API | P5 secretos, P6 HTTPS | Vercel + variables de entorno |
| Ningún RF pide SECRET_KEY, pero… | P5 | `.env` / env vars, no hardcode |

---

## 3. Autenticación y autorización (resumen técnico)

1. **Elección:** JWT (fundamentada en Sprint 1 / plan de seguridad).
2. **App:** login → guarda token → interceptor Retrofit agrega `Authorization`.
3. **Backend:** vistas protegidas con autenticación JWT / permisos DRF.
4. **Roles:** experiencia distinta voluntario vs organización en la app; backend limita operaciones.

**Video explicativo (obligatorio Sprint 2):** _(completar enlace Drive)_ — debe mostrar registro o login desde la app, uso del token en una función protegida, roles y denegación según permiso. La explicación debe coincidir con el código del repositorio.

---

## 4. Casos de prueba de seguridad (1 por integrante)

| Código | Issue | Responsable | Política |
|---|---|---|---|
| TC-SEC-01 | [#153](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/153) | Lanfranco Darel Caballero | P2 |
| TC-SEC-02 | [#154](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/154) | Gonzalo Quiroga | P4 |
| TC-SEC-03 | [#155](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/155) | Gabriel Natale | P1 |
| TC-SEC-04 | [#156](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/156) | Lucas Monzón | P3 |
| TC-SEC-05 | [#157](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/157) | Ivo Konstantinow | P4 |
| TC-SEC-06 | [#158](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/158) | Tomás Huespe | P2 |
| TC-SEC-07 | [#159](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/159) | Kevin Agustín Astrada | P8 |

Frecuencia de ejecución: **antes de cada entrega** y registro de resultado en la Planilla / evidencias.

---

## 5. Commits / PR de evidencia (participación)

Completar con enlaces reales al cerrar:

| Integrante | Commit / PR (app o backend) |
|---|---|
| Lanfranco Darel Caballero | _(completar)_ |
| Gonzalo Quiroga | _(completar)_ |
| Gabriel Natale | _(completar)_ |
| Lucas Monzón | _(completar)_ |
| Ivo Konstantinow | _(completar)_ |
| Tomás Huespe | _(completar)_ |
| Kevin Agustín Astrada | _(completar)_ |

> ABP: la corrección solo considera lo publicado en **`main`**.

---

## 6. Checklist de cierre Ciberseguridad Sprint 2

- [x] Políticas con frecuencia y responsables en Wiki
- [x] Relación requerimientos ↔ políticas
- [x] Issues TC-SEC por integrante
- [ ] Video auth/autorización publicado y linkeado
- [ ] Evidencias de logs (sin secretos)
- [ ] Pruebas SEC ejecutadas con resultado
- [ ] Merge a `main` + Release
