# Builder-Mode Blind Spots — Catálogo Sagrado

Estos 10 patrones recurren en código escrito en "builder-mode": la mente optimista que imagina un solo happy-path y envía la feature. Son **invisibles para quien los escribió** —porque construir y auditar son estados mentales incompatibles— y solo emergen cuando se entra en modo auditor (pesimista, imaginando todos los caminos de fallo). En el reporte total del NeuralOS Sentinel estos son las **dimensiones 9–18** (van después de las 8 dimensiones de seguridad); aquí se numeran 1–10 porque son los blind spots 1–10, el activo único del fundador batido en 7 fases de auditoría.

---

## 1. FK constraints sin un creador de fila padre verificado

**Anti-patrón (código MALO):**
```sql
CREATE TABLE child (parent_id REFERENCES parent(id))
```

**Por qué falla:** Si `parent` debe existir antes de insertar `child`, hay que verificar qué código crea la fila padre. Con `PRAGMA foreign_keys = ON`, cada `INSERT` en `child` que apunte a un `parent` inexistente crashea con `SQLITE_CONSTRAINT_FOREIGNKEY`. En builder-mode se asume que "el padre ya estará ahí" sin trazar el code path que lo crea; en producción, el primer insert sin padre revienta toda la operación.

**FIX correcto:** Verificar y garantizar que la fila padre se crea ANTES del insert hijo (mismo transaction scope, upsert del padre, o seed verificado):
```sql
-- Asegurar el padre primero, en la misma transacción
INSERT INTO parent (id) VALUES (?) ON CONFLICT(id) DO NOTHING;
INSERT INTO child (parent_id) VALUES (?);
```

**Cómo DETECTARLO en un escaneo:** Buscar definiciones de tabla con `REFERENCES <tabla>(<col>)` (o `FOREIGN KEY ... REFERENCES`) y rastrear si existe un code path verificado que cree la fila padre antes del insert hijo. Señal fuerte: `PRAGMA foreign_keys = ON` presente + inserts a la tabla hija sin upsert/seed del padre.

**Test de regresión que lo pinea:** Test que con `PRAGMA foreign_keys = ON` inserta un `child` por el code path real de la app y verifica que NO lanza `SQLITE_CONSTRAINT_FOREIGNKEY` —es decir, que el padre existe cuando se inserta el hijo.

---

## 2. Document keyboard listeners sin guard `isTypingInEditable`

**Anti-patrón (código MALO):**
```js
document.addEventListener('keydown', e => {
  if (e.key === 'Enter') handleSubmit()  // ROBA Enter del input de chat
})
```

**Por qué falla:** Un listener global de `keydown` en `document` intercepta la tecla aunque el foco esté dentro de un `<input>`, `<textarea>` o un campo editable. El Enter del usuario que escribe en el chat se lo "roba" `handleSubmit()` en vez de insertar texto / enviar el mensaje del campo. Builder-mode prueba el atajo con el foco fuera de inputs y nunca ve el conflicto.

**FIX correcto:** Chequear el target editable y salir, salvo que la tecla esté pensada para funcionar mientras se escribe:
```js
document.addEventListener('keydown', e => {
  const t = e.target
  if (
    t.tagName === 'INPUT' ||
    t.tagName === 'TEXTAREA' ||
    t.tagName === 'SELECT' ||
    t.isContentEditable
  ) return
  if (e.key === 'Enter') handleSubmit()
})
```

**Cómo DETECTARLO en un escaneo:** Buscar `document.addEventListener('keydown'` (o `'keyup'`/`'keypress'`) sin un guard que chequee `e.target.tagName === 'INPUT' | 'TEXTAREA' | 'SELECT'` o `target.isContentEditable` antes de actuar sobre teclas como Enter/Escape/letras.

**Test de regresión que lo pinea:** Test que dispara un `keydown` de Enter con `e.target` simulando un `<textarea>` (o `isContentEditable: true`) y verifica que `handleSubmit` NO se llama; y un segundo caso con target fuera de editable que verifica que SÍ se llama.

---

## 3. Async handlers en sync event listeners sin `.catch()`

