# proyectos.md — Runbook de traslado CCXP → ccip-website

> **Documento de control.** Vive en el fork `F:\ccip\nuevProj\ccxp` (commit `CCXP-001`).
> El proyecto viejo `F:\ccip\nuevProj\ccip-website` se actualiza poco a poco, con PRs pequeños.
>
> **Ventana:** miércoles 2 de diciembre 2026 → martes 22 de diciembre 2026 (3 semanas, 14 días hábiles;
> se omite el 8 por feriado en Perú).
>
> **Estado del documento:** instrucciones completas para ejecutar. No se ha portado código todavía.

---

## 0. Cómo usar este runbook

### 0.1 Convenciones

| Símbolo | Significado |
| --- | --- |
| `ORIGEN` | Ruta dentro de `F:\ccip\nuevProj\ccxp` (fork). |
| `DESTINO` | Ruta dentro de `F:\ccip\nuevProj\ccip-website` (proyecto viejo). |
| `✅` | Cabe en la regla: ≤8 archivos y 10–15 líneas modificadas. |
| `⚠` | Excepción documentada: se permite superar el límite con justificación en el PR. |

Todo comando se ejecuta en **DESTINO** salvo que diga `(ORIGEN)`.

### 0.2 Reglas de oro

1. **≤8 archivos por commit.** Medir con:
   ```powershell
   git show --name-only --format= HEAD | Measure-Object -Line
   ```
2. **10–15 líneas modificadas por commit** (`add + del`). Medir con:
   ```powershell
   git show --numstat --format= HEAD
   ```
3. **Renames puros** = 0 líneas, 1 archivo. **Binarios** = 1 archivo, 0 líneas.
4. **Lockfiles/generados**: regenerar una vez por fase, con `⚠ generado`.
5. **6 excepciones máximo** en toda la ventana (3 en S1, 1 en S2, 2 en S3). Cada una lleva en el cuerpo del PR:
   ```text
   ⚠ EXCEPCIÓN: <motivo>. Archivos: <n>. Líneas: <n>. Alternativa descartada: <por qué>.
   ```
6. **Commit por día**: 2–3 commits, 1 PR contra `dev`. **Merge sin squash.**
7. Nunca hacer force-push después de abrir el PR. Los ajustes de review van como commits nuevos.
8. Antes de pedir review, todo verde:
   ```powershell
   pnpm format:check
   pnpm typecheck
   pnpm lint
   pnpm test
   pnpm build
   ```

### 0.3 Plantilla de commit y PR

```text
port(<scope>): <verbo> <qué> (CCXP-NNN)

Cuerpo:
- Origen: <commit>:<ruta>
- Excepción (si aplica): ⚠ EXCEPCIÓN: ...
```

```text
Título del PR: Port CCXP · Día NN
Base: dev ← port/dia-NN
Cuerpo:
- Ítems portados: ...
- Commits: CCXP-NNN, CCXP-NNN
- Excepciones usadas: ...
- Checks: ✅ format:check / typecheck / lint / test / build
- Evidence: <captura o curl>
```

### 0.4 Arranque y rollback

```powershell
# Arranque de cada día (DESTINO)
git switch dev
git pull --ff-only
git switch -c port/dia-NN

# Si algo sale mal y aún no hay PR
git switch dev
git branch -D port/dia-NN

# Si ya hay PR y hay que deshacer
git revert <sha>
```

### 0.5 Cómo contar las líneas en un traslado

El acuerdo es "máximo 15 líneas modificadas por commit". Para que sea operativo con cientos de archivos:

- **Traslado literal (`📦`):** copiar un archivo del fork **sin editarlo** cuenta como
  **1 archivo / 0 líneas**, igual que un `git mv`. No se escribe código nuevo: solo se reproduce
  el archivo de origen.
- **Adaptación (`✅`):** cualquier línea escrita o cambiada en DESTINO sí cuenta (imports,
  nombres de variables, constantes, dominios).
- **Excepción (`⚠`):** solo para fusiones, adaptaciones extensas o archivos indivisibles que
  superan 15 líneas adaptadas. Presupuesto: **6 en toda la ventana**.

En la tabla de §2, los archivos marcados `⚠` que se copian literalmente se tratan como `📦`
según esta regla. Las 6 excepciones reales son: **D2** (merge de `drodriguez-dev`), **D3** (rename
SMTP), **D4** (`env.ts` adaptado), **D6** (`packages/config` adaptado), **D13** (compose+Nginx con
dominio) y **D14** (docs de cierre).

---

## 1. Estado verificado (2026-11-30)

