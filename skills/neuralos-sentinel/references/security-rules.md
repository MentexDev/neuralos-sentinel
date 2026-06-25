# NeuralOS Sentinel — Reglas de Seguridad (8 Dimensiones)

Estas 8 dimensiones derivan directamente de las **Universal Rules** del `CLAUDE.md` del fundador: son la traducción operativa de reglas como "no secrets in code or git", "auth-by-default, deny-by-default", "tenant scoping mandatory" y "no PII in logs" a señales concretas que un guardián puede escanear. El **wedge** del Sentinel frente a otros escáneres (Cyber Neo, etc.): la mayoría solo REPORTA; este genera el **fix mínimo + el test de regresión** que lo blinda — porque "sin test, el fix no está hecho". El guardián es **READ-ONLY por defecto** (propone, nunca toca el código sin OK explícito) y **anti-falso-positivo**: cada hallazgo se intenta REFUTAR antes de reportarse. Mejor 5 hallazgos reales que 20 ruidosos.

> Formato de cada hallazgo: **severidad** (CRIT bug real / IMP robustez / NIT cosmético) · `archivo:línea` · por qué importa · fix propuesto · test de regresión.

---

## 1. Secretos en el código / git

**(a) Qué busca.** Claves de API, tokens de acceso, claves privadas y archivos `.env` commiteados en el repositorio o hardcodeados en el código fuente.

**(b) Por qué importa (regla original).** *"No secrets in code or git. Environment variables + secret manager only."* Un secreto en git queda en el historial para siempre, incluso si se borra después: cualquiera con acceso al repo (o a un fork, o a un leak) puede extraerlo y drenar la cuenta o suplantar el servicio.

**(c) Cómo detectarlo (patrones grep-ables).** Patrones deterministas de alta confianza:
```
AKIA[0-9A-Z]{16}              # AWS Access Key ID
sk-[a-zA-Z0-9]{20,}          # OpenAI / Anthropic secret keys
ghp_|gho_|ghs_               # GitHub personal / OAuth / server tokens
-----BEGIN                   # claves privadas (RSA/EC/OPENSSH/PGP)
password=|api_key=|secret=   # credenciales hardcodeadas (heurístico)
```
Además: archivos `.env` (y variantes `.env.local`, `.env.production`) que aparezcan en `git ls-files`. Heurístico (no determinista): `password=`, `api_key=`, `secret=` generan ruido — verificar adversarialmente que el valor a la derecha sea un literal real y no `process.env.X`, un placeholder (`"xxx"`, `"changeme"`) o un nombre de campo en un schema.

**(d) Vulnerable → Fix.**
```ts
// VULNERABLE
const anthropic = new Anthropic({ apiKey: "sk-ant-api03-9aZ...real..." });

// FIX
const anthropic = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });
// + el secreto se rota (el viejo ya está comprometido) y .env entra en .gitignore
```

**(e) Test de regresión.** Test que escanea el árbol trackeado (o el diff) y falla si reaparece el patrón:
```ts
it("no secrets in tracked files", () => {
  const tracked = execSync("git ls-files").toString().split("\n");
  expect(tracked).not.toContain(".env");
  for (const f of sourceFiles) {
    const src = readFileSync(f, "utf8");
    expect(src).not.toMatch(/AKIA[0-9A-Z]{16}|sk-[a-zA-Z0-9]{20,}|ghp_|-----BEGIN/);
  }
});
```

---

## 2. Endpoints sin auth / auth-by-default roto

**(a) Qué busca.** Rutas o controllers expuestos sin guard ni decorador de autenticación, o marcados `@Public` sin justificación. El defecto crítico es el **deny-by-default invertido**: que todo quede abierto salvo lo que explícitamente marcas como privado.

**(b) Por qué importa (regla original).** *"Auth-by-default, deny-by-default. Every endpoint requires auth unless explicitly marked public."* Si la postura por defecto es "abierto", cada endpoint nuevo nace inseguro y la fuga es silenciosa hasta que alguien la encuentra.

