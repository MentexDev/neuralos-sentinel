# NeuralOS Sentinel — Procedimiento de Escaneo (`workflow-scan.md`)

> Este documento describe el **procedimiento** que Claude sigue al ejecutar la skill *NeuralOS Sentinel*: un escaneo de seguridad y calidad en **3 fases** con **verificación adversarial**. No es código que se ejecute solo: es la receta que Claude lee y aplica con las herramientas que tenga disponibles en su sesión.

---

## ⚠️ Cómo se ejecuta esto realmente (sin humo)

Verdad técnica sobre Claude Code, dicha sin adornos:

- **Una skill NO lanza por sí sola un workflow multi-agente paralelo.** El `SKILL.md` no puede arrancar un enjambre de subagentes automáticamente. Lo que puede es **describir el procedimiento**; quien lo ejecuta es Claude.
- Al correr esta skill, Claude usa **su propia capacidad de orquestar subagentes** (la *Task/Agent tool*) **si está disponible en la sesión**. Si la tiene, paraleliza: una dimensión por subagente. Si **no** la tiene, ejecuta el mismo escaneo **secuencialmente** él mismo, dimensión por dimensión.
- El resultado es **idéntico en contenido** en ambos modos; solo cambia la velocidad. Un escaneo secuencial de las 18 dimensiones es más lento, pero igual de completo.

**Regla de honestidad:** *Si tienes capacidad de subagentes, paraleliza; si no, escanea secuencialmente.* Nunca prometas al usuario una orquestación automática que la plataforma no expone. No anuncies "lanzando 18 agentes en paralelo" si solo tienes un hilo: di la verdad sobre cómo estás corriendo.

### Decisión de arranque (al inicio de cada ejecución)

```
¿Está disponible la Task/Agent tool en esta sesión?
├─ SÍ  → MODO PARALELO: spawnear hasta N subagentes (ver FRENOS),
│        una dimensión por subagente. Cada subagente devuelve
│        hallazgos crudos en el esquema estándar.
└─ NO  → MODO SECUENCIAL: Claude recorre las 18 dimensiones una a una,
         en el mismo proceso. Más lento, misma cobertura.
```

Anuncia al usuario, en una línea, en qué modo estás corriendo y por qué. Ejemplo: *"Subagentes disponibles → escaneo paralelo, 18 dimensiones."* o *"Sin subagentes en esta sesión → escaneo secuencial; tardará más pero cubre lo mismo."*

---

## Las 18 dimensiones

El escaneo cubre **18 dimensiones**, definidas en dos archivos de referencia. No se inventan dimensiones nuevas en caliente: estas son la superficie cubierta.

| Bloque | Nº | Fuente |
|---|---|---|
| Seguridad | 8 | `references/security-rules.md` |
| Blind spots (builder-mode) | 10 | `references/blindspots.md` |

- Las **8 de seguridad** son universales: aplican a cualquier stack. El catálogo exacto (con patrón, fix y test por cada una) vive en `references/security-rules.md` — es la única fuente de verdad; léelo de ahí en vez de fiarte de un resumen. Son: 1) secretos en código/git, 2) auth-by-default / endpoints sin auth, 3) tenant scoping / RLS faltante, 4) init-plan trap de RLS (`SELECT auth.uid()`), 5) CORS / headers de seguridad, 6) PII en logs, 7) validación en boundaries, 8) dependencias vulnerables.
- Los **10 blind spots** tienen acento React/TS/Node/SQLite (los 10 builder-mode blind spots del protocolo C-A-R), definidos en `references/blindspots.md`, pero **el principio de cada uno es portable** a otros stacks. Lee la regla, no solo el ejemplo de código.

---

## FASE 1 · ESCANEAR

**Objetivo:** una pasada por cada una de las 18 dimensiones sobre el código del proyecto. Producir **hallazgos crudos** — sin filtrar todavía. La señal y el ruido conviven en esta fase; el filtrado es la Fase 2.

**Procedimiento:**

1. Delimitar el alcance: qué directorios/archivos entran (por defecto, el código fuente del proyecto; excluir `node_modules`, builds, `.next`, dist, lockfiles, snapshots).
2. Para cada dimensión `d` en las 18:
   - **Modo paralelo:** lanzar un subagente con la regla `d` (leída de su archivo de referencia) + el alcance. El subagente busca **solo** patrones de esa dimensión.
   - **Modo secuencial:** Claude aplica la regla `d` sobre el alcance él mismo.
3. Recolectar todos los hallazgos crudos en una lista única, en el esquema estándar (ver más abajo).