**Anti-patrón (código MALO):**
```js
document.addEventListener('click', async e => {
  await doSomethingThatMightReject()  // UNHANDLED REJECTION
})
```

**Por qué falla:** El event listener es síncrono; al pasarle un handler `async`, este devuelve una promesa que el listener ignora. Si `doSomethingThatMightReject()` rechaza, nadie atrapa el error → **unhandled rejection** (en Node puede tumbar el proceso; en browser queda un error silencioso sin recuperación). Builder-mode solo ve el camino donde la promesa resuelve.

**FIX correcto:** Envolver en un handler síncrono que dispare la async y atrape el rechazo:
```js
document.addEventListener('click', e => {
  void asyncHandler(e).catch(err => console.warn(err))
})
```

**Cómo DETECTARLO en un escaneo:** Buscar `addEventListener('<evento>', async ...)` —cualquier callback `async` pasado directamente a `addEventListener`— sin un `.catch()` interno ni try/catch que cubra todo el cuerpo async.

**Test de regresión que lo pinea:** Test que registra el handler, fuerza el `await` interno a rechazar, dispara el evento y verifica que NO se produce una unhandled rejection (p.ej. capturando el evento `unhandledrejection` / `process.on('unhandledRejection')` y aseverando que no se emite, y que el `.catch` sí logueó).

---

## 4. Clickables no-`<button>` sin `tabIndex={0}` + `onKeyDown`

**Anti-patrón (código MALO):**
```jsx
<span role="button" onClick={onClose}>×</span>  // INVISIBLE AL TECLADO
```

**Por qué falla:** Un `<span>` (o `<div>`) con `role="button"` y solo `onClick` no es focuseable por teclado ni responde a Enter/Space. Un usuario que navega con teclado (o lector de pantalla) no puede alcanzar ni activar el control: viola **WCAG 2.1 AA** (operabilidad por teclado). Builder-mode lo prueba con el ratón y "funciona".

**FIX correcto:** Usar un `<button>` real, o añadir `tabIndex={0}` + un `onKeyDown` explícito para Enter/Space:
```jsx
<button type="button" onClick={onClose}>×</button>
// o, si debe seguir siendo span:
<span
  role="button"
  tabIndex={0}
  onClick={onClose}
  onKeyDown={e => {
    if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); onClose() }
  }}
>×</span>
```

**Cómo DETECTARLO en un escaneo:** Buscar elementos no-`<button>` (`<span>`, `<div>`, `<a>` sin `href`) que tengan `onClick` y/o `role="button"` pero les falte `tabIndex={0}` y/o `onKeyDown`.

**Test de regresión que lo pinea:** Test que renderiza el componente, verifica que el clickable tiene `tabIndex={0}`, dispara un `keyDown` de Enter (y otro de Space) sobre él y asevera que el handler (`onClose`) se llama —no solo con click.

---

## 5. Init-once con boolean flags en vez de promise singletons

**Anti-patrón (código MALO):**
```js
let initialized = false
async function init() {
  if (initialized) return
  await doSetup()   // si doSetup lanza, initialized queda false para siempre
  initialized = true
}
```

**Por qué falla:** El fallo central de la fuente: si `doSetup()` lanza, `initialized` **queda `false` para siempre** — el flag nunca llega a `true`, así que el init queda roto sin recuperación limpia. (Corolario del mismo defecto: un boolean tampoco captura el estado "en progreso", así que llamadas concurrentes antes de que termine la primera ven `false` y disparan `doSetup()` varias veces.)

**FIX correcto:** Usar una promesa a nivel de módulo como singleton; limpiar en rechazo para permitir reintentos:
```js
let initPromise = null
function init() {
  if (!initPromise) {
    initPromise = (async () => {
      await doSetup()
    })().catch(err => {
      initPromise = null   // limpiar en rechazo → permite reintentar
      throw err
    })
  }
  return initPromise
}
```

**Cómo DETECTARLO en un escaneo:** Buscar el patrón `let <flag> = false` + guard `if (<flag>) return` + `await` + `<flag> = true` al final, sin manejo del path de excepción y sin promesa singleton que cubra concurrencia.