**(c) Cómo detectarlo.** Heurístico, dependiente del stack:
- Controllers/handlers (`@Controller`, `@Get`/`@Post`, rutas de Next.js `route.ts`, handlers de Express) sin un guard global ni decorador de auth aplicable.
- Apariciones de `@Public()` — revisar una por una que tengan justificación (endpoint de login, health-check, webhook firmado).
- Verificar si existe un **guard global** (`APP_GUARD`) o middleware de auth: si NO existe, la postura por defecto ya es "todo abierto" → CRIT estructural.

**(d) Vulnerable → Fix.**
```ts
// VULNERABLE — sin guard, sin postura global deny-by-default
@Controller("billing")
export class BillingController {
  @Post("charge") charge(@Body() dto: ChargeDto) { /* ... */ }
}

// FIX — guard global deny-by-default + opt-out explícito y justificado
// app.module.ts
providers: [{ provide: APP_GUARD, useClass: AuthGuard }]

@Controller("billing")
export class BillingController {
  @Post("charge") charge(@Body() dto: ChargeDto) { /* protegido por defecto */ }

  @Public() // health-check público — justificado
  @Get("ping") ping() { return { ok: true }; }
}
```

**(e) Test de regresión.**
```ts
it("billing endpoints require auth", async () => {
  const res = await request(app).post("/billing/charge").send({});
  expect(res.status).toBe(401); // sin token => denegado
});
it("no @Public without justification comment", () => {
  // pin: cada @Public va acompañado de un comentario que lo justifica
  expect(countPublicDecorators()).toBe(countJustifiedPublic());
});
```

---

## 3. Tenant scoping / RLS faltante en queries multi-tenant

**(a) Qué busca.** Queries contra tablas multi-tenant que NO filtran por el identificador de tenant (`workspace_id`, `tenant_id`, `org_id`).

**(b) Por qué importa (regla original).** *"Tenant scoping mandatory in multi-tenant queries. Every query in a multi-tenant module includes `WHERE workspace_id = ?`. Missing scope = CRIT bug."* Una query sin scope devuelve datos de OTROS clientes: fuga cruzada de datos, el peor fallo posible en un SaaS multi-tenant.

**(c) Cómo detectarlo.** Heurístico, requiere conocer qué tablas son multi-tenant:
- En módulos multi-tenant, buscar `findMany`/`findFirst`/`SELECT`/`UPDATE`/`DELETE` sobre tablas con columna de tenant donde **no aparezca** `workspace_id`/`tenant_id`/`org_id` en el `where`/filtro.
- Señal fuerte: `prisma.<modelo>.findMany({})` sin `where`, o `where` que solo filtra por otros campos.
- Verificación adversarial obligatoria: confirmar que la tabla realmente es multi-tenant (no una tabla global como `feature_flags` o `countries`) antes de reportar.

**(d) Vulnerable → Fix.**
```ts
// VULNERABLE — devuelve proyectos de TODOS los workspaces
const projects = await prisma.project.findMany({ where: { status: "active" } });

// FIX — scope obligatorio por tenant
const projects = await prisma.project.findMany({
  where: { workspaceId, status: "active" },
});
```

**(e) Test de regresión.**
```ts
it("project list is tenant-scoped", async () => {
  const a = await seedProject({ workspaceId: "ws-A" });
  await seedProject({ workspaceId: "ws-B" });
  const res = await listProjects({ workspaceId: "ws-A" });
  expect(res.map(p => p.id)).toEqual([a.id]); // jamás filtra el de ws-B
});
```

---

## 4. Init-plan trap de RLS (`SELECT auth.uid()`)

**(a) Qué busca.** Políticas RLS de Postgres/Supabase que usan `auth.uid()` (o `auth.jwt()`, `current_setting(...)`) **directamente** en vez de envuelto en una subquery `(SELECT auth.uid())`.

**(b) Por qué importa.** Cuando la función se usa directa, el planner la re-evalúa **por cada fila** examinada — coste catastrófico a escala (una tabla de millones de filas multiplica la llamada). Envolverla en `(SELECT ...)` permite que Postgres la evalúe **una sola vez** (initPlan) y cachee el resultado. No es solo perf: una política RLS que colapsa bajo carga se convierte en un riesgo de disponibilidad.

