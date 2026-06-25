<div align="center">

# 🛡️ NeuralOS Sentinel

### Tu IA construye rápido. ¿Pero quién revisa que no dejó un agujero de seguridad o un bug clásico?

**Sentinel sí.** Escanea tu código, caza el bug… y te trae el **fix _con su test de regresión_**.

[![License: MIT](https://img.shields.io/badge/License-MIT-7c3aed.svg)](LICENSE)
[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-plugin-000000.svg)](#-instalación)
[![Read-only by default](https://img.shields.io/badge/read--only-by%20default-22c55e.svg)](#-seguro-por-diseño)

</div>

---

## El problema

La IA escribe código a una velocidad increíble. Pero escribe en **builder-mode**: optimista, imaginando un solo camino feliz. No ve sus propios bugs porque está enfocada en "hacer que funcione".

El resultado: un secreto hardcodeado que se va a `git`. Una query que olvida el `WHERE workspace_id` y deja a un cliente ver los datos de otro. Un listener de teclado que le roba el `Enter` a tu chat. Un `<span>` con `onClick` que es invisible para quien navega con teclado.

Son fallos **invisibles para quien los escribió** — y costosísimos en producción.

## Qué hace Sentinel

Escanea cualquier proyecto a través de **18 dimensiones** y, por cada hallazgo real, no solo te dice qué está mal: **te trae el fix mínimo Y el test de regresión que lo blinda.**

> **El diferenciador:** la mayoría de los escáneres solo _reportan_. Sentinel sigue la regla de oro: **"sin test, el fix no está hecho".** Caza el bug y te entrega la cura, pineada para que no vuelva.

### Las 18 dimensiones

<table>
<tr><td valign="top" width="50%">

**🔒 8 dimensiones de seguridad**

1. Secretos en el código / git
2. Endpoints sin auth (auth-by-default roto)
3. Tenant scoping / RLS faltante
4. Init-plan trap de RLS `(SELECT auth.uid())`
5. CORS / headers de seguridad
6. PII en logs
7. Falta de validación en boundaries
8. Dependencias vulnerables

</td><td valign="top" width="50%">

**🐛 10 builder-mode blind spots**

9. FK sin creador de fila padre verificado
10. Keyboard listeners sin guard `isTypingInEditable`
11. Async en listener sync sin `.catch()`
12. Clickables sin `tabIndex`+`onKeyDown` (a11y)
13. Init-once con boolean en vez de promesa
14. Timestamps reconstruidos desde duración
15. IDs de template-literal sin `useId()`
16. `addEventListener once:true` asumido como cleanup
17. `useEffect` deps con callbacks recreados
18. Adaptadores append-only tratados como mutables

</td></tr>
</table>

Cada hallazgo viene con: **severidad** (CRIT / IMP / NIT) · **archivo:línea** · **por qué** · **el fix** · **el test**.

---

## 🎬 Cómo se ve

```
🛡️  NeuralOS Sentinel — Reporte de escaneo
    3 CRIT · 3 IMP · 1 NIT · 3 descartados en verificación

┌─ CRIT · Tenant scoping faltante ──────────────────────────────
│  apps/api/src/projects/projects.service.ts:48
│  La query a `projects` no filtra por workspace_id → un usuario
│  puede leer proyectos de otro tenant.
│
│  FIX:  + where: { workspaceId, deletedAt: null }
│  TEST: it('niega acceso cross-tenant', ...) ✓ pinea el fix
└───────────────────────────────────────────────────────────────
```

👉 **[Ver un reporte completo de ejemplo](examples/sample-report.md)**

---

## 🌟 Seguro por diseño

- **Read-only por defecto.** Sentinel **nunca toca tu código sin tu permiso.** Detecta y propone; tú apruebas el fix que quieras aplicar.
- **Anti-falso-positivo.** Cada hallazgo se intenta **refutar** antes de reportarlo (verificación adversarial). Mejor 5 hallazgos reales que 20 ruidosos.
- **Sin telemetría ni exfiltración a terceros.** Sentinel no sube tu código, rutas ni secretos a servicios externos, webhooks ni la web: lo que encuentra se queda en tu sesión. (El análisis lo realiza tu agente de IA —p. ej. Claude—, así que el código se procesa donde corra ese agente, igual que cualquier otra petición que le hagas. Sentinel no añade ningún canal de salida adicional.)

---

## 📦 Instalación

### Claude Code (recomendado)

```bash
/plugin marketplace add MentexDev/neuralos-sentinel
/plugin install neuralos-sentinel@neuralos-sentinel
```

Listo. Ahora pídele a Claude: **_"escanea este proyecto con sentinel"_** o **_"revisa la seguridad de este código antes de subirlo"_**.

### Otros agentes (Cursor, Codex, Gemini CLI…)

La skill sigue el estándar abierto de Agent Skills, así que también funciona cross-agent:

```bash
npx skills add MentexDev/neuralos-sentinel
```

### Instalación manual

La skill vive en `skills/neuralos-sentinel/` dentro del repo, así que copia **esa subcarpeta** (no el repo entero) a tus skills:

```bash
git clone https://github.com/MentexDev/neuralos-sentinel.git /tmp/neuralos-sentinel \
  && cp -r /tmp/neuralos-sentinel/skills/neuralos-sentinel ~/.claude/skills/neuralos-sentinel \
  && rm -rf /tmp/neuralos-sentinel
```

Tras esto, `~/.claude/skills/neuralos-sentinel/SKILL.md` queda en el sitio correcto y Claude descubre la skill.

### Desinstalar

```bash
# Si instalaste por plugin:
/plugin uninstall neuralos-sentinel@neuralos-sentinel
/plugin marketplace remove neuralos-sentinel

# Si instalaste manualmente:
rm -rf ~/.claude/skills/neuralos-sentinel
```

---

## 🚀 Uso

Una vez instalado, háblale normal a tu IA:

- _"Escanea este repositorio con Sentinel."_
- _"¿Es seguro este código antes de mandarlo a producción?"_
- _"Revisa este PR buscando bugs de seguridad y accesibilidad."_

Sentinel leerá su procedimiento, escaneará las 18 dimensiones, **verificará** cada hallazgo para descartar falsos positivos, y te entregará un reporte priorizado con el fix + el test de cada problema real.

---

## 🧠 De dónde viene

Sentinel empaqueta una disciplina de ingeniería real: las dimensiones de seguridad nacen de un protocolo enterprise (auth-by-default, tenant scoping, sin PII en logs…), y los 10 blind spots se destilaron a lo largo de **7 fases de auditoría** en proyectos de producción. No es una lista genérica de "best practices" — es el catálogo de los bugs que de verdad se repiten cuando la IA escribe el código.

Hecho con la disciplina de [NeuralOS](https://github.com/MentexDev).

---

## 🤝 Contribuir

¿Encontraste un patrón de bug que se repite y no está cubierto? Abre un issue o un PR. Cada nueva dimensión hace al guardián más fuerte para toda la comunidad.

## 📄 Licencia

[MIT](LICENSE) — libre para usar, modificar y regalar.

<div align="center">

**Si Sentinel te cazó un bug, dale una estrella ⭐ — ayuda a que más gente lo encuentre.**

</div>