| Ref | Ubicación | Estado |
| --- | --- | --- |
| `main` = `dd28ab9` | DESTINO | 24 ene, npm, sin tooling. **No se usa**. |
| `dev` = `a365442` | DESTINO (rama local ya creada) | 30 nov, pnpm + ESLint/Prettier + `@types/node` fijo. **Base del port**. |
| `origin/drodriguez-dev` = `df3b3c4` | DESTINO | SMTP→`.env`, plantilla separada, borrado de `contact-config.json`. **Se integra el D2**. |
| `main` = `251a8b9` | ORIGEN | Fork con este runbook; 1 commit local sin push. |

**Dato clave:** el árbol del primer commit del fork (`8f3b0ee`, tree `0dd4002…`) es idéntico al de
`origin/dev@676411b`. Es decir: **nuestro fork = dev + 5 commits propios**. El port es volver a
aplicar esos 5 commits, pero troceados.

### 1.1 Qué ya existe en DESTINO y NO se debe portar dos veces

| Ya existe en `dev` | No portar |
| --- | --- |
| `pnpm`, `packageManager`, `pnpm-lock.yaml` | Migración npm → pnpm (SDI-237) |
| `eslint.config.mjs`, `.prettierrc`, `.vscode/settings.json` | Creación de ESLint/Prettier |
| `@types/node` fijo | `SDI-237 update @types/node` |
| `format`, `lint`, `typecheck` en `package.json` | Esos scripts |

### 1.2 Qué NO existe en DESTINO y se porta sí o sí

`.gitattributes`, `prettier.config.mjs`, `packages/*`, `apps/*`, `deploy/*`,
`src/config/env.ts`, `escape-html`, `/health`, `pino`, Zod, `/api/v1`, sitemap/robots dinámico.

---

## 2. Mapa completo origen → destino

> Nota: cuando una fila dice `⚠` pero la acción es "copiar" sin editar, se contabiliza como `📦`
> (1 archivo / 0 líneas) según §0.5.

