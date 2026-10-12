# Informe de Accesibilidad – Sprint 2

**Proyecto:** Mano a Mano (Android / Java)  
**Códigos ABP:** ACC-01, ACC-02  
**Issues:** [#139 ACC-01](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/139) · [#152 ACC-02](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues/152)

---

## 1. Objetivo

Validar que las pantallas principales de la app cumplan pautas de accesibilidad de Android y criterios WCAG 2.2 AA aplicables a mobile, combinando:

1. **Accessibility Scanner** (auditoría automática + capturas).
2. **Accessibility Test Framework** en Espresso (`AccessibilityChecks`), cuando existan tests instrumentados.
3. **Revisión manual con TalkBack** sobre al menos un flujo crítico.

---

## 2. Pantallas principales auditadas

| Pantalla | Scanner | TalkBack / checklist | Observaciones |
|---|---|---|---|
| Splash | Pendiente evidencia | Pendiente | |
| Inicio (Main) | Pendiente evidencia | Pendiente | Botones menú inferior / listado |
| Login | Pendiente evidencia | Pendiente | Campos y botón Entrar |
| Registro | Pendiente evidencia | Pendiente | Validación de errores anunciables |
| Contacto | Pendiente evidencia | Pendiente | Formulario y medios |
| Perfil | Pendiente evidencia | Pendiente | Datos de usuario |
| Mensajes | Pendiente evidencia | Pendiente | Lista y conversación |
| Detalle oportunidad | Pendiente evidencia | Pendiente | Postularse |
| Organización / ofertas | Pendiente evidencia | Pendiente | CRUD |

> Completar la columna de evidencias con capturas en Drive y enlazarlas aquí antes del cierre.

**Carpeta de evidencias (Drive):** [Capturas de la App](https://drive.google.com/drive/folders/1YjRzEcMS7n03S60pWMc-MJunL5j6ramy?usp=sharing) — crear subcarpeta `Accesibilidad-Sprint2`.

---

## 3. Checklist manual mínimo (ABP)

- [ ] **TalkBack:** un flujo crítico completo (ej. Login → Inicio → Detalle → Postularse) documentando qué se anuncia en cada paso.
- [ ] **Etiquetas:** `contentDescription` en ImageView/ImageButton informativos; decorativos con `importantForAccessibility="no"`; formularios con hint/label.
- [ ] **Áreas táctiles:** interactivos ≥ 48×48 dp (relacionado con US15 / TC-25 / TK55).
- [ ] **Contraste:** 4.5:1 texto normal / 3:1 texto grande e íconos.
- [ ] **Tamaño de texto:** textos en `sp`; usable con fuente/pantalla máximas del sistema.
- [ ] **Errores y cambios dinámicos:** anunciados (`setError` / `accessibilityLiveRegion`).
- [ ] **Estructura:** encabezados y foco sin quedar atrapado en diálogos.
- [ ] **Orientación:** vertical (y horizontal si aplica).

---

## 4. Bugs de accesibilidad

Cada hallazgo se reporta como Issue con etiqueta `accesibilidad`, indicando pauta (WCAG/Android), severidad, pantalla, vista y evidencia.

| Issue | Severidad | Pantalla | Estado |
|---|---|---|---|
| _(cargar al detectar)_ | | | |

**Mínimo ABP:** 3 bugs reportados **o** justificación documentada si el Scanner + TalkBack no encuentran incumplimientos.

---

## 5. Resultados automáticos

| Herramienta | Resultado | Evidencia |
|---|---|---|
| Accessibility Scanner | Pendiente | Capturas Drive |
| Espresso AccessibilityChecks | Pendiente / según tests instrumentados | Reporte Gradle |
| TalkBack (manual) | Pendiente | Notas + video corto |

**Criterio:** 0 errores en AccessibilityChecks; si se suprime un chequeo, justificar y registrar bug.

---

## 6. Mejoras aplicadas y pendientes

| Mejora | Estado | Responsable |
|---|---|---|
| Áreas táctiles / botones principales (US15) | En desarrollo / parcial | Equipo |
| Etiquetas y foco | Pendiente completar | Equipo |
| Informe final con capturas | Pendiente cierre | Equipo testing |

---

## 7. Enlaces

- [Testing.md](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/wiki/Testing)
- [Issues etiqueta accesibilidad](https://github.com/devcordoba/mano-a-mano-mobile-security-testing/issues?q=label%3Aaccesibilidad)
- [Kanban](https://github.com/orgs/devcordoba/projects/19)