**(c) Cómo detectarlo.** Grep sobre archivos de migración / políticas SQL:
```
auth.uid()        # señal de candidato
auth.jwt()
current_setting(
```
Reportar solo si aparece **fuera** de un patrón `(\s*SELECT ...)`. Heurístico: un parser SQL completo sería ideal, pero el patrón `auth.uid()` no precedido de `SELECT` dentro de un `USING (...)`/`WITH CHECK (...)` cubre la gran mayoría.

**(d) Vulnerable → Fix.**
```sql
-- VULNERABLE — auth.uid() se re-evalúa por fila
CREATE POLICY "own rows" ON documents
  USING (user_id = auth.uid());

-- FIX — envuelto en subquery: una evaluación cacheada (initPlan)
CREATE POLICY "own rows" ON documents
  USING (user_id = (SELECT auth.uid()));
```

**(e) Test de regresión.**
```ts
it("RLS policies wrap auth.uid() in a subquery", () => {
  for (const sql of policyFiles) {
    const body = readFileSync(sql, "utf8");
    // no debe existir auth.uid() que no esté precedido por "SELECT"
    expect(body).not.toMatch(/(?<!SELECT\s)\bauth\.uid\(\)/);
  }
});
```

---

## 5. CORS / headers de seguridad mal puestos

**(a) Qué busca.** CORS permisivo (`origin: '*'`) combinado con `credentials: true`, ausencia de headers de seguridad (CSP, HSTS, X-Frame-Options) y cookies sin `httpOnly` / `secure` / `sameSite`.

**(b) Por qué importa.** `origin: '*'` + `credentials: true` es una contradicción peligrosa (los navegadores la rechazan, pero la intención de servir credenciales a cualquier origen es la señal de alarma): habilita robo de sesión cross-origin. Cookies sin `httpOnly` quedan expuestas a XSS; sin `secure` viajan en claro; sin `sameSite` son vulnerables a CSRF. La falta de CSP/HSTS/X-Frame-Options deja la puerta a XSS, downgrade y clickjacking.

**(c) Cómo detectarlo.** Heurístico:
```
origin: '*'  /  origin: "*"  /  Access-Control-Allow-Origin: *
credentials: true            # peligroso junto al anterior
```
- Cookies: `res.cookie(...)` / `Set-Cookie` sin `httpOnly`, `secure`, `sameSite`.
- Ausencia de helmet / middleware de headers, o respuestas sin `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`.

**(d) Vulnerable → Fix.**
```ts
// VULNERABLE
app.enableCors({ origin: "*", credentials: true });
res.cookie("session", token); // sin flags

// FIX
app.enableCors({ origin: ALLOWED_ORIGINS, credentials: true }); // allowlist explícita
app.use(helmet()); // CSP, HSTS, X-Frame-Options
res.cookie("session", token, { httpOnly: true, secure: true, sameSite: "lax" });
```

**(e) Test de regresión.**
```ts
it("session cookie is hardened", async () => {
  const res = await request(app).post("/auth/login").send(creds);
  const cookie = res.headers["set-cookie"][0];
  expect(cookie).toMatch(/HttpOnly/i);
  expect(cookie).toMatch(/Secure/i);
  expect(cookie).toMatch(/SameSite/i);
});
it("CORS is not wildcard with credentials", () => {
  expect(corsConfig.origin).not.toBe("*");
});
```

---

## 6. PII en logs

**(a) Qué busca.** Llamadas de logging que vuelcan datos personales: email, teléfono, nombre completo, datos de pago.

**(b) Por qué importa (regla original).** *"No PII in logs. Email, phone, full names, payment data — redacted. Always log IDs, never identities."* Los logs se replican, se envían a terceros (Datadog, Sentry) y se retienen mucho tiempo; PII en logs es una fuga latente y un incumplimiento de privacidad. Loguea el `userId`, nunca la identidad.

**(c) Cómo detectarlo.** Heurístico (alto ruido, verificar adversarialmente):
- `logger.info(...)` / `logger.*(...)` / `console.log(...)` que interpolen campos como `email`, `phone`, `name`, `fullName`, `card`, `cardNumber`, `ssn`.
- Volcar objetos completos: `logger.info({ user })` cuando `user` contiene PII → reportar (preferir `{ userId: user.id }`).
- Refutar antes de reportar: si lo logueado es claramente un ID (`userId`, `user.id`) o ya está redactado, no es hallazgo.