**Salida de la Fase 1:** lista de hallazgos crudos `{dimension, severidad, archivo, línea, fragmento, por_qué}`. Esta lista **no se reporta todavía** — pasa íntegra a la Fase 2.

> Nota de calibración: en esta fase se prefiere **sensibilidad sobre precisión**. Es mejor capturar de más y refutar después, que perder un bug real. El ruido se limpia en la siguiente fase, no aquí.

---

## FASE 2 · VERIFICAR (adversarial)

**Objetivo:** convertir hallazgos crudos en hallazgos **confiables**. Esta es la fase que separa a *Sentinel* de un escáner ruidoso.

**Lección de oro (audits de Diego):** ~**30% de los hallazgos crudos de subagentes son falsos positivos.** Por eso la postura por defecto aquí es **adversarial: intentar REFUTAR cada hallazgo antes de aceptarlo.** Un hallazgo solo sobrevive si no se pudo refutar.

**Procedimiento — por cada hallazgo crudo, intentar tumbarlo:**

- **¿El guard ya existe más arriba?** Lee el contexto completo de la función, el middleware, el decorador global. Un `@Public()` que falta puede estar cubierto por un guard global; una query "sin tenant scope" puede heredar el filtro de un repositorio base.
- **¿El "secreto" es un placeholder/ejemplo?** `process.env.X`, `your-api-key-here`, valores en `.env.example`, fixtures de test, mocks. No es un secreto filtrado.
- **¿La query realmente es cross-tenant?** Verifica si `workspace_id`/`tenant_id` se inyecta por ORM, por scope global, o por un `WHERE` más arriba en la cadena.
- **¿El `catch {}` realmente es silencioso?** Mira si re-lanza, si loguea, si el vacío está justificado con un comentario explícito.
- **¿El listener/timer realmente leakea?** Busca el `removeEventListener`/`clearTimeout`/cleanup en el `return` del `useEffect` o en el path de resolución.
- **¿El input ya está validado en un boundary anterior?** Un handler interno puede confiar en un schema Zod aplicado en la capa de entrada.

**Reglas de la fase:**

- **No se reporta ningún hallazgo sin verificarlo.** (FRENO/LEY.)
- Si el hallazgo **sobrevive** al intento de refutación → marcar `verificado: true` y guardar **por qué no se pudo refutar** (`refutacion_intentada`).
- Si **no sobrevive** → descartar, registrar el motivo del descarte (útil para auditar el propio escáner), y no llevarlo al reporte.
- Preferir **5 hallazgos reales a 20 ruidosos.** La credibilidad del guardián es su activo: un solo falso positivo reportado con confianza erosiona la confianza en todos los demás.

**Salida de la Fase 2:** subconjunto de hallazgos **confirmados** (`verificado: true`), cada uno con su `refutacion_intentada` documentada.

---

## FASE 3 · SINTETIZAR

**Objetivo:** para cada hallazgo confirmado **CRIT/IMP**, entregar el valor diferencial del guardián: el **fix mínimo** + el **test de regresión** que lo blinda.

**Procedimiento:**

1. Filtrar a severidades accionables: **CRIT** e **IMP**. Los **NIT** se listan aparte, agrupados, sin fix obligatorio.
2. Para cada hallazgo confirmado:
   - **Fix mínimo:** el cambio más pequeño que elimina la causa raíz, no un parche sintomático. Nada de `?? defaultValue` para tapar un `undefined` cuyo origen no se entiende.
   - **Test de regresión:** el test que falla *antes* del fix y pasa *después*. **Sin test, el fix no está hecho** (regla 4 del CLAUDE.md). Si el área no tiene infraestructura de test, proponer la mínima viable.
3. Ordenar el reporte por severidad: **CRIT → IMP → NIT**.
4. Emitir el reporte en el formato de `examples/sample-report.md`.

**WEDGE — qué hace único a Sentinel:** la mayoría de los linters/escáneres **solo reportan el problema**. Sentinel entrega además **el fix mínimo y el test que lo pinea**. El reporte no es "aquí hay 7 problemas, suerte" — es "aquí hay 7 problemas, aquí está el cambio exacto para cada uno, y aquí está el test que evita que vuelva".

**Salida de la Fase 3:** el reporte final (read-only — propuesto, no aplicado).

---

## Esquema del objeto `hallazgo`

Estructura canónica que viaja por las 3 fases. Los campos se van rellenando a medida que el hallazgo avanza.

