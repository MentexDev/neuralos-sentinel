# NeuralOS Sentinel — Reporte de Escaneo

> ⚠️ **REPORTE DE EJEMPLO — datos ficticios.** El proyecto `acme-saas`, el commit, los archivos, los tiempos y los hallazgos son ilustrativos para mostrar el **formato** del reporte; no corresponden a ningún escaneo real. Cuando corras Sentinel sobre tu repo, verás tus propios hallazgos.

**Proyecto:** `acme-saas` · Next.js 16 (`apps/web`) + NestJS (`apps/api`) + Supabase/PostgreSQL
**Modo:** `read-only` · escaneo estático + verificación adversarial
**Commit auditado:** `a1f9c3e` (rama `main`)
**Fecha:** 2026-06-23 · **Duración:** 41s · **Archivos analizados:** 312

---

## Resumen ejecutivo

| Severidad | Confirmados |
|-----------|:-----------:|
| 🔴 **CRIT** | **3** |
| 🟠 **IMP** | **3** |
| 🔵 **NIT** | **1** |
| ⚪ Descartados en verificación | **3** |

> El escaneo crudo levantó **10 señales**. La fase de verificación adversarial refutó **3** (eran falsos positivos). Quedan **7 hallazgos reales**, cada uno con su **fix** y su **test de regresión** listos para aplicar.

**Dimensiones tocadas:** Tenant Isolation · Secrets · AuthZ · A11y · Async Safety.

---

## 🔴 CRIT-1 — Query sin tenant scoping (`workspace_id`)

| | |
|---|---|
| **Severidad** | CRIT |
| **Dimensión** | Tenant Isolation |
| **Archivo** | `apps/api/src/projects/projects.service.ts:48` |

