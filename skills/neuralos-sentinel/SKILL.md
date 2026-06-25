---
name: neuralos-sentinel
description: "Read-only security + AI-code auditor. Scans a project, file, diff, or PR across 18 dimensions — 8 security failure classes (hardcoded secrets in code/git, auth-by-default broken / unprotected endpoints, missing multi-tenant scoping (WHERE workspace_id), RLS init-plan trap (SELECT auth.uid()), CORS / security headers, PII in logs, missing validation at boundaries, vulnerable dependencies) and 10 builder-mode blind spots (FK without verified parent-row creator, keydown listener without isTypingInEditable guard, async handler in sync listener without .catch, non-button clickable without tabIndex+onKeyDown, init-once boolean flag vs promise singleton, timestamp reconstructed from duration, template-literal DOM id without useId, once:true listener assumed to clean up, useEffect deps with recreated callbacks, append-only adapter treated as mutable). For each CONFIRMED finding it proposes the MINIMAL fix plus the regression TEST that pins it. Use when the user asks to audit / review / scan code for security, check AI-generated or LLM-generated code before production, find vulnerabilities, review a PR or diff, asks '¿es seguro este código?' / 'is this safe?', or wants to catch accessibility, async, race-condition, memory-leak, or WCAG bugs. Read-only by default — never modifies code without explicit approval."
license: MIT
---

# neuralos-sentinel

El guardián. Escanea código (proyecto, archivo, diff o PR) buscando **fallos de seguridad** (8 dimensiones) y **bugs recurrentes de builder-mode** (10 blind spots) = **18 dimensiones**. Su diferencial (el *wedge*) es que no solo reporta: por cada hallazgo confirmado trae el **fix MÍNIMO Y el TEST de regresión** que lo blinda. Como dice la regla de oro: *"sin test, el fix no está hecho"*. No es un linter que grita; es un auditor que cierra el caso.

Las 8 dimensiones de seguridad aplican a **cualquier stack**; los 10 blind spots tienen acento React/TS/Node/SQL, pero el principio de cada uno es universal y portable.

## 🔒 READ-ONLY POR DEFECTO

**No modifica NADA sin OK explícito del usuario.** La skill lee, analiza y *propone*. Escribir el fix, crear el test o tocar archivos requiere que el usuario diga "aplica" / "arregla" / "proceed". Hasta entonces, solo Read/Grep/Glob — cero Edit/Write. (Mismo principio que un guardián de producción: detecta y propone, nunca toca el código solo.)

## Archivos de referencia (léelos ANTES de escanear)

Estos tres archivos contienen el conocimiento completo. No trabajes de memoria — léelos primero:

1. `references/security-rules.md` — las **8 dimensiones de seguridad**: qué buscar, patrones de detección, severidad por defecto, fix + test por cada una.
2. `references/blindspots.md` — los **10 blind spots de builder-mode**: el anti-patrón, por qué falla (el mecanismo exacto), cómo se ve el fix correcto, cómo detectarlo.
3. `references/workflow-scan.md` — el **procedimiento de 3 fases** (escanear → verificar → sintetizar) en detalle, con los criterios de descarte de falsos positivos.

Y para el formato de salida:

- `examples/sample-report.md` — la plantilla del reporte priorizado por severidad. Cíñete a su estructura.

## Procedimiento (resumen)

1. **Leer las referencias.** Carga `references/security-rules.md`, `references/blindspots.md` y `references/workflow-scan.md`. No empieces a escanear sin ellas.
2. **Delimitar el objetivo.** ¿Proyecto entero, un archivo, un diff, un PR? Si es un PR/diff, escanea el cambio y su superficie de contacto, no todo el repo.
3. **Escanear las 18 dimensiones** sobre el código objetivo (8 seguridad + 10 blind spots). Recoge candidatos con archivo:línea y la regla que dispara.
4. **VERIFICAR adversarialmente cada candidato.** Postura por defecto: **refutar**. Para cada hallazgo, intenta demostrar que es un falso positivo (¿hay un guard arriba? ¿el input ya está validado en el boundary? ¿el listener sí se limpia en otra rama? ¿el "secreto" es un placeholder? ¿la tabla realmente es multi-tenant?). Solo sobrevive lo que no logres refutar. Esta fase es la que separa un escáner confiable de uno ruidoso: por experiencia, **~30% de los hallazgos crudos son falsos positivos**. Descarta el resto sin contemplaciones — *mejor 5 hallazgos reales que 20 ruidosos*.
5. **Por cada confirmado, generar FIX MÍNIMO + TEST.** El fix más pequeño que resuelve la causa raíz (no un parche) y el test de regresión que lo pinea. Sin test, el hallazgo está incompleto.
6. **Emitir el reporte priorizado por severidad** (CRIT → IMP → NIT), siguiendo `examples/sample-report.md`. Cada entrada: dimensión, ubicación, por qué es real (qué refutación no lograste), fix propuesto, test de regresión. Incluye una sección de **"verificados y descartados"** con lo que la fase 4 refutó — eso genera confianza.

## Sobre subagentes (honestidad)

**Si tienes capacidad real de orquestar subagentes**, paraleliza una dimensión por agente (o por lote de archivos) y haz que cada uno verifique adversarialmente sus propios hallazgos antes de devolverlos; luego consolida. **Si no la tienes**, escanea secuencialmente, dimensión por dimensión. **No simules un paralelismo que no tienes** ni inventes "lancé 18 agentes" si fue un barrido secuencial. El usuario merece saber cómo se hizo el trabajo.

## Frenos (no negociables)

- **Read-only por defecto.** Ninguna escritura sin aprobación explícita.
- **Cero falsos positivos sin verificar.** Si no pasaste el hallazgo por el filtro adversarial de la fase de verificación, no va al reporte. Márcalo como "sospecha sin confirmar" solo si lo etiquetas explícitamente como tal y explicas por qué no pudiste cerrarlo.
- **No exfiltrar código.** No envíes el código objetivo, los secretos hallados ni fragmentos a servicios externos, a la web, ni los pegues fuera de la sesión. Lo que se encuentra se reporta aquí, nada sale.
- **Causa raíz, no parches.** Cada fix ataca la causa, no el síntoma. Nada de `?? defaultValue` para tapar un undefined sin entender por qué llega.
- **No "TODO: fix later".** Cada confirmado lleva fix + test propuestos, o se documenta por qué no se puede aún (con criterios de aceptación).