**Test de regresión que lo pinea:** Dos tests. (a) Hacer que `doSetup` rechace en la primera llamada y verificar que un segundo `init()` PUEDE reintentar (la promesa se limpió). (b) Llamar `init()` N veces concurrentemente y aseverar que `doSetup` se ejecutó **exactamente una vez**.

---

## 6. Timestamp approximations vía `Date.now() - durationMs`

**Anti-patrón (código MALO):**
```js
const row = {
  startedAt: Date.now() - outcome.durationMs,
  durationMs: outcome.durationMs,
}
```

**Por qué falla:** `startedAt` se reconstruye restando la duración al "ahora", pero entre que el trabajo terminó y se construye la fila puede haber un delay (build, await, cola). El `startedAt` resultante está **MAL**: queda desplazado por todo el tiempo transcurrido tras `durationMs`. Builder-mode asume que "terminar" y "registrar" son instantáneos.

**FIX correcto:** Capturar el tiempo real de inicio al tope de la función y pasarlo por el `return value`; nunca reconstruir timestamps desde la duración:
```js
async function run() {
  const startedAt = Date.now()   // tiempo real de inicio
  const outcome = await doWork()
  return {
    startedAt,
    durationMs: outcome.durationMs,
  }
}
```

**Cómo DETECTARLO en un escaneo:** Buscar aritmética de timestamps de la forma `Date.now() - <algo>Ms` (o `- duration`, `- elapsed`) usada para derivar un `startedAt`/`createdAt`. Cualquier resta de duración a `Date.now()` para obtener un instante pasado es sospechosa.

**Test de regresión que lo pinea:** Test que mockea `Date.now` para introducir un delay artificial entre el inicio real y la construcción de la fila, y asevera que `startedAt` coincide con el inicio REAL capturado (no `now - durationMs`), con tolerancia cero al delay inyectado.

---

## 7. Template-literal DOM IDs sin `useId()`

**Anti-patrón (código MALO):**
```jsx
<span id={`option-desc-${position}`}>  // IDs DUPLICADOS entre instancias
```

**Por qué falla:** Si `position` no es **globalmente único**, dos instancias del componente (p.ej. dos galerías en la misma página, o dos listas con la misma posición) generan el **mismo `id`** en el DOM. IDs duplicados violan el spec HTML5 y rompen `aria-describedby` (el lector de pantalla resuelve el primer match, no el correcto). Builder-mode prueba con una sola instancia y nunca colisiona.

**FIX correcto:** Usar `React.useId()` para que cada instancia tenga un id base único:
```jsx
const id = React.useId()
// ...
<span id={`${id}-option-desc-${position}`}>
// y la referencia:
<button aria-describedby={`${id}-option-desc-${position}`}>
```

**Cómo DETECTARLO en un escaneo:** Buscar atributos `id={\`...${x}...\`}` (template literals) donde `x` sea un índice/posición/loop variable y NO derive de `React.useId()`. Especialmente sospechoso si ese id se referencia desde `aria-describedby`/`aria-labelledby`/`htmlFor`.

**Test de regresión que lo pinea:** Test que renderiza DOS instancias del componente en el mismo árbol y asevera que todos los `id` generados son únicos (sin colisiones), y que cada `aria-describedby` resuelve a un único elemento.

---

## 8. `addEventListener('x', fn, { once: true })` asumido como cleanup

**Anti-patrón (código MALO):**
```js
signal.addEventListener('abort', onAbort, { once: true })
// onAbort nunca dispara en resolve normal → el listener FUGA para siempre
```

**Por qué falla:** `once: true` **solo dispara —y se autolimpia— cuando el evento realmente ocurre**. En el path de resolve normal (sin abort), el evento `'abort'` nunca llega, así que el listener **queda pegado para siempre** sobre el `signal`: una fuga de memoria que se acumula con cada operación que resuelve sin abortar. Builder-mode asume que `once: true` "se limpia solo" en todos los casos.

**FIX correcto:** Emparejar siempre con `removeEventListener` explícito en un resolve/reject envuelto:
```js
function withAbort(signal, work) {
  return new Promise((resolve, reject) => {
    const onAbort = () => reject(new Error('aborted'))
    signal.addEventListener('abort', onAbort)
    const cleanup = () => signal.removeEventListener('abort', onAbort)
    work().then(
      v => { cleanup(); resolve(v) },
      e => { cleanup(); reject(e) }
    )
  })
}
```