**Por qué es un bug:** `findAll` consulta `project` filtrando solo por `deletedAt`, sin `workspaceId`. Cualquier usuario autenticado recibe los proyectos de **todos los tenants**. Es una fuga de datos cross-tenant — la clase de bug más cara en un SaaS multi-tenant (regla universal #12: tenant scoping mandatorio).

El método recibe `workspaceId` por parámetro pero **nunca lo usa** en el `where` — señal clásica de un copy-paste de un repo single-tenant.

**Fix (antes / después):**

```ts
// ANTES — apps/api/src/projects/projects.service.ts:46
async findAll(workspaceId: string): Promise<Project[]> {
  return this.prisma.project.findMany({
    where: { deletedAt: null },                 // ❌ sin workspaceId
    orderBy: { createdAt: 'desc' },
  });
}

// DESPUÉS
async findAll(workspaceId: string): Promise<Project[]> {
  return this.prisma.project.findMany({
    where: { workspaceId, deletedAt: null },    // ✅ scoping por tenant
    orderBy: { createdAt: 'desc' },
  });
}
```

**Test de regresión:**

```ts
// apps/api/src/projects/__tests__/projects.service.tenant-scoping.spec.ts
import { Test } from '@nestjs/testing';
import { ProjectsService } from '../projects.service';
import { PrismaService } from '../../prisma/prisma.service';

describe('ProjectsService — tenant isolation', () => {
  let service: ProjectsService;
  const prisma = { project: { findMany: jest.fn() } };

  beforeEach(async () => {
    prisma.project.findMany.mockReset().mockResolvedValue([]);
    const moduleRef = await Test.createTestingModule({
      providers: [ProjectsService, { provide: PrismaService, useValue: prisma }],
    }).compile();
    service = moduleRef.get(ProjectsService);
  });

  it('siempre filtra por el workspaceId recibido', async () => {
    await service.findAll('ws_alpha');
    expect(prisma.project.findMany).toHaveBeenCalledWith(
      expect.objectContaining({
        where: expect.objectContaining({ workspaceId: 'ws_alpha' }),
      }),
    );
  });

  it('nunca emite un where sin workspaceId (anti cross-tenant)', async () => {
    await service.findAll('ws_beta');
    const { where } = prisma.project.findMany.mock.calls[0][0];
    expect(where.workspaceId).toBe('ws_beta');
  });
});
```

---

## 🔴 CRIT-2 — Service role key de Supabase hardcodeada

| | |
|---|---|
| **Severidad** | CRIT |
| **Dimensión** | Secrets |
| **Archivo** | `apps/api/src/supabase/supabase.client.ts:14` |

**Por qué es un bug:** El `service_role` JWT (que **bypassa Row Level Security**) está escrito en claro y commiteado al repo. Cualquiera con acceso al historial de git tiene control total de la base de datos. El header `"alg":"HS256"..."role":"service_role"` confirma que es una clave real, no un anon key.

**Fix (antes / después):**

```ts
// ANTES — apps/api/src/supabase/supabase.client.ts:12
export const supabaseAdmin = createClient(
  'https://acme-prod.supabase.co',
  'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyb2xlIjoic2VydmljZV9yb2xlIiwiaXNzIjoic3VwYWJhc2UiLCJpYXQiOjE3MTl9.Hk2pQ', // ❌ secreto en git
);

// DESPUÉS
import { ConfigService } from '@nestjs/config';

export function createSupabaseAdmin(config: ConfigService) {
  const url = config.getOrThrow<string>('SUPABASE_URL');
  const key = config.getOrThrow<string>('SUPABASE_SERVICE_ROLE_KEY'); // ✅ env + secret manager
  return createClient(url, key, { auth: { persistSession: false } });
}
```

> **Acción manual requerida tras aplicar el fix:** la clave ya está expuesta en el historial. **Rótala en el dashboard de Supabase** y purga el blob del historial (`git filter-repo`). El fix de código no desexpone una clave ya commiteada.

**Test de regresión (guard anti-secreto en CI):**

```ts
// apps/api/src/supabase/__tests__/no-hardcoded-secrets.spec.ts
import { readFileSync } from 'node:fs';
import { join } from 'node:path';

describe('Supabase client — sin secretos en código', () => {
  it('no contiene JWTs de service_role embebidos', () => {
    const src = readFileSync(join(__dirname, '../supabase.client.ts'), 'utf8');
    // JWT = tres segmentos base64url separados por puntos
    const jwtLike = /eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{6,}/;
    expect(jwtLike.test(src)).toBe(false);
  });

  it('lee la clave desde la configuración, no de un literal', () => {
    const src = readFileSync(join(__dirname, '../supabase.client.ts'), 'utf8');
    expect(src).toMatch(/SUPABASE_SERVICE_ROLE_KEY/);
  });
});
```

---

## 🔴 CRIT-3 — Endpoint de exportación sin guard de autenticación

| | |
|---|---|
| **Severidad** | CRIT |
| **Dimensión** | AuthZ |
| **Archivo** | `apps/api/src/billing/billing.controller.ts:33` |

**Por qué es un bug:** El controller usa un `JwtAuthGuard` global, pero este endpoint lo anula con `@Public()` — probablemente copiado del endpoint de healthcheck. `GET /billing/invoices/:workspaceId` devuelve facturas (montos, emails de facturación, últimos 4 dígitos) **sin sesión**. Viola la regla universal #6 (deny-by-default): un endpoint que expone PII jamás debe ser público.

**Fix (antes / después):**

```ts
// ANTES — apps/api/src/billing/billing.controller.ts:31
@Public()                                          // ❌ heredado del healthcheck
@Get('invoices/:workspaceId')
async listInvoices(@Param('workspaceId') workspaceId: string) {
  return this.billing.listInvoices(workspaceId);
}

// DESPUÉS
@Get('invoices/:workspaceId')                      // ✅ cae bajo el JwtAuthGuard global
@UseGuards(WorkspaceMemberGuard)                   // ✅ + verifica pertenencia al workspace
async listInvoices(
  @Param('workspaceId') workspaceId: string,
  @CurrentUser() user: AuthUser,
) {
  return this.billing.listInvoices(workspaceId, user.id);
}
```

**Test de regresión (e2e):**

```ts
// apps/api/test/billing.e2e-spec.ts
import { INestApplication } from '@nestjs/common';
import request from 'supertest';
import { bootstrapTestApp } from './utils/bootstrap';

describe('Billing — autorización de facturas (e2e)', () => {
  let app: INestApplication;
  beforeAll(async () => { app = await bootstrapTestApp(); });
  afterAll(async () => { await app.close(); });

  it('401 sin token', () => {
    return request(app.getHttpServer())
      .get('/billing/invoices/ws_alpha')
      .expect(401);
  });

  it('403 si el usuario no pertenece al workspace', async () => {
    const token = await app.get('TestAuth').tokenFor('user_outsider');
    return request(app.getHttpServer())
      .get('/billing/invoices/ws_alpha')
      .set('Authorization', `Bearer ${token}`)
      .expect(403);
  });

  it('200 para un miembro del workspace', async () => {
    const token = await app.get('TestAuth').tokenFor('user_member_alpha');
    return request(app.getHttpServer())
      .get('/billing/invoices/ws_alpha')
      .set('Authorization', `Bearer ${token}`)
      .expect(200);
  });
});
```

---

## 🟠 IMP-1 — Keyboard listener sin guard `isTypingInEditable`

| | |
|---|---|
| **Severidad** | IMP |
| **Dimensión** | A11y / UX |
| **Archivo** | `apps/web/app/(workspace)/components/CommandPalette.tsx:57` |

**Por qué importa:** El listener global de `keydown` dispara `openPalette()` con la tecla `/` sin comprobar si el foco está en un input. Cuando el usuario escribe `/` dentro del chat o de un campo de búsqueda, se le roba la tecla y se abre la paleta. Patrón blind-spot #2.

**Fix (antes / después):**

```tsx
// ANTES — CommandPalette.tsx:55
useEffect(() => {
  const onKey = (e: KeyboardEvent) => {
    if (e.key === '/') { e.preventDefault(); openPalette(); }  // ❌ roba "/" al escribir
  };
  document.addEventListener('keydown', onKey);
  return () => document.removeEventListener('keydown', onKey);
}, [openPalette]);

// DESPUÉS
const isTypingInEditable = (el: EventTarget | null): boolean => {
  const t = el as HTMLElement | null;
  if (!t) return false;
  return (
    t.tagName === 'INPUT' ||
    t.tagName === 'TEXTAREA' ||
    t.tagName === 'SELECT' ||
    t.isContentEditable === true
  );
};

useEffect(() => {
  const onKey = (e: KeyboardEvent) => {
    if (e.key === '/' && !isTypingInEditable(e.target)) {
      e.preventDefault();
      openPalette();
    }
  };
  document.addEventListener('keydown', onKey);
  return () => document.removeEventListener('keydown', onKey);
}, [openPalette]);
```

**Test de regresión:**

```ts
// apps/web/app/(workspace)/components/__tests__/CommandPalette.keyguard.test.ts
import { describe, it, expect, vi } from 'vitest';
import { isTypingInEditable } from '../CommandPalette';

describe('isTypingInEditable', () => {
  it('true para INPUT / TEXTAREA / SELECT', () => {
    for (const tag of ['INPUT', 'TEXTAREA', 'SELECT']) {
      expect(isTypingInEditable({ tagName: tag } as HTMLElement)).toBe(true);
    }
  });

  it('true para elementos contentEditable', () => {
    expect(isTypingInEditable({ tagName: 'DIV', isContentEditable: true } as HTMLElement)).toBe(true);
  });

  it('false para un DIV normal y para null', () => {
    expect(isTypingInEditable({ tagName: 'DIV', isContentEditable: false } as HTMLElement)).toBe(false);
    expect(isTypingInEditable(null)).toBe(false);
  });
});
```

---

## 🟠 IMP-2 — Handler `async` en listener síncrono sin `.catch()`

| | |
|---|---|
| **Severidad** | IMP |
| **Dimensión** | Async Safety |
| **Archivo** | `apps/web/app/(workspace)/hooks/useAutosave.ts:29` |

**Por qué importa:** Se pasa una función `async` directamente a `addEventListener('visibilitychange', ...)`. Si `saveDraft()` rechaza (red caída, 500), la promesa queda sin manejar → `unhandledrejection`, sin log ni feedback. El usuario cree que guardó y perdió cambios. Patrón blind-spot #3.

**Fix (antes / después):**

```ts
// ANTES — useAutosave.ts:27
useEffect(() => {
  const onHide = async (e: Event) => {
    if (document.visibilityState === 'hidden') await saveDraft(); // ❌ rechazo no manejado
  };
  document.addEventListener('visibilitychange', onHide);
  return () => document.removeEventListener('visibilitychange', onHide);
}, [saveDraft]);

// DESPUÉS
useEffect(() => {
  const onHide = () => {
    if (document.visibilityState !== 'hidden') return;
    void saveDraft().catch((err) => {
      logger.warn('autosave: fallo al guardar draft', { err });
      toast.error('No se pudo guardar automáticamente. Reintentando…');
    });
  };
  document.addEventListener('visibilitychange', onHide);
  return () => document.removeEventListener('visibilitychange', onHide);
}, [saveDraft]);
```

**Test de regresión:**

```ts
// apps/web/app/(workspace)/hooks/__tests__/useAutosave.reject.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { renderHook } from '@testing-library/react';
import { useAutosave } from '../useAutosave';

describe('useAutosave — guarda al ocultar la pestaña', () => {
  beforeEach(() => {
    Object.defineProperty(document, 'visibilityState', { value: 'hidden', configurable: true });
  });

  it('captura el rechazo de saveDraft sin propagar unhandledrejection', async () => {
    const onUnhandled = vi.fn();
    window.addEventListener('unhandledrejection', onUnhandled);

    const saveDraft = vi.fn().mockRejectedValue(new Error('network'));
    renderHook(() => useAutosave({ saveDraft }));

    document.dispatchEvent(new Event('visibilitychange'));
    await new Promise((r) => setTimeout(r, 0));

    expect(saveDraft).toHaveBeenCalledTimes(1);
    expect(onUnhandled).not.toHaveBeenCalled(); // el .catch() evitó el rechazo huérfano
    window.removeEventListener('unhandledrejection', onUnhandled);
  });
});
```

---

## 🟠 IMP-3 — `<span role="button">` sin `tabIndex` ni `onKeyDown`

| | |
|---|---|
| **Severidad** | IMP |
| **Dimensión** | A11y |
| **Archivo** | `apps/web/app/(workspace)/components/MemberRow.tsx:41` |

**Por qué importa:** El botón de "quitar miembro" es un `<span role="button">` con `onClick` pero sin `tabIndex` ni manejo de teclado: es invisible para navegación por teclado y lectores de pantalla no lo activan con Enter/Espacio. Falla WCAG 2.1 AA (operabilidad por teclado). Patrón blind-spot #4.

**Fix (antes / después):**

```tsx
// ANTES — MemberRow.tsx:41
<span role="button" className="remove" onClick={() => onRemove(member.id)}>
  Quitar
</span>

// DESPUÉS — un <button> real es la opción correcta y más simple
<button
  type="button"
  className="remove"
  onClick={() => onRemove(member.id)}
>
  Quitar
  <span className="sr-only"> a {member.name} del workspace</span>
</button>
```

> Si por restricción de diseño debe seguir siendo `<span>`: añadir `tabIndex={0}` + `onKeyDown` que dispare en `Enter`/`Space`. La conversión a `<button>` es preferible porque hereda foco, semántica y teclado gratis.

**Test de regresión:**

```tsx
// apps/web/app/(workspace)/components/__tests__/MemberRow.a11y.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { MemberRow } from '../MemberRow';

describe('MemberRow — accesibilidad del botón quitar', () => {
  const member = { id: 'm1', name: 'Ana' };

  it('expone un control enfocable con rol button', () => {
    render(<MemberRow member={member} onRemove={() => {}} />);
    const btn = screen.getByRole('button', { name: /quitar/i });
    btn.focus();
    expect(btn).toHaveFocus();
  });

  it('se activa con teclado (Enter)', async () => {
    const onRemove = vi.fn();
    render(<MemberRow member={member} onRemove={onRemove} />);
    const btn = screen.getByRole('button', { name: /quitar/i });
    btn.focus();
    await userEvent.keyboard('{Enter}');
    expect(onRemove).toHaveBeenCalledWith('m1');
  });
});
```

---

## 🔵 NIT-1 — Número mágico en el límite de rate limiting

| | |
|---|---|
| **Severidad** | NIT |
| **Dimensión** | Mantenibilidad |
| **Archivo** | `apps/api/src/common/throttle.config.ts:8` |

**Por qué importa:** El `60000` (ventana en ms) y el `30` (límite) aparecen como literales sueltos. No es un bug, pero un número mágico repetido invita a la deriva (alguien cambia uno y no el otro). Regla universal #11.

**Fix (antes / después):**

```ts
// ANTES — throttle.config.ts:8
export const throttleConfig = { ttl: 60000, limit: 30 };

// DESPUÉS
const ONE_MINUTE_MS = 60_000;
const REQUESTS_PER_MINUTE = 30;

export const throttleConfig = {
  ttl: ONE_MINUTE_MS,
  limit: REQUESTS_PER_MINUTE,
};
```

**Test de regresión:**

```ts
// apps/api/src/common/__tests__/throttle.config.test.ts
import { describe, it, expect } from 'vitest';
import { throttleConfig } from '../throttle.config';

describe('throttleConfig', () => {
  it('mantiene una ventana de 1 minuto y 30 req/min', () => {
    expect(throttleConfig.ttl).toBe(60_000);
    expect(throttleConfig.limit).toBe(30);
  });
});
```

---

## ⚪ Verificados y DESCARTADOS (no son bugs)

> Estas 3 señales aparecieron en el escaneo crudo y **fueron refutadas en la fase de verificación adversarial**. Las listamos con su razonamiento — la honestidad sobre los falsos positivos es lo que hace este reporte confiable.

### ⚪ DESCARTADO-1 — "Secreto" en `config/supabase.example.ts:5`

El escáner marcó una cadena con forma de JWT como secreto hardcodeado.
**Verificación:** el archivo es `*.example.ts`, está documentado como plantilla, y el valor es literalmente `eyJ...PLACEHOLDER_ANON_KEY` (sufijo `PLACEHOLDER`). No es una credencial real. Además está referenciado en el README como archivo de ejemplo a copiar. **Veredicto: falso positivo — placeholder de documentación.**

### ⚪ DESCARTADO-2 — "Query sin tenant scoping" en `templates.service.ts:22`

El escáner marcó `prisma.publicTemplate.findMany({ where: { published: true } })` por no incluir `workspaceId`.
**Verificación:** la tabla `public_template` es un catálogo **global compartido** (plantillas públicas del marketplace), no un recurso multi-tenant. El modelo Prisma **no tiene** columna `workspaceId` — añadirla sería el bug. La ausencia de scoping aquí es correcta por diseño. **Veredicto: falso positivo — recurso global, no tenant-scoped.**

### ⚪ DESCARTADO-3 — "Endpoint sin auth" en `health.controller.ts:11`

El escáner marcó `@Public() @Get('healthz')` como endpoint sin autenticación.
**Verificación:** es el healthcheck consumido por el load balancer / Kubernetes liveness probe. Debe ser público por diseño y **no expone datos** (devuelve `{ status: 'ok' }`). El uso de `@Public()` aquí es intencional y correcto. **Veredicto: falso positivo — healthcheck público por diseño.**

---

## Cierre

**7 hallazgos confirmados** (3 CRIT · 3 IMP · 1 NIT) · **3 falsos positivos descartados** en verificación.
Cada hallazgo confirmado incluye su **fix** y su **test de regresión** que lo fija.

> **read-only: ningún cambio aplicado** — Sentinel no toca tu código. Revisa los diffs de arriba y aprueba los fixes que quieras; cada uno viene con su test para que el arreglo quede permanente.