**(d) Vulnerable → Fix.**
```ts
// VULNERABLE
logger.info(`Login OK: ${user.email}, tel ${user.phone}`);
logger.info({ user }); // vuelca el objeto entero con PII

// FIX
logger.info("Login OK", { userId: user.id });
```

**(e) Test de regresión.**
```ts
it("login log does not leak PII", () => {
  const spy = jest.spyOn(logger, "info");
  loginService.handle(user);
  const logged = JSON.stringify(spy.mock.calls);
  expect(logged).not.toContain(user.email);
  expect(logged).not.toContain(user.phone);
  expect(logged).toContain(user.id); // sí: el ID
});
```

---

## 7. Falta de validación en boundaries

**(a) Qué busca.** Handlers que consumen `req.body` / `req.params` / `req.query` (o payloads de terceros y webhooks) **sin validar la forma** con un schema antes de confiar en ellos.

**(b) Por qué importa (regla original).** *"Validate at every external boundary. User input, third-party APIs, webhooks — validate the shape with a schema before trusting."* Datos sin validar provocan inyecciones, type-confusion, mass-assignment y crashes. El boundary es la única línea donde puedes garantizar la forma; pasado ese punto, el dato se asume confiable y el daño se propaga.

**(c) Cómo detectarlo.** Heurístico, dependiente del stack:
- Uso directo de `req.body.*` / `req.params.*` / `req.query.*` sin que pase antes por un `.parse()`/`.safeParse()` (Zod), `class-validator` (`ValidationPipe` + DTO), o Joi.
- Webhooks que leen el payload sin validar firma **ni** schema.
- Verificación adversarial: si existe un `ValidationPipe` global o un `z.parse()` aguas arriba, no es hallazgo.

**(d) Vulnerable → Fix.**
```ts
// VULNERABLE — confía en la forma del body
app.post("/users", (req, res) => {
  createUser(req.body.email, req.body.role); // role podría ser "admin"
});

// FIX — validar con schema antes de usar
const CreateUser = z.object({ email: z.string().email(), role: z.enum(["member"]) });
app.post("/users", (req, res) => {
  const dto = CreateUser.parse(req.body); // lanza si no cumple la forma
  createUser(dto.email, dto.role);
});
```

**(e) Test de regresión.**
```ts
it("rejects malformed body at the boundary", async () => {
  const res = await request(app).post("/users").send({ email: "no-es-email", role: "admin" });
  expect(res.status).toBe(400); // schema bloquea forma inválida y escalada de role
});
```

---

## 8. Dependencias con vulnerabilidades conocidas

**(a) Qué busca.** Dependencias del proyecto con CVEs conocidos.

**(b) Por qué importa.** Una dependencia vulnerable es una puerta abierta heredada: el código del usuario puede ser impecable y aun así quedar comprometido por una transitive dependency con un RCE conocido.

**(c) Cómo detectarlo — con honestidad.** El guardián **no mantiene una base de CVEs propia**. Lo que hace es **señalar el patrón y sugerir correr `npm audit`** (o `pnpm audit`), que es la fuente autoritativa y siempre actualizada:
```bash
npm audit --omit=dev          # o: pnpm audit --prod
npm audit --audit-level=high  # falla solo en high/critical
```
El Sentinel puede además marcar como heurístico versiones notoriamente antiguas/vulnerables que reconozca, pero deja el veredicto a `npm audit`. No inventa CVEs.

**(d) Vulnerable → Fix.**
```bash
# VULNERABLE — npm audit reporta high/critical en una transitive dep
$ npm audit
# 3 high severity vulnerabilities

# FIX — actualizar a la versión parcheada (o forzar resolución de la transitive)
$ npm audit fix
# o, si requiere bump mayor, revisar y subir manualmente la dep directa
```

**(e) Test de regresión.** Gate de CI que falla el build ante vulnerabilidades de severidad alta:
```jsonc
// package.json — script ejecutado en CI
"scripts": {
  "audit:ci": "npm audit --omit=dev --audit-level=high"
}
```
```ts
// o como test que invoca el auditor y exige exit 0
it("no high/critical advisories", () => {
  const code = spawnSync("npm", ["audit", "--omit=dev", "--audit-level=high"]).status;
  expect(code).toBe(0);
});