**Cómo DETECTARLO en un escaneo:** Buscar `addEventListener(..., { once: true })` —especialmente sobre `signal`/`AbortSignal` o eventos que pueden NO ocurrir— sin un `removeEventListener` correspondiente en los paths de resolve/reject normales.

**Test de regresión que lo pinea:** Test que ejecuta la operación por el path de **resolve normal** (sin abort) y asevera que, tras resolver, el `signal` ya no tiene el listener `'abort'` pegado (p.ej. contando listeners o verificando que un `removeEventListener` espía fue llamado).

---

## 9. `useEffect` deps con callbacks recreados

**Anti-patrón (código MALO):**
```jsx
const handleSubmit = useCallback(..., [answers])  // cambia en cada tecla
useEffect(() => {
  document.addEventListener('keydown', handler)
}, [handleSubmit])  // re-registra el listener por cada tecla
```

**Por qué falla:** `handleSubmit` depende de `answers`, así que `useCallback` lo **recrea en cada tecla** que cambia `answers`. Como el `useEffect` lo tiene en deps, el efecto se re-ejecuta en cada keystroke: **remueve y re-registra el listener de `keydown` por cada tecla**. Además del coste, abre ventanas de race entre cleanup y re-registro. Builder-mode ve "funciona" sin notar el churn de listeners.

**FIX correcto:** Guardar el callback en un ref y acotar las deps del `useEffect` del listener a valores estables:
```jsx
const handleSubmitRef = useRef(handleSubmit)
useEffect(() => { handleSubmitRef.current = handleSubmit })  // sin deps: siempre fresco

useEffect(() => {
  const handler = e => { /* ... */ handleSubmitRef.current() }
  document.addEventListener('keydown', handler)
  return () => document.removeEventListener('keydown', handler)
}, [batch.id])  // solo valores estables
```

**Cómo DETECTARLO en un escaneo:** Buscar un `useEffect` que registra un listener (o suscripción) y tiene en su array de deps una función creada con `useCallback`/`useMemo` cuyas propias deps cambian con frecuencia (p.ej. estado de formulario, input). Señal: deps del efecto = `[handleX]` donde `handleX` depende de estado que cambia por keystroke.

**Test de regresión que lo pinea:** Test que monta el componente, espía `addEventListener`/`removeEventListener` en `document`, simula varios cambios de estado (keystrokes) y asevera que el listener se registró **una sola vez** (no una por cambio) —el efecto no se re-ejecuta con cada tecla.

---

## 10. Append-only adapters tratados como estado mutable

**Anti-patrón (código MALO):**
```js
ctx.emitStep({ label: 'running...', status: 'running' })  // step 1
await doWork()
ctx.emitStep({ label: 'done', status: 'success' })        // step 2 — el primero queda 'running' para siempre
```

**Por qué falla:** Si el trace adapter es **append-only** (cada `emitStep` crea una fila NUEVA en vez de actualizar la anterior), emitir un step intermedio `'running'` esperando "actualizarlo" después no funciona: el primer step queda `'running'` para siempre y aparece un segundo step `'done'` separado. El trace muestra un paso colgado eternamente. Builder-mode asume semántica de update donde solo hay append.

**FIX correcto:** Emitir un único step final después de que el trabajo se complete:
```js
await doWork()
ctx.emitStep({ label: 'done', status: 'success' })  // un solo step, tras completar
```

**Cómo DETECTARLO en un escaneo:** Buscar dos o más `emitStep`/`emitTrace`/`append`-style calls sobre el mismo step lógico donde el primero tiene `status: 'running'`/`'pending'` y se espera que un call posterior lo "actualice". Confirmar primero que el adapter es append-only (cada call crea fila nueva, no upsert por id).

**Test de regresión que lo pinea:** Test con un adapter append-only espía que ejecuta el flujo completo y asevera que NO queda ningún step en estado `'running'` al final (no hay pasos colgados), y que el resultado tiene exactamente un step terminal con `status: 'success'`.