```jsonc
{
  // --- FASE 1: crudo ---
  "id": "SENT-001",                 // identificador estable dentro del reporte
  "dimension": "tenant-scoping",    // una de las 18 (seguridad o blind spot)
  "bloque": "seguridad",            // "seguridad" | "blindspot"
  "severidad": "CRIT",              // "CRIT" | "IMP" | "NIT"
  "archivo": "apps/api/src/.../foo.service.ts",
  "linea": 142,                     // línea (o rango "142-150")
  "fragmento": "return this.prisma.invoice.findMany({ where: { status } })",
  "por_que": "findMany sin filtro workspace_id en módulo multi-tenant",

  // --- FASE 2: verificación adversarial ---
  "verificado": true,               // false ⇒ se descarta, no llega al reporte
  "refutacion_intentada": "Revisado el repositorio base y el guard global: no inyectan workspace_id; el scope falta de verdad.",
  "motivo_descarte": null,          // se rellena solo si verificado=false

  // --- FASE 3: síntesis (solo CRIT/IMP) ---
  "fix_minimo": "Añadir `workspace_id: ctx.workspaceId` al where de findMany.",
  "fix_diff": "where: { status, workspace_id: ctx.workspaceId }",
  "test_regresion": "Test: un usuario de workspace A no recibe invoices de workspace B (espera []).",
  "causa_raiz": "Query escrita sin pasar por el patrón de scoping del módulo."
}
```

Notas:
- `severidad` se asigna en Fase 1 y puede **recalibrarse** en Fase 2 (un CRIT crudo puede bajar a IMP si la explotación es difícil; un IMP puede subir a CRIT si se confirma corrupción de datos).
- `refutacion_intentada` es **obligatorio** en todo hallazgo `verificado: true`: documenta *por qué no se pudo tumbar*. Es la prueba de que se hizo la fase adversarial.
- `fix_minimo` + `test_regresion` son **obligatorios** para CRIT/IMP. Opcionales para NIT.

**Escala de severidad:**

- **CRIT** — bug real: race condition, fallo de seguridad, fuga de secreto, query cross-tenant, WCAG fail bloqueante, corrupción de datos, fallo silencioso que oculta errores.
- **IMP** — robustez/mejora: defensive coding, perf, manejo de edge cases, pulido de UX, falta de timeout/idempotencia.
- **NIT** — cosmético: naming, formato, comentarios. Se lista, no se exige fix.

---

## 🛑 FRENOS (LEY — no negociables)

Estos límites son la diferencia entre un guardián confiable y un riesgo. Se respetan **siempre**, en cualquier modo.

1. **READ-ONLY por defecto.** Sentinel **propone, no impone.** Nunca modifica el código del usuario sin su **OK explícito**. El reporte trae los fixes redactados; aplicarlos es una acción posterior que requiere autorización. (Mismo principio que los guardianes de NeuralOS: detectan + proponen, jamás tocan prod solos.)
2. **Tope de subagentes / iteraciones.** En modo paralelo, limitar el número de subagentes concurrentes (recomendado: ≤ una tanda de dimensiones, no spawn ilimitado). No iterar el escaneo en bucle abierto: una pasada de 3 fases por ejecución, salvo que el usuario pida re-escanear.
3. **No reportar hallazgo sin verificarlo.** Todo lo que llegue al reporte pasó la Fase 2 con `verificado: true` y `refutacion_intentada` documentada. Cero hallazgos crudos en el reporte final.
4. **No exfiltrar el código del usuario.** Nada de subir fragmentos, rutas o secretos a servicios externos, APIs de terceros, ni almacenarlos fuera del entorno del usuario. El escaneo es local; el reporte se queda con el usuario.
5. **Honestidad sobre el modo de ejecución.** Declarar si se corrió en paralelo o secuencial. No fingir orquestación que no ocurrió.
6. **Causa raíz, no parche.** Cada `fix_minimo` ataca el origen, no el síntoma. Si el fix real es más grande que un parche, decirlo y pedir OK para el cambio mayor — nunca tapar con un `?? default` lo que no se entiende.

---

## Resumen del flujo

```
ARRANQUE → ¿subagentes? → [PARALELO | SECUENCIAL]
   │
FASE 1 ESCANEAR ──→ hallazgos crudos (18 dimensiones, sensibilidad alta)
   │
FASE 2 VERIFICAR ─→ refutar cada uno → solo sobrevivientes (verificado:true)
   │
FASE 3 SINTETIZAR → CRIT/IMP: fix mínimo + test de regresión, ordenado por severidad
   │
REPORTE (read-only, formato examples/sample-report.md) → usuario decide si aplicar
```

*Mejor 5 hallazgos reales que 20 ruidosos. Sin test, el fix no está hecho. Propone, no impone.*