| # | ORIGEN (fork) | DESTINO (viejo) | Acción | Líneas | Tipo |
| --- | --- | --- | --- | --- | --- |
| 1 | `.gitattributes` | `.gitattributes` | copiar | 10 | ✅ |
| 2 | `.vscode/launch.json` | `.vscode/launch.json` | cambiar `8080`→`3000` | 1 | ✅ |
| 3 | `.prettierignore` | `.prettierignore` | reemplazar | 10 | ✅ |
| 4 | `origin/drodriguez-dev` | rama `port/dia-02` | merge `--no-ff` | ~150 | ⚠ |
| 5 | `app/data/contact-config.json` | (ya borrado por #4) | verificar | 0 | ✅ |
| 6 | `apps/api/src/shared/escape-html.ts` | `server/utils/escape-html.ts` | copiar | 12 | ✅ |
| 7 | — | `server/api/contacto.post.ts` | usar `escapeHtml` | 12 | ✅ |
| 8 | `apps/web/app/utils/logger.ts` | `server/utils/logger.ts` | copiar | 10 | ✅ |
| 9 | `apps/api/src/config/env.ts` | `server/utils/env.ts` | copiar + adaptar | 61 | ⚠ |
| 10 | `apps/api/middleware/cors.ts` | `server/middleware/cors.ts` | copiar | 21 | ⚠ |
| 11 | `apps/api/routes/health.ts` | `server/api/health.ts` | copiar | 8 | ✅ |
| 12 | `apps/api/src/config/version.ts` | `server/utils/version.ts` | copiar | 3 | ✅ |
| 13 | `pnpm-workspace.yaml` | `pnpm-workspace.yaml` | añadir `packages:` | 2 | ✅ |
| 14 | `package.json` (root) | `package.json` | scripts `-r` | 14 | ✅ |
| 15 | `packages/config/**` | `packages/config/**` | copiar 4 archivos | ~60 | ⚠ |
| 16 | `packages/contracts/src/contact.ts` | idem | copiar | 28 | ⚠ |
| 17 | `packages/contracts/src/ubigeo.ts` | idem | copiar | 13 | ✅ |
| 18 | `packages/contracts/src/problem.ts` | idem | copiar | 24 | ⚠ |
| 19 | `packages/contracts/src/*.test.ts` | idem | copiar 3 tests | ~90 | ⚠ |
| 20 | `app/**` (3 tandas de 8) | `apps/web/**` | `git mv` | 0 (renames) | ✅ |
| 21 | `server/api/**` | `apps/api/routes/api/**` | `git mv` | 0 (renames) | ✅ |
| 22 | `app/data/ubigeo-peru.json` | `apps/api/src/modules/ubigeo/data/` | `git mv` | 0 | ✅ |
| 23 | `apps/api/nitro.config.ts` | `apps/api/nitro.config.ts` | copiar | 6 | ✅ |
| 24 | `apps/api/package.json` | idem | copiar | 37 | ⚠ |
| 25 | `mail-sender.ts`, `smtp-mail-sender.ts` | `apps/api/src/modules/contact/` | copiar 2 archivos | 65 | ⚠ |
| 26 | `contact.service.ts` | idem | copiar + adaptar SMTP_* | 79 | ⚠ |
| 27 | `email-template.ts` | idem | copiar | 25 | ⚠ |
| 28 | `ubigeo.types.ts`, `ubigeo.repository.ts` | `apps/api/src/modules/ubigeo/` | copiar 2 archivos | 10 | ✅ |
| 29 | `json-ubigeo.repository.ts`, `ubigeo.service.ts` | idem | copiar 2 archivos | 86 | ⚠ |
| 30 | `controller.ts` (contacto + ubigeo) | idem | copiar 2 archivos | 33 | ⚠ |
| 31 | `src/container.ts`, `src/index.ts` | idem | copiar 2 archivos | 39 | ⚠ |
| 32 | `plugins/observability.ts` | `apps/api/plugins/` | copiar | 42 | ⚠ |
| 33 | tests Vitest (4 archivos) | `apps/api/src/**` | copiar | ~220 | ⚠ |
| 34 | `apps/api/Dockerfile`, `apps/web/Dockerfile` | idem | copiar | 60 | ⚠ (2) |
| 35 | `deploy/docker-compose.yml`, `nginx/ccip.conf` | idem | copiar | 199 | ⚠ (1) |
| 36 | `apps/web/server/routes/*` | `apps/web/server/routes/` | copiar 3 archivos | 69 | ⚠ |
| 37 | `apps/api/routes/api/v1/**` | idem | copiar 4 archivos | 50 | ⚠ |
| 38 | `apps/api/src/shared/http-error.ts`, `ubigeo.errors.ts` | idem | copiar 2 archivos | 48 | ⚠ |
| 39 | `experiment/app/components/base/*` (muestra: `BaseButton`, `BaseInput`) | `apps/web/app/components/base/` | copiar 2 archivos | 129 | ⚠ |
| 40 | `apps/web/app/styles/tokens.css`, `tokens.scss` | idem | copiar 2 archivos | 42 | ⚠ |

> Los ítems 39–40 son solo la **muestra visual**. El resto de `experiment/` queda para la Fase 4 (§5).

---

## 3. Instrucciones día por día

### D1 — Mié 2 dic · Cimientos

**Objetivo:** dejar `.gitattributes` y la configuración de editor lista. Sin tocar dependencias.

```powershell
git switch dev
git pull --ff-only
git switch -c port/dia-01
```

**Paso 1.1 — `.gitattributes` (✅ 1 archivo / 10 líneas).**
Crear `DESTINO/.gitattributes` con este contenido exacto (copiar de ORIGEN):

```gitattributes
* text=auto eol=lf

*.png binary
*.jpg binary
*.jpeg binary
*.webp binary
*.ico binary
*.woff2 binary
*.mp4 binary
pnpm-lock.yaml text eol=lf
```

**Paso 1.2 — `launch.json` (✅ 1 archivo / 1 línea).**
En `DESTINO/.vscode/launch.json`, cambiar únicamente:

```diff
-            "url": "http://localhost:8080",
+            "url": "http://localhost:3000",
```

**Checks:** `pnpm format:check` (debe pasar).
**Commits:**

```text
port(base): anadir gitattributes con eol lf (CCXP-002)
port(base): corregir puerto de depuracion a 3000 (CCXP-003)
```

**PR:** `Port CCXP · Día 01` → `dev`. Merge sin squash.

---

### D2 — Jue 3 dic · Tipado + integración SMTP del equipo

**Objetivo:** tipar ubigeo sin `any` e integrar el trabajo del otro equipo sin duplicarlo.

```powershell
git switch dev
git pull --ff-only
git switch -c port/dia-02
```

**Paso 2.1 — `.prettierignore` (✅ 1 archivo / 10 líneas).**
Reemplazar el contenido por:

```text
**/.nuxt
**/.output
**/.data
**/dist
**/node_modules
**/public
pnpm-lock.yaml
demo
experiment
```

(En este momento `demo/` y `experiment/` no existen en DESTINO; se dejan por si se migran después.)

**Paso 2.2 — tipado de ubigeo (✅ 3 archivos / ~15 líneas).**
Crear `DESTINO/app/types/ubigeo.types.ts`:

```ts
/** Departamento -> provincia -> distritos. */
export type UbigeoData = Record<string, Record<string, string[]>>
```

En `DESTINO/server/api/ubigeo/provincias/[dep].ts`, sustituir la línea 1 y la línea 13:

```diff
-import ubigeoData from '~/data/ubigeo-peru.json'
+import ubigeoData from '~/data/ubigeo-peru.json'
+import type { UbigeoData } from '~/types/ubigeo.types'
+
+const data: UbigeoData = ubigeoData
...
-  return Object.keys(ubigeoData?.[depDecoded] ?? {})
+  return Object.keys(data[depDecoded] ?? {})
```

En `DESTINO/server/api/ubigeo/distritos/[dep]/[prov].ts`, igual:

```diff
 import ubigeoData from '~/data/ubigeo-peru.json'
+import type { UbigeoData } from '~/types/ubigeo.types'
+
+const data: UbigeoData = ubigeoData
...
-  return ubigeoData?.[depDecoded]?.[provDecoded] ?? []
+  return data[depDecoded]?.[provDecoded] ?? []
```

**Paso 2.3 — integrar `drodriguez-dev` (⚠ 1 merge / ~150 líneas).**

```powershell
git merge --no-ff origin/drodriguez-dev -m 'port(secretos): integrar SMTP a entorno del equipo (EXCEPCION)'
```

Esto trae: `.env.example`, borra `app/data/contact-config.json` y `app/types/contact-config.types.ts`,
modifica `nuxt.config.ts` y `server/api/contacto.post.ts`, y añade `server/utils/contactEmailTemplate.ts`.
**No resolver conflictos a favor de nuestro fork**: conservar la versión del equipo y renombrar el D3.

**Checks:** `pnpm typecheck`, `pnpm lint`, `pnpm format:check`.
**Commits:**

```text
port(base): ampliar prettierignore para workspaces futuros (CCXP-004)
port(api): tipar handlers de ubigeo sin any (CCXP-005)
port(secretos): integrar SMTP a entorno del equipo (EXCEPCION) (CCXP-006)
```

**PR:** `Port CCXP · Día 02`. Cuerpo del PR incluye la excepción del merge.

---

### D3 — Vie 4 dic · Variables SMTP, escape HTML y logger

**Objetivo:** unificar la convención `SMTP_*` y mitigar inyección HTML.

```powershell
git switch dev
git pull --ff-only
git switch -c port/dia-03
```

**Paso 3.1 — rename de variables (⚠ 2 archivos / ~26 líneas).**
En `DESTINO/.env.example`, reemplazar:

```diff
-NUXT_SMTP_HOST=smtp.gmail.com
-NUXT_SMTP_PORT=465
-NUXT_SMTP_SECURE=true
-NUXT_SMTP_USER=
-NUXT_SMTP_APP_PASSWORD=
-NUXT_MAIL_TO=
+SMTP_HOST=smtp.gmail.com
+SMTP_PORT=465
+SMTP_SECURE=true
+SMTP_USER=
+SMTP_PASSWORD=
+MAIL_FROM=
+MAIL_TO=
+CORS_ORIGINS=
+LOG_LEVEL=info
```

En `DESTINO/nuxt.config.ts`, el bloque que trajo `drodriguez-dev` queda:

```ts
  runtimeConfig: {
    smtp: {
      host: process.env.SMTP_HOST ?? '',
      port: Number(process.env.SMTP_PORT ?? 465),
      secure: process.env.SMTP_SECURE !== 'false',
      user: process.env.SMTP_USER ?? '',
      appPassword: process.env.SMTP_PASSWORD ?? '',
    },
    mailTo: process.env.MAIL_TO ?? '',
  },
```

> Avisar en el cuerpo del PR: el equipo debe actualizar su `.env` productivo con los nuevos nombres.

**Paso 3.2 — escape HTML (✅ 2 archivos / ~24 líneas).**
Crear `DESTINO/server/utils/escape-html.ts` copiando ORIGEN `apps/api/src/shared/escape-html.ts` (12 líneas,
contenido en §2 #6). En `server/api/contacto.post.ts`, importar y envolver cada campo del template:

```diff
+import { escapeHtml } from '../utils/escape-html'
...
-    html: buildContactEmail(body),
+    html: buildContactEmail({
+      ...body,
+      nombres: escapeHtml(body.nombres),
+      apellidos: escapeHtml(body.apellidos),
+      empresa: escapeHtml(body.empresa ?? ''),
+      mensaje: escapeHtml(body.mensaje).replace(/\r?\n/g, '<br />'),
+    }),
```

**Paso 3.3 — logger (✅ 1 archivo / 10 líneas).**
Crear `DESTINO/server/utils/logger.ts` con el contenido de ORIGEN `apps/web/app/utils/logger.ts`.

**Checks:** `pnpm typecheck`, `pnpm lint`, `pnpm format:check`.
**Commits:**

```text
port(secretos): unificar variables SMTP con prefijo SMTP_* (CCXP-007)
port(api): escapar HTML del correo de contacto (CCXP-008)
port(api): anadir logger centralizado (CCXP-009)
```

---

### D4 — Lun 7 dic · Validación de entorno y CORS

**Objetivo:** fail-fast en arranque y CORS restrictivo.

**Paso 4.1 — dependencias (⚠ 1 archivo / 6 líneas + lockfile generado).**
Añadir a `DESTINO/package.json`:

```json
"@t3-oss/env-core": "0.13.11",
"zod": "4.6.7",
"pino": "10.4.0",
"pino-http": "11.0.0",
"vitest": "5.1.2"
```

Luego `pnpm install`. El `pnpm-lock.yaml` se commitea aparte con `⚠ generado`.

**Paso 4.2 — `server/utils/env.ts` (⚠ 1 archivo / 61 líneas).**
Copiar ORIGEN `apps/api/src/config/env.ts`. Ya usa `SMTP_*`, `MAIL_FROM`, `MAIL_TO`,
`CORS_ORIGINS`, `LOG_LEVEL`: no hay que renombrar nada.

**Paso 4.3 — CORS (⚠ 1 archivo / 21 líneas).**
Copiar ORIGEN `apps/api/middleware/cors.ts` a `DESTINO/server/middleware/cors.ts`.
Ajustar el import relativo:

```diff
-import { getAllowedOrigins } from '../src/config/env'
+import { getAllowedOrigins } from '../utils/env'
```

**Checks:** `pnpm typecheck`, `pnpm build`.
**Commits:**

```text
port(base): anadir dependencias de validacion y logging (CCXP-010)
port(api): validar entorno al arrancar (EXCEPCION) (CCXP-011)
port(api): anadir middleware CORS restrictivo (EXCEPCION) (CCXP-012)
```

---

### D5 — Mié 9 dic · Health, shutdown y test de env

**Paso 5.1 — `/health` (✅ 2 archivos / 11 líneas).**
`DESTINO/server/utils/version.ts`:

```ts
export const API_VERSION = '1.0.0'
```

`DESTINO/server/api/health.ts` (copiar de ORIGEN `apps/api/routes/health.ts`, adaptando el import):

```ts
import { defineEventHandler } from 'h3'
import { API_VERSION } from '../utils/version'

export default defineEventHandler(() => ({
  status: 'ok',
  uptime: process.uptime(),
  version: API_VERSION,
}))
```

**Paso 5.2 — shutdown (⚠ 1 archivo / ~15 líneas).**
`DESTINO/server/plugins/shutdown.ts` con `defineNitroPlugin` + hook `close` que llama a `logger.info('shutdown')`.

**Paso 5.3 — test de env (✅ 1 archivo / 12 líneas).**
`DESTINO/server/utils/env.test.ts`: verificar `getAllowedOrigins('a,b')` → `['a','b']`.

**Verificación manual:**

```powershell
pnpm dev
# otra terminal
curl http://localhost:3000/health
```

Esperado: `{"status":"ok","uptime":<num>,"version":"1.0.0"}`.

**Commits:** `CCXP-013` health, `CCXP-014` shutdown, `CCXP-015` test env.

---

### D6 — Jue 10 dic · Skeleton del workspace

**Paso 6.1 — `pnpm-workspace.yaml` (✅ 1 archivo / 2 líneas).**
Añadir arriba:

```yaml
packages:
  - 'apps/*'
  - 'packages/*'

```

Conservar `saveExact`, `allowBuilds` y `minimumReleaseAgeExclude` actuales.

**Paso 6.2 — root `package.json` (✅ 1 archivo / ~14 líneas).**
Reemplazar `scripts` por los del ORIGEN, adaptados mientras `apps/*` no existen:

```json
"scripts": {
  "dev": "pnpm --filter @ccxp/web dev",
  "build": "pnpm -r build",
  "generate": "pnpm --filter @ccxp/web generate",
  "typecheck": "pnpm -r typecheck",
  "lint": "pnpm -r lint",
  "format": "prettier --write .",
  "format:check": "prettier --check .",
  "test": "pnpm -r test"
}
```

> **No mover aún** `app/`, `public/` ni `server/`: hasta el D8 el root sigue siendo la app Nuxt.
> Para que `pnpm -r build` no falle, mantener temporalmente `"build": "nuxt build"` y cambiarlo en el D8.

**Paso 6.3 — `packages/config` (⚠ 4 archivos / ~60 líneas).**
Copiar de ORIGEN: `packages/config/package.json`, `eslint/api.mjs`, `eslint/web.mjs`,
`prettier.config.mjs`, `tsconfig/base.json`, `tsconfig/node.json` (son 6; agrupar en 2 commits de 3 archivos).
Después de esto sí se puede crear `DESTINO/prettier.config.mjs` con:

```js
import config from '@ccxp/config/prettier'

export default config
```

y borrar `.prettierrc` (⚠ 2 archivos / 10 líneas).

**Commits:** `CCXP-016` workspace, `CCXP-017` scripts, `CCXP-018..019` packages/config, `CCXP-020` prettier config.

---

### D7 — Vie 11 dic · Contratos compartidos

**Paso 7.1 — `packages/contracts/package.json` (✅ 1 archivo / 36 líneas → ⚠ por líneas).**
Copiar de ORIGEN.

**Paso 7.2 — esquemas (copiar literal de ORIGEN):**
- `src/contact.ts` (28 líneas) → ⚠
- `src/ubigeo.ts` (13 líneas) → ✅
- `src/problem.ts` (24 líneas) → ⚠
- `src/index.ts` (2 líneas) → ✅

**Paso 7.3 — tests:** `contact.test.ts` (41), `ubigeo.test.ts` (27), `problem.test.ts` (23) → ⚠ en 2 commits.

**Verificación:**

```powershell
pnpm --filter @ccxp/contracts test
pnpm typecheck
```

**Commits:** `CCXP-021` package, `CCXP-022` contact schema, `CCXP-023` ubigeo+problem, `CCXP-024..025` tests.

---

### D8 — Lun 14 dic · Mover el frontend a `apps/web`

> Regla: **3 commits de 8 archivos cada uno**. Los renames no cuentan líneas.
> Antes de empezar, crear `apps/web` y los alias.

```powershell
mkdir -p apps/web
git switch dev; git pull --ff-only; git switch -c port/dia-08
```

**Paso 8.1 — tanda A (8 renames):**

```powershell
git mv app/app.vue apps/web/app.vue
git mv app/pages/index.vue apps/web/app/pages/index.vue
git mv app/pages/proyectos/index.vue apps/web/app/pages/proyectos/index.vue
git mv 'app/pages/proyectos/[id].vue' 'apps/web/app/pages/proyectos/[id].vue'
git mv app/pages/servicios/index.vue apps/web/app/pages/servicios/index.vue
git mv 'app/pages/servicios/[slug].vue' 'apps/web/app/pages/servicios/[slug].vue'
git mv app/components apps/web/app/components
git mv app/composables apps/web/app/composables
```

**Paso 8.2 — tanda B (8 renames):** `app/assets`, `app/data`, `app/types`, `app/layouts`,
`app/plugins`, `app/utils`, `public`, `nuxt.config.ts` → dentro de `apps/web/`.

**Paso 8.3 — tanda C (8 renames):** `tsconfig.json`, `eslint.config.mjs`, `README.md`,
`app/error.vue`, `app/middleware`, `app/styles`, `public/favicon.ico`, `public/robots.txt` (si existen).
Ajustar `apps/web/nuxt.config.ts`: `srcDir: 'app'` se mantiene, pero ahora relativo a `apps/web`.

**Paso 8.4 — reactivar scripts (✅ 1 archivo / 3 líneas):**
En root `package.json`: `"build": "pnpm -r build"`, `"dev": "pnpm --filter @ccxp/web dev"`.

**Verificación:** `pnpm install`, `pnpm build`, `curl localhost:3000/` → 200.
**Commits:** `CCXP-026`, `CCXP-027`, `CCXP-028` (renames) + `CCXP-029` (scripts).

---

### D9 — Mar 15 dic · Nacer de `apps/api`

**Paso 9.1 — `apps/api/nitro.config.ts` (✅ 1 archivo / 6 líneas).** Copiar de ORIGEN.

**Paso 9.2 — `apps/api/package.json` (⚠ 1 archivo / 37 líneas).** Copiar de ORIGEN.
Ajustar `name` a `@ccxp/api` y verificar que las dependencias ya están en el lockfile del D4.

**Paso 9.3 — mover handlers (renames en tandas de ≤8):**

```powershell
mkdir -p apps/api/routes/api/ubigeo
git mv server/api/contacto.post.ts apps/api/routes/api/contacto.post.ts
git mv server/api/ubigeo/departamentos.ts apps/api/routes/api/ubigeo/departamentos.get.ts
git mv server/api/ubigeo/provincias/'[dep].ts' apps/api/routes/api/ubigeo/provincias/'[dep].get.ts'
git mv server/api/ubigeo/distritos/'[dep]'/'[prov].ts' apps/api/routes/api/ubigeo/distritos/'[dep]'/'[prov].get.ts'
```

> No olvidar el sufijo `.get.ts`: Nitro distingue método por extensión.

**Paso 9.4 — mover datos (✅ 1 rename):**

```powershell
git mv apps/web/app/data/ubigeo-peru.json apps/api/src/modules/ubigeo/data/ubigeo-peru.json
```

**Paso 9.5 — proxy en `apps/web/nuxt.config.ts` (✅ 1 archivo / 6 líneas):**

```ts
  routeRules: {
    '/api/**': {
      proxy: `${process.env.NUXT_API_TARGET ?? 'http://localhost:3001'}/api/**`,
    },
  },
```

**Verificación:** arrancar API en :3001 y web en :3000; `curl localhost:3000/api/ubigeo/departamentos`.

**Commits:** `CCXP-030` nitro config, `CCXP-031` package, `CCXP-032` routes, `CCXP-033` proxy.

---

### D10 — Mié 16 dic · Capas de contacto

**Paso 10.1 — `mail-sender.ts` + `smtp-mail-sender.ts` (⚠ 2 archivos / 65 líneas).**
Copiar de ORIGEN a `apps/api/src/modules/contact/`. `SmtpMailSender` ya lee `SmtpConfig`
desde `env.ts`, compatible con `SMTP_*`.

**Paso 10.2 — `contact.service.ts` (⚠ 1 archivo / 79 líneas).**
Copiar de ORIGEN. Verificar que el import de `@ccxp/contracts` resuelve por `workspace:*`.

**Paso 10.3 — `email-template.ts` (⚠ 1 archivo / 25 líneas).**
Copiar de ORIGEN. Sustituye al `server/utils/contactEmailTemplate.ts` que trajo `drodriguez-dev`
(eliminar ese archivo en el mismo commit).

**Verificación:** `pnpm --filter @ccxp/api typecheck` y `pnpm --filter @ccxp/api test`.

**Commits:** `CCXP-034`, `CCXP-035`, `CCXP-036`.

---

### D11 — Jue 17 dic · Capas de ubigeo

**Paso 11.1 — tipos + interfaz (✅ 2 archivos / 10 líneas):**
`apps/api/src/modules/ubigeo/ubigeo.types.ts` y `ubigeo.repository.ts` desde ORIGEN.

**Paso 11.2 — repositorio + servicio (⚠ 2 archivos / 86 líneas):**
`json-ubigeo.repository.ts` y `ubigeo.service.ts` desde ORIGEN.

**Paso 11.3 — controllers delgados (⚠ 2 archivos / 33 líneas):**
`apps/api/src/modules/contact/controller.ts` y `apps/api/src/modules/ubigeo/controller.ts`.
Después, los handlers de `apps/api/routes/api/**` quedan de una línea: reexportar el controller inyectado.

**Verificación:** `curl localhost:3001/api/ubigeo/provincias/Arequipa` devuelve array.

**Commits:** `CCXP-037`, `CCXP-038`, `CCXP-039`.

---

### D12 — Vie 18 dic · DI, tests y observabilidad

**Paso 12.1 — container (⚠ 2 archivos / 39 líneas):**
`apps/api/src/container.ts` + `apps/api/src/index.ts` desde ORIGEN.

**Paso 12.2 — tests (⚠ 2 archivos / ~117 líneas):**
`contact.service.test.ts` (84) y `ubigeo.service.test.ts` (33) desde ORIGEN.
Usar fakes de `MailSender` y `UbigeoRepository` (ya vienen en los tests).

**Paso 12.3 — observabilidad (⚠ 1 archivo / 42 líneas):**
`apps/api/plugins/observability.ts` desde ORIGEN. Mover `server/utils/logger.ts` del D3 a
`apps/api/src/config/logger.ts` y `server/utils/env.ts` a `apps/api/src/config/env.ts`
(2 renames, 0 líneas) — hacerlo en el mismo paso 12.3.

**Verificación:** `pnpm test` → debe dar los mismos 29 tests que el fork.

**Commits:** `CCXP-040`, `CCXP-041`, `CCXP-042`.

---

### D13 — Lun 21 dic · Deploy (1 excepción)

**Paso 13.1 — Dockerfiles (⚠ 2 commits / 1 archivo cada uno):**
Copiar `apps/api/Dockerfile` (27 líneas) y `apps/web/Dockerfile` (33) desde ORIGEN.

**Paso 13.2 — compose + Nginx (⚠ 1 commit / 2 archivos / 199 líneas):**
Copiar `deploy/docker-compose.yml` (97) y `deploy/nginx/ccip.conf` (102).
Sustituir `tu-dominio.com` por el dominio real **solo cuando se confirme**; si no, dejar placeholder y anotarlo.

**Paso 13.3 — `.dockerignore` y `deploy/README.md` (⚠ 2 archivos / 138 líneas).**
Copiar desde ORIGEN.

**Verificación:**

```powershell
docker compose -f deploy/docker-compose.yml config --quiet
```

**Commits:** `CCXP-043` Dockerfile api, `CCXP-044` Dockerfile web, `CCXP-045` compose+nginx, `CCXP-046` dockerignore+runbook.

> ⚠ Esto consume la excepción #5 (compose+Nginx con dominio). Queda la #6 para el cierre del D14.

---

### D14 — Mar 22 dic · SEO, v1, muestra visual y cierre

**Paso 14.1 — SEO dinámico (⚠ 3 archivos / 69 líneas, 1 excepción).**
Copiar desde ORIGEN:
- `apps/web/server/routes/sitemap.xml.get.ts` (45)
- `apps/web/server/routes/robots.txt.get.ts` (11)
- `apps/web/server/utils/site-url.ts` (13)

Borrar los estáticos duplicados `apps/web/public/sitemap.xml` y `apps/web/public/robots.txt`
(2 archivos, ~80 líneas) en el mismo commit.

**Paso 14.2 — `/api/v1` (⚠ excepción única para 6 archivos / ~98 líneas):**
Copiar desde ORIGEN:
- `apps/api/routes/api/v1/contacto.post.ts`
- `apps/api/routes/api/v1/ubigeo/departamentos.get.ts`
- `apps/api/routes/api/v1/ubigeo/provincias/[dep].get.ts`
- `apps/api/routes/api/v1/ubigeo/distritos/[dep]/[prov].get.ts`
- `apps/api/src/shared/http-error.ts` (33)
- `apps/api/src/modules/ubigeo/ubigeo.errors.ts` (15)

Registrar en `apps/api/src/container.ts` los controllers v1 (2 líneas) — mismo commit.

**Paso 14.3 — muestra visual (⚠ excepción única para 4 archivos / 171 líneas):**
Copiar `BaseButton.vue`, `BaseInput.vue` desde `ORIGEN/experiment/app/components/base/` a
`apps/web/app/components/base/`, y `tokens.css`, `tokens.scss` desde `ORIGEN/apps/web/app/styles/`.
Ajustar imports si `BaseInput` referencia `@/components/base/...`.

**Paso 14.4 — cierre (⚠ docs):**
Actualizar `DESTINO/README.md` con arquitectura, scripts y deploy; ejecutar smoke:

```powershell
curl localhost:3000/
curl localhost:3000/proyectos
curl localhost:3000/api/ubigeo/departamentos
curl localhost:3000/api/v1/ubigeo/departamentos
curl localhost:3000/health
curl localhost:3000/sitemap.xml
curl localhost:3000/robots.txt
```

Crear tag:

```powershell
git tag -a v1.0.0-port -m 'Entrega CCIP port desde fork'
```

**Commits:** `CCXP-047` SEO, `CCXP-048` v1, `CCXP-049` visual, `CCXP-050` docs+tag.

> **Se agotaron las 6 excepciones.** Cualquier movimiento adicional en esta ventana debe
> dividirse en archivos de ≤15 líneas o pasarse a la Fase 4.

---

## 4. Registro diario (rellenar después de cada PR)

```markdown
### Día NN — 2026-12-NN

- PR: <url>
- Rama: port/dia-NN → dev
- Commits:
  - CCXP-NNN `port(scope): ...` — N archivos / L líneas ✅|⚠
  - CCXP-NNN `port(scope): ...` — N archivos / L líneas ✅|⚠
  - CCXP-NNN `port(scope): ...` — N archivos / L líneas ✅|⚠
- Origen en el fork: <hash>:<ruta>
- Excepciones usadas acumuladas: N / 6
- Checks: format:check ☐ · typecheck ☐ · lint ☐ · test ☐ · build ☐
- Smoke: <urls con 200>
- Estado: Abierto / Aprobado / Mergeado
- Notas: <bloqueos o decisiones>
```

---

## 5. Backlog — Fase 4 (después del 22 dic)

1. Migrar `ORIGEN/experiment/app/**` completo a `apps/web` (PlanetScene 746 L, Contact 487 L,
   SiteFooter 328 L, Hero 321 L, Approach 308 L, About 299 L), 1 excepción por componente.
2. Llevar `ORIGEN/experiment/server/api/**` (site, services, posts, legal, capabilities,
   testimonials) a `apps/api` y unificar con `contacto`/`ubigeo` bajo un solo contrato v1.
3. Sustituir el `setTimeout(1100)` de `Contact.vue` por `POST /api/v1/contacto`.
4. Eliminar la copia duplicada `ORIGEN/demo/src` (idéntica a `experiment/src`).
5. Regenerar lockfiles una sola vez por fase; no portar `package-lock.json` (13.855 L).
6. Optimizar assets (video 11 MB, duplicados jpg/webp) solo con aprobación.
7. Probar `docker compose up -d` en VPS con dominio y SMTP reales.
8. Rotar la app password: sigue expuesta en el historial del primer commit del fork.

---

## 6. Decisiones cerradas y riesgos

**Cerradas (2026-11-30):** documento en el fork · ≤15 líneas con 6 excepciones · backend primero ·
merge sin squash · base `origin/dev` · integrar `drodriguez-dev` · variables `SMTP_*` · push confirmado.

**Riesgos vigilados:**

1. El rename `NUXT_SMTP_*` → `SMTP_*` cambia el `.env.example` del otro equipo: avisar en el PR D3.
2. No portar `prettier.config.mjs` hasta que exista `packages/config` (D6), o Prettier queda roto.
3. No cambiar los scripts `build`/`dev` a `--filter` hasta que `apps/web` exista (D8).
4. `pnpm install` tras el D4 y el D6; el lockfile se regenera, no se copia del fork.
5. `origin/drodriguez-dev` no está fusionado en `dev`: si el equipo lo fusiona antes del D2,
   hacer `git pull --ff-only` y **omitir** el merge del paso 2.3.
