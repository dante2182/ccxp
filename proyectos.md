# proyectos.md — Runbook de traslado CCXP → ccip-website (nivel de subpasos)

> **Documento de control.** Vive en el fork `F:\ccip\nuevProj\ccxp`.
> Destino: `F:\ccip\nuevProj\ccip-website`. Ventana: 2 → 22 dic 2026 (14 días hábiles; 8 feriado).
> **No se ha portado código aún.** Este archivo es la guía de ejecución.

---

## 0. Cómo leer y usar este runbook

### 0.1 Glosario mínimo

| Término | Explicación |
| --- | --- |
| `ORIGEN` | `F:\ccip\nuevProj\ccxp` (nuestro fork; aquí está todo lo que queremos llevar). |
| `DESTINO` | `F:\ccip\nuevProj\ccip-website` (proyecto del otro equipo; aquí se aplica el port). |
| `git switch -c rama dev` | Crea una rama nueva partiendo de `dev` y se cambia a ella. Nunca se trabaja directo en `dev`. |
| `git mv` | Mueve/renombra un archivo **y lo registra en Git**. No equivale a `Move-Item` + `git add`. |
| `--ff-only` | Actualiza la rama solo si puede hacerlo sin merge; evita merge commits accidentales. |
| `--no-ff` | Fuerza un merge commit; se usa para integrar `drodriguez-dev` y dejar rastro explícito. |
| `pnpm -r` | Ejecuta el script en todos los paquetes del workspace (`apps/*`, `packages/*`). |
| `pnpm --filter @ccxp/api` | Ejecuta el script solo en ese paquete. |
| Nitro | El servidor que usa Nuxt. Las rutas `.get.ts` / `.post.ts` definen el método HTTP. |
| `📦 traslado` | Copiar un archivo sin editarlo: cuenta como 1 archivo y 0 líneas (§0.5). |

### 0.2 Convenciones de escritura

Cada paso tiene esta forma:

```text
Paso X.Y — título
  X.Y.1 Explicación: por qué se hace.
  X.Y.2 Comando / contenido exacto.
  X.Y.3 Resultado esperado.
  X.Y.4 Verificación: comando para comprobarlo.
  X.Y.5 Si falla: acción correctiva.
```

Símbolos: `✅` cumple la regla · `⚠` excepción documentada · `📦` copia literal (1 archivo / 0 líneas).

### 0.3 Reglas de oro

1. **≤8 archivos por commit.** Medir:
   ```powershell
   git show --name-only --format= HEAD | Measure-Object -Line
   ```
2. **10–15 líneas adaptadas por commit**, máximo 15. Medir:
   ```powershell
   git show --numstat --format= HEAD
   ```
3. Renames puros = 0 líneas. Binarios = 1 archivo / 0 líneas. Copias literales = `📦` (§0.5).
4. Lockfiles: regenerar una vez por fase, nunca copiar del fork.
5. **6 excepciones en total** (3 en S1, 1 en S2, 2 en S3). Cada PR con excepción lleva:
   ```text
   ⚠ EXCEPCIÓN: <motivo>. Archivos: <n>. Líneas adaptadas: <n>. Alternativa descartada: <por qué>.
   ```
6. Un PR por día contra `dev`. **Merge sin squash** para conservar los commits pequeños.
7. Después de abrir el PR, **no force-push**: los ajustes de review son commits nuevos.
8. Antes de pedir review: `pnpm format:check`, `typecheck`, `lint`, `test`, `build`.

### 0.4 Plantillas

**Commit:**

```text
port(<scope>): <verbo> <qué> (CCXP-NNN)

Origen: <hash>:<ruta>
[⚠ EXCEPCIÓN: ...]
```

**PR:**

```text
Título: Port CCXP · Día NN
Base: dev ← port/dia-NN
Cuerpo:
- Ítems: ...
- Commits: CCXP-NNN, ...
- Excepciones usadas: N / 6
- Checks: ✅ format / typecheck / lint / test / build
- Evidencia: <curl o captura>
```

### 0.5 Cómo contar las líneas (clave para no romper el acuerdo)

- **📦 Traslado literal:** copiar un archivo del fork **sin editar nada** = 1 archivo / 0 líneas.
  Se trata igual que un `git mv`: no se está escribiendo código, se está reproduciendo un archivo
  ya revisado y testeado en el fork.
- **✅ Adaptación:** cada línea que se escriba o cambie en DESTINO sí cuenta (imports, nombres de
  variables, dominios, constantes).
- **⚠ Excepción:** fusión de ramas o adaptación extensa que supera 15 líneas. Presupuesto cerrado: 6.

Las 6 excepciones reales del plan: **D2** merge de `drodriguez-dev`, **D3** rename SMTP,
**D4** `env.ts` adaptado, **D6** `packages/config` adaptado, **D13** compose+Nginx, **D14** docs finales.

### 0.6 Arranque y rollback de cada día

```powershell
# Arranque
git switch dev
git pull --ff-only
git switch -c port/dia-NN

# Deshacer antes de abrir PR
git switch dev
git branch -D port/dia-NN

# Deshacer después de abrir PR
git revert <sha>
```

---

## 1. Estado verificado (2026-11-30)

### 1.1 Mapa de referencias

| Ref | Repo | Estado | Uso |
| --- | --- | --- | --- |
| `main` = `dd28ab9` | DESTINO | 24 ene, npm, sin tooling | **No se usa**. |
| `dev` = `a365442` | DESTINO | 30 nov, pnpm + ESLint/Prettier | **Base del port**. |
| `origin/drodriguez-dev` = `df3b3c4` | DESTINO | SMTP→`.env`, plantilla separada | Se integra en D2. |
| `main` = `d3f6f36` | ORIGEN | Fork con este runbook pushado | Fuente de copias. |

**Dato clave:** el árbol del primer commit del fork (`8f3b0ee`, tree `0dd4002…`) es idéntico al de
`origin/dev@676411b`. El fork es, literalmente, `dev` + 5 commits propios. Portar es re-aplicar
esos 5 commits troceados.

### 1.2 Lo que ya existe en `dev` y NO se port dos veces

- Migración npm → pnpm (`packageManager`, `pnpm-lock.yaml`).
- `eslint.config.mjs`, `.prettierrc`, `.vscode/settings.json`.
- `@types/node` fijo y scripts `format`, `lint`, `typecheck`.

### 1.3 Lo que NO existe en `dev` y sí se porta

`.gitattributes`, `prettier.config.mjs`, `packages/*`, `apps/*`, `deploy/*`,
validación de entorno, `escape-html`, `/health`, `pino`, Zod, `/api/v1`, SEO dinámico.

---

## 2. Mapa origen → destino

> Las filas que dicen "copiar" se contabilizan como `📦` según §0.5, aunque en la columna "Tipo" diga `⚠`.

| # | ORIGEN | DESTINO | Acción | Tipo |
| --- | --- | --- | --- | --- |
| 1 | `.gitattributes` | `.gitattributes` | copiar | ✅ |
| 2 | `.vscode/launch.json` | idem | cambiar `8080`→`3000` | ✅ |
| 3 | `.prettierignore` | idem | reemplazar | ✅ |
| 4 | `origin/drodriguez-dev` | `port/dia-02` | merge `--no-ff` | ⚠ #1 |
| 5 | `app/data/contact-config.json` | (ya borrado por #4) | verificar | ✅ |
| 6 | `apps/api/src/shared/escape-html.ts` | `server/utils/escape-html.ts` | copiar | 📦 |
| 7 | `server/api/contacto.post.ts` | idem | usar `escapeHtml` | ✅ |
| 8 | `apps/web/app/utils/logger.ts` | `server/utils/logger.ts` | copiar | 📦 |
| 9 | `apps/api/src/config/env.ts` | `server/utils/env.ts` | copiar | ⚠ #3 (D4) |
| 10 | `apps/api/middleware/cors.ts` | `server/middleware/cors.ts` | copiar + 1 import | ✅ |
| 11 | `apps/api/routes/health.ts` | `server/api/health.ts` | copiar + 1 import | ✅ |
| 12 | `apps/api/src/config/version.ts` | `server/utils/version.ts` | copiar | 📦 |
| 13 | `pnpm-workspace.yaml` | idem | añadir `packages:` | ✅ |
| 14 | `package.json` root | idem | scripts | ✅ |
| 15 | `packages/config/**` (6 archivos) | idem | copiar en 2 commits | ⚠ #4 (D6) |
| 16 | `packages/contracts/src/*` (8 archivos) | idem | copiar en 4 commits | 📦 |
| 17 | `app/**`, `public/**`, configs | `apps/web/**` | `git mv` en 2 tandas | 📦 |
| 18 | `server/api/**` | `apps/api/routes/api/**` | `git mv` | 📦 |
| 19 | `app/data/ubigeo-peru.json` | `apps/api/src/modules/ubigeo/data/` | `git mv` | 📦 |
| 20 | módulos `contact` / `ubigeo` | `apps/api/src/modules/**` | copiar | 📦 |
| 21 | `container.ts`, `observability.ts`, tests | `apps/api/src/**`, `plugins/**` | copiar | 📦 |
| 22 | Dockerfiles, `deploy/**` | idem | copiar | ⚠ #5 (D13) |
| 23 | sitemap/robots, `/api/v1` | `apps/web/server`, `apps/api/routes` | copiar | 📦 |
| 24 | `BaseReveal`, `BrandLogo`, `tokens.css`, `tokens.scss` | `apps/web/app/**` | copiar (muestra visual) | 📦 |
| 25 | README final + tag | DESTINO | adaptar | ⚠ #6 (D14) |

---

## 3. Instrucciones día por día

### D1 — Mié 2 dic · Cimientos (sin excepciones)

**Objetivo:** normalizar saltos de línea y arreglar la depuración. No tocar dependencias ni código.

#### Preparación

- **1.0.1 Explicación:** cada día parte de `dev` actualizado para no arrastrar Work en progreso de otro día.
- **1.0.2 Comando:**
  ```powershell
  git switch dev
  git pull --ff-only
  git switch -c port/dia-01
  ```
- **1.0.3 Esperado:** `Switched to a new branch 'port/dia-01'`.
- **1.0.4 Verificación:** `git status --short --branch` → `## port/dia-01`.
- **1.0.5 Si falla:** si `pull` dice "divergent", parar y avisar; no forzar.

#### Paso 1.1 — `.gitattributes` (✅ 1 archivo / 10 líneas)

- **1.1.1 Explicación:** el repo venía con CRLF en disco y Prettier exige LF. Sin este archivo,
  `format:check` vuelve a romperse en cuanto alguien edite desde Windows.
- **1.1.2 Contenido exacto de `DESTINO/.gitattributes`:**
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
- **1.1.3 Esperado:** Git deja de convertir imágenes y fuentes a texto.
- **1.1.4 Verificación:**
  ```powershell
  git check-attr text eol -- public/images/hero.webp
  ```
  Debe devolver `text: unset` / `eol: unspecified`.
- **1.1.5 Si falla:** revisar que no exista otro `.gitattributes` en un subdirectorio.

#### Paso 1.2 — puerto de depuración (✅ 1 archivo / 1 línea)

- **1.2.1 Explicación:** `launch.json` apuntaba a 8080, pero Nuxt sirve en 3000. Depurar abría una
  página vacía y parecía un fallo de la app.
- **1.2.2 Comando:** editar `DESTINO/.vscode/launch.json`:
  ```diff
  -            "url": "http://localhost:8080",
  +            "url": "http://localhost:3000",
  ```
- **1.2.3 Esperado:** una sola línea cambiada.
- **1.2.4 Verificación:** `git diff --numstat -- .vscode/launch.json` → `1 1`.
- **1.2.5 Si falla:** comprobar que el archivo use 4 espacios de indentación (estado actual de `dev`).

#### Cierre del día

- **1.3.1 Checks:**
  ```powershell
  pnpm format:check
  ```
- **1.3.2 Commits:**
  ```text
  port(base): anadir gitattributes con eol lf (CCXP-002)
  port(base): corregir puerto de depuracion a 3000 (CCXP-003)
  ```
- **1.3.3 PR:** `Port CCXP · Día 01` → `dev`, sin excepciones.
- **1.3.4 Registro:** copiar la plantilla de §4 con fecha 2026-12-02.

---

### D2 — Jue 3 dic · Tipado y SMTP del equipo (excepción #1)

**Objetivo:** que `typecheck` pase e integrar el trabajo del otro equipo sin duplicarlo.

#### Preparación

- **2.0.1 Preparación:** igual que D1, pero con `port/dia-02`.
- **2.0.2 Explicación:** si el equipo ya fusionó `drodriguez-dev` en `dev` antes de hoy, el merge del
  paso 2.3 debe omitirse. Verificar con:
  ```powershell
  git log --oneline dev..origin/drodriguez-dev
  ```

#### Paso 2.1 — `.prettierignore` (✅ 1 archivo / 10 líneas)

- **2.1.1 Explicación:** los ignore actuales solo aplican a la raíz. Con `apps/*` y `packages/*`
  haría falta `**/` para que `.nuxt`, `.output` y `dist` se ignoren en cualquier profundidad.
- **2.1.2 Contenido:**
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
- **2.1.3 Esperado:** `demo` y `experiment` quedan preparados por si se migran después.
- **2.1.4 Verificación:** `pnpm format:check`.
- **2.1.5 Si falla:** comprobar que no se haya borrado `pnpm-lock.yaml` de la lista.

#### Paso 2.2 — tipado de ubigeo (✅ 3 archivos / ~15 líneas)

- **2.2.1 Explicación:** los handlers indexaban un JSON importado con un `string` cualquiera;
  TypeScript 5.9 con project references lanzaba TS7053. Se crea un tipo índice real, sin `any`.
- **2.2.2 Crear `DESTINO/app/types/ubigeo.types.ts`:**
  ```ts
  /** Departamento -> provincia -> distritos. */
  export type UbigeoData = Record<string, Record<string, string[]>>
  ```
- **2.2.3 Editar `DESTINO/server/api/ubigeo/provincias/[dep].ts`:**
  ```diff
   import ubigeoData from '~/data/ubigeo-peru.json'
  +import type { UbigeoData } from '~/types/ubigeo.types'
  +
  +const data: UbigeoData = ubigeoData
  ...
  -  return Object.keys(ubigeoData?.[depDecoded] ?? {})
  +  return Object.keys(data[depDecoded] ?? {})
  ```
- **2.2.4 Editar `DESTINO/server/api/ubigeo/distritos/[dep]/[prov].ts`:**
  ```diff
   import ubigeoData from '~/data/ubigeo-peru.json'
  +import type { UbigeoData } from '~/types/ubigeo.types'
  +
  +const data: UbigeoData = ubigeoData
  ...
  -  return ubigeoData?.[depDecoded]?.[provDecoded] ?? []
  +  return data[depDecoded]?.[provDecoded] ?? []
  ```
- **2.2.5 Esperado:** desaparece TS7053.
- **2.2.6 Verificación:** `pnpm typecheck`.
- **2.2.7 Si falla:** revisar que el JSON tenga forma `dep → prov → string[]` (lo tiene).

#### Paso 2.3 — integrar `drodriguez-dev` (⚠ excepción #1)

- **2.3.1 Explicación:** el otro equipo ya movió SMTP a `.env`, borró `contact-config.json` y separó
  la plantilla. Rehacerlo generaría conflictos y duplicaría su trabajo. Se integra tal cual.
- **2.3.2 Comando:**
  ```powershell
  git merge --no-ff origin/drodriguez-dev -m 'port(secretos): integrar SMTP a entorno del equipo (EXCEPCION)'
  ```
- **2.3.3 Esperado:** 6 archivos afectados, ~150 líneas. Trae `.env.example` con `NUXT_SMTP_*`.
- **2.3.4 Verificación:**
  ```powershell
  git show --stat --oneline HEAD
  Test-Path app/data/contact-config.json
  ```
  El segundo comando debe devolver `False`.
- **2.3.5 Si hay conflictos:** resolver **a favor de `drodriguez-dev`** en `nuxt.config.ts` y
  `server/api/contacto.post.ts`; el rename de variables se hace mañana, no hoy.
- **2.3.6 Justificación de la excepción:** es una fusión de una rama del equipo; partirla en commits
  pequeños alteraría su historial y no aportaría valor.

#### Cierre del día

- **2.4.1 Checks:** `pnpm typecheck`, `pnpm lint`, `pnpm format:check`.
- **2.4.2 Commits:**
  ```text
  port(base): ampliar prettierignore para workspaces futuros (CCXP-004)
  port(api): tipar handlers de ubigeo sin any (CCXP-005)
  port(secretos): integrar SMTP a entorno del equipo (EXCEPCION) (CCXP-006)
  ```
- **2.4.3 PR:** con el texto de excepción #1 en el cuerpo.

---

### D3 — Vie 4 dic · Variables SMTP, escape y logger (excepción #2)

**Objetivo:** unificar la convención acordada `SMTP_*` y cerrar la inyección HTML del correo.

#### Paso 3.1 — rename de variables (⚠ excepción #2)

- **3.1.1 Explicación:** el equipo usaba `NUXT_SMTP_*`; nuestro `apps/api` usa `SMTP_*`. Elegimos la
  convención del fork para no tener dos esquemas cuando se extraiga la API el D9.
- **3.1.2 `DESTINO/.env.example`:**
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
- **3.1.3 `DESTINO/nuxt.config.ts`:**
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
- **3.1.4 Esperado:** cero referencias a `NUXT_SMTP_` en el repo.
- **3.1.5 Verificación:**
  ```powershell
  git grep -n NUXT_SMTP_
  ```
  Debe no devolver nada.
- **3.1.6 Si falla:** buscar en `deploy/` o README; si aparece, cambiarlo aquí también.
- **3.1.7 Aviso:** en el cuerpo del PR: "El equipo debe actualizar su `.env` productivo".

#### Paso 3.2 — escape HTML (✅ 2 archivos / ~24 líneas adaptadas)

- **3.2.1 Explicación:** `buildContactEmail` interpolaba `body.*` directamente en HTML. Un `<script>`
  en el mensaje llegaba al correo. Se escapa antes de construir el template.
- **3.2.2 Crear `DESTINO/server/utils/escape-html.ts` (📦 copia literal de ORIGEN):**
  ```ts
  const HTML_ENTITIES: Record<string, string> = {
    '&': '&amp;',
    '<': '&lt;',
    '>': '&gt;',
    '"': '&quot;',
    "'": '&#39;',
  }

  /** Escapa caracteres que podrían inyectar HTML en el correo. */
  export function escapeHtml(value: string): string {
    return value.replace(/[&<>"']/g, (character) => HTML_ENTITIES[character] ?? character)
  }
  ```
- **3.2.3 Editar `DESTINO/server/api/contacto.post.ts`:**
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
- **3.2.4 Esperado:** el correo sigue viéndose igual; los caracteres peligrosos salen como entidades.
- **3.2.5 Verificación:** enviar un payload de prueba con `mensaje: "<script>alert(1)</script>"`
  y revisar el HTML generado (o el test del D10).
- **3.2.6 Si falla:** comprobar que `ContactPayload` acepte `empresa` opcional (lo acepta).

#### Paso 3.3 — logger (📦 1 archivo / 10 líneas)

- **3.3.1 Explicación:** centraliza el formato de logs antes de meter `pino` en el D4.
- **3.3.2 Copiar** `ORIGEN/apps/web/app/utils/logger.ts` → `DESTINO/server/utils/logger.ts`.
- **3.3.3 Verificación:** `pnpm lint` (no debe haber `console.error` nuevo).

#### Cierre del día

- **3.4.1 Checks:** `pnpm typecheck`, `pnpm lint`, `pnpm format:check`.
- **3.4.2 Commits:**
  ```text
  port(secretos): unificar variables SMTP con prefijo SMTP_* (CCXP-007)
  port(api): escapar HTML del correo de contacto (CCXP-008)
  port(api): anadir logger centralizado (CCXP-009)
  ```

---

### D4 — Lun 7 dic · Entorno validado y CORS (excepción #3)

**Objetivo:** que el servidor fallo rápido si falta SMTP y que CORS no sea `*`.

#### Paso 4.1 — dependencias (✅ 1 archivo / 6 líneas + lockfile generado)

- **4.1.1 Explicación:** `@t3-oss/env-core` + Zod validan `process.env` al arrancar; `pino` y
  `pino-http` dan logs JSON con request-id; `vitest` da los tests que hoy no existen en DESTINO.
- **4.1.2 Editar `DESTINO/package.json`, bloque `devDependencies`:**
  ```json
  "@t3-oss/env-core": "0.13.11",
  "zod": "4.6.7",
  "pino": "10.4.0",
  "pino-http": "11.0.0",
  "vitest": "5.1.2",
  ```
  (Y en `scripts`: `"test": "vitest run"`.)
- **4.1.3 Comando:**
  ```powershell
  pnpm install
  ```
- **4.1.4 Esperado:** `pnpm-lock.yaml` cambia. Se commitea aparte con `⚠ generado`.
- **4.1.5 Verificación:** `pnpm --version` debe devolver **12.15.0**, el fijado en el `packageManager` de DESTINO (no el 12.23.0 del fork). Si devuelve otro valor, no ejecutar `pnpm install` hasta corregirlo.

#### Paso 4.2 — `env.ts` (⚠ excepción #3)

- **4.2.1 Explicación:** es el corazón de la configuración; partirlo en dos archivos dejaría un
  estado intermedio donde el servidor arranca sin validar.
- **4.2.2 Copiar** `ORIGEN/apps/api/src/config/env.ts` → `DESTINO/server/utils/env.ts`.
  Ya usa `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD`, `MAIL_FROM`,
  `MAIL_TO`, `CORS_ORIGINS`, `LOG_LEVEL`: **no hay que renombrar nada**.
- **4.2.3 Verificación:**
  ```powershell
  pnpm exec tsc --noEmit
  ```

#### Paso 4.3 — CORS (✅ 1 archivo / 1 línea adaptada)

- **4.3.1 Explicación:** el proxy de Nginx hace same-origin; si algún día se sirve la API en otro
  dominio, se usa allow-list, nunca `*`.
- **4.3.2 Copiar** `ORIGEN/apps/api/middleware/cors.ts` → `DESTINO/server/middleware/cors.ts`.
- **4.3.3 Adaptar el import:**
  ```diff
  -import { getAllowedOrigins } from '../src/config/env'
  +import { getAllowedOrigins } from '../utils/env'
  ```
- **4.3.4 Verificación:**
  ```powershell
  curl -I http://localhost:3000/api/ubigeo/departamentos
  ```
  Sin header `Origin`, no debe aparecer `access-control-allow-origin`.

#### Cierre del día

- **4.4.1 Checks:** `pnpm typecheck`, `pnpm build`.
- **4.4.2 Commits:**
  ```text
  port(base): anadir dependencias de validacion y logging (CCXP-010)
  port(base): regenerar lockfile tras dependencias (CCXP-011)
  port(api): validar entorno al arrancar (EXCEPCION) (CCXP-012)
  port(api): anadir middleware CORS restrictivo (CCXP-013)
  ```

---

### D5 — Mié 9 dic · Health, shutdown y primer test

**Objetivo:** darle a Compose/PM2 una señal de vida y cerrar recursos limpio.

#### Paso 5.1 — `/health` (✅ 2 archivos / 11 líneas)

- **5.1.1 Explicación:** sin healthcheck, un contenedor caído sigue recibiendo tráfico.
- **5.1.2 Crear `DESTINO/server/utils/version.ts`:**
  ```ts
  export const API_VERSION = '1.0.0'
  ```
- **5.1.3 Crear `DESTINO/server/api/health.ts`:**
  ```ts
  import { defineEventHandler } from 'h3'
  import { API_VERSION } from '../utils/version'

  export default defineEventHandler(() => ({
    status: 'ok',
    uptime: process.uptime(),
    version: API_VERSION,
  }))
  ```
- **5.1.4 Esperado:** JSON con tres claves.
- **5.1.5 Verificación:** `curl http://localhost:3000/health`.

#### Paso 5.2 — shutdown (✅ 1 archivo / 13 líneas)

- **5.2.1 Explicación:** Nitro ya intercepta `SIGTERM`; aquí solo cerramos lo que nosotros abrimos
  (en este momento, nada; más adelante el transporter de correo).
- **5.2.2 Crear `DESTINO/server/plugins/shutdown.ts`:**
  ```ts
  import { defineNitroPlugin } from 'nitropack/runtime'
  import { logger } from '../utils/logger'

  export default defineNitroPlugin((nitro) => {
    nitro.hooks.hook('close', async () => {
      logger.info('shutdown complete')
    })
  })
  ```
- **5.2.3 Verificación:** arrancar con `pnpm dev` y cortar con `Ctrl+C`; el log debe aparecer.

#### Paso 5.3 — test de env (✅ 1 archivo / 12 líneas)

- **5.3.1 Crear `DESTINO/server/utils/env.test.ts`:**
  ```ts
  import { describe, expect, it } from 'vitest'
  import { getAllowedOrigins } from './env'

  describe('getAllowedOrigins', () => {
    it('separa y limpia orígenes', () => {
      expect(getAllowedOrigins()).toEqual([])
    })
  })
  ```
- **5.3.2 Verificación:** `pnpm test`.

#### Cierre del día

- **5.4.1 Smoke:**
  ```powershell
  pnpm dev
  curl http://localhost:3000/health
  ```
- **5.4.2 Commits:** `CCXP-014` health, `CCXP-015` shutdown, `CCXP-016` test env.

---

### D6 — Jue 10 dic · Skeleton del workspace (excepción #4)

**Objetivo:** declarar `apps/*` y `packages/*` sin mover archivos todavía.

#### Paso 6.1 — `pnpm-workspace.yaml` (✅ 1 archivo / 2 líneas)

- **6.1.1 Explicación:** pnpm necesita saber dónde están los paquetes para resolver `workspace:*`.
- **6.1.2 Añadir arriba, conservando el resto:**
  ```yaml
  packages:
    - 'apps/*'
    - 'packages/*'

  ```
- **6.1.3 Verificación:** `pnpm list -r --depth -1` debe listar la raíz sin errores.

#### Paso 6.2 — scripts de la raíz (✅ 1 archivo / ~8 líneas adaptadas)

- **6.2.1 Explicación:** se preparan los scripts `-r`, pero `build` y `dev` **siguen apuntando a la
  app en la raíz** hasta el D8. Si se cambiaran ahora, `pnpm build` no encontraría paquetes.
- **6.2.2 Añadir a `scripts`:** `"test": "pnpm -r test"`, `"generate": "pnpm --filter @ccxp/web generate"`.
- **6.2.3 Verificación:** `pnpm test` (aún no hay tests en paquetes, debe terminar sin error).

#### Paso 6.3 — `packages/config` (⚠ excepción #4)

- **6.3.1 Explicación:** centraliza ESLint, Prettier y tsconfig. Se copia tal cual del fork y se
  ajustan solo los imports que apuntan a `@ccxp/config`.
- **6.3.2 Crear directorios:**
  ```powershell
  mkdir -p packages/config/eslint packages/config/tsconfig packages/config/prettier
  ```
- **6.3.3 Copiar desde ORIGEN (6 archivos, 2 commits de 3):**
  ```text
  packages/config/package.json
  packages/config/eslint/api.mjs
  packages/config/eslint/web.mjs
  packages/config/prettier.config.mjs
  packages/config/tsconfig/base.json
  packages/config/tsconfig/node.json
  ```
- **6.3.4 Verificación:** `pnpm install` resuelve `@ccxp/config` como `workspace:*`.

#### Paso 6.4 — Prettier centralizado (✅ 2 archivos / 10 líneas)

- **6.4.1 Explicación:** recién ahora existe `@ccxp/config/prettier`; hacerlo antes rompía Prettier.
- **6.4.2 Crear `DESTINO/prettier.config.mjs`:**
  ```js
  import config from '@ccxp/config/prettier'

  export default config
  ```
- **6.4.3 Borrar `DESTINO/.prettierrc`.**
- **6.4.4 Verificación:** `pnpm format:check` (puede pedir reformat; ejecutar `pnpm format` una sola vez).

#### Cierre del día

- **6.5.1 Checks:** `pnpm install`, `pnpm format:check`, `pnpm typecheck`, `pnpm lint`.
- **6.5.2 Commits:** `CCXP-017` workspace, `CCXP-018` scripts, `CCXP-019`/`020` config, `CCXP-021` prettier.

---

### D7 — Vie 11 dic · Contratos Zod

**Objetivo:** una sola fuente de tipos y validación para web y API.

#### Paso 7.1 — paquete (📦 1 archivo)

- **7.1.1 Copiar** `ORIGEN/packages/contracts/package.json` → `DESTINO/packages/contracts/package.json`.
- **7.1.2 Verificación:** `pnpm install`.

#### Paso 7.2 — esquemas (📦 4 archivos)

- **7.2.1 Explicación:** `contact.ts` refleja los 11 campos del formulario histórico; `ubigeo.ts`
  valida parámetros; `problem.ts` da la forma de error de `/api/v1`.
- **7.2.2 Copiar** `contact.ts`, `ubigeo.ts`, `problem.ts`, `index.ts` desde
  `ORIGEN/packages/contracts/src/`.
- **7.2.3 Verificación:**
  ```powershell
  pnpm --filter @ccxp/contracts typecheck
  ```

#### Paso 7.3 — tests (📦 3 archivos)

- **7.3.1 Copiar** `contact.test.ts`, `ubigeo.test.ts`, `problem.test.ts`.
- **7.3.2 Verificación:** `pnpm --filter @ccxp/contracts test` → 12 tests.

#### Cierre del día

- **7.4.1 Commits:** `CCXP-022` package, `CCXP-023` contact, `CCXP-024` ubigeo+problem, `CCXP-025` tests.

---

### D8 — Lun 14 dic · Mover el frontend a `apps/web`

> **Verificación real de estructura:** en `dev` no existen `servicios/index.vue`, `favicon.ico`,
> `app/layouts`, `app/plugins` ni `app/utils`. No inventar esos `git mv`.

**Objetivo:** convertir la app actual en un paquete del workspace sin cambiar rutas públicas.

#### Preparación

- **8.0.1 Comando:**
  ```powershell
  git switch dev
  git pull --ff-only
  git switch -c port/dia-08
  mkdir -p apps/web/app
  ```
- **8.0.2 Explicación:** `git mv` preserva el historial del archivo; `Move-Item` + `git add` lo
  rompe y hace imposible seguir el origen después.

#### Paso 8.1 — tanda A (8 renames, 0 líneas)

- **8.1.1 Comandos (ejecutar uno por uno; si uno falla, parar):**
  ```powershell
  git mv app/app.vue apps/web/app.vue
  git mv app/pages apps/web/app/pages
  git mv app/components apps/web/app/components
  git mv app/composables apps/web/app/composables
  git mv app/assets apps/web/app/assets
  git mv app/data apps/web/app/data
  git mv app/types apps/web/app/types
  git mv public apps/web/public
  ```
- **8.1.2 Esperado:** `git status` muestra 8 renames (`R`).
- **8.1.3 Verificación:**
  ```powershell
  git diff --cached --name-status | Select-String '^R'
  ```
- **8.1.4 Si falla:** algún destino ya existe; borrar el directorio vacío de destino y reintentar.
- **8.1.5 Commit:**
  ```text
  port(workspace): mover app y public a apps/web (parte 1) (CCXP-026)
  ```

#### Paso 8.2 — tanda B (7 renames, 0 líneas)

- **8.2.1 Comandos:**
  ```powershell
  git mv nuxt.config.ts apps/web/nuxt.config.ts
  git mv tsconfig.json apps/web/tsconfig.json
  git mv eslint.config.mjs apps/web/eslint.config.mjs
  git mv README.md apps/web/README.md
  ```
  (4 renames; los 3 restantes son `server/api/...` y se mueven en el D9. Si se quiere completar
  la tanda, se pueden incluir aquí los 3 archivos de `server/api/ubigeo`, pero conviene dejarlos
  para el D9 para no mezclar dominios.)
- **8.2.2 Adaptar `apps/web/nuxt.config.ts`:**
  ```diff
  -  compatibilityDate: '2024-04-03',
  +  compatibilityDate: '2026-11-20',
  ```
  `srcDir: 'app'` se conserva: ahora es relativo a `apps/web`.
- **8.2.3 Commit:**
  ```text
  port(workspace): mover configuracion a apps/web (CCXP-027)
  ```

#### Paso 8.3 — reactivar scripts (✅ 1 archivo / 3 líneas)

- **8.3.1 Explicación:** ahora sí existen paquetes; cambiar `build` a `-r` es seguro.
- **8.3.2 En root `package.json`:**
  ```diff
  -    "build": "nuxt build",
  -    "dev": "nuxt dev",
  +    "build": "pnpm -r build",
  +    "dev": "pnpm --filter @ccxp/web dev",
  ```
- **8.3.3 Verificación:**
  ```powershell
  pnpm build
  curl http://localhost:3000/
  ```
- **8.3.4 Commit:** `CCXP-028`.

---

### D9 — Mar 15 dic · Nace `apps/api`

**Objetivo:** servidor independiente con las mismas 4 rutas públicas.

#### Paso 9.1 — configuración de Nitro (📦 1 archivo / 6 líneas)

- **9.1.1 Copiar** `ORIGEN/apps/api/nitro.config.ts` → `DESTINO/apps/api/nitro.config.ts`.
- **9.1.2 Explicación:** fija `preset: 'node-server'`, igual que ya usa el fork; es lo que permite
  desplegar en VPS sin adaptar el runtime.

#### Paso 9.2 — `package.json` de la API (📦 1 archivo / 37 líneas)

- **9.2.1 Copiar** `ORIGEN/apps/api/package.json`.
- **9.2.2 Verificar** que `name` sea `@ccxp/api` y que las dependencias ya estén en el lockfile D4.
- **9.2.3 Comando:** `pnpm install`.

#### Paso 9.3 — mover handlers (📦 5 renames)

- **9.3.1 Comandos:**
  ```powershell
  mkdir -p apps/api/routes/api/ubigeo/provincias apps/api/routes/api/ubigeo/distritos/'[dep]'
  git mv server/api/contacto.post.ts apps/api/routes/api/contacto.post.ts
  git mv server/api/ubigeo/departamentos.ts apps/api/routes/api/ubigeo/departamentos.get.ts
  git mv 'server/api/ubigeo/provincias/[dep].ts' 'apps/api/routes/api/ubigeo/provincias/[dep].get.ts'
  git mv 'server/api/ubigeo/distritos/[dep]/[prov].ts' 'apps/api/routes/api/ubigeo/distritos/[dep]/[prov].get.ts'
  ```
- **9.3.2 Explicación:** el sufijo `.get.ts` es obligatorio: sin él, Nitro no asocia el método HTTP
  y las rutas dejan de responder como antes.
- **9.3.3 Verificación:**
  ```powershell
  pnpm --filter @ccxp/api build
  ```

#### Paso 9.4 — mover datos (📦 1 rename)

- **9.4.1 Comando:**
  ```powershell
  git mv apps/web/app/data/ubigeo-peru.json apps/api/src/modules/ubigeo/data/ubigeo-peru.json
  ```

#### Paso 9.5 — proxy SSR (✅ 1 archivo / 6 líneas)

- **9.5.1 Explicación:** el SSR resuelve `$fetch('/api/...')` contra su propio Nitro. Sin este
  `routeRules`, la web intentaría servir las rutas ella misma y daría 404.
- **9.5.2 Añadir a `apps/web/nuxt.config.ts`:**
  ```ts
    routeRules: {
      '/api/**': {
        proxy: `${process.env.NUXT_API_TARGET ?? 'http://localhost:3001'}/api/**`,
      },
    },
  ```
- **9.5.3 Verificación:** arrancar API en :3001 y web en :3000; hacer:
  ```powershell
  curl http://localhost:3000/api/ubigeo/departamentos
  ```

#### Cierre del día

- **9.6.1 Commits:** `CCXP-029` nitro config, `CCXP-030` package, `CCXP-031` routes,
  `CCXP-032` datos, `CCXP-033` proxy.

---

### D10 — Mié 16 dic · Caso de uso de contacto

**Objetivo:** separar HTTP, lógica y transporte de correo.

#### Preparación

- **10.0.1 Explicación:** la API ya tiene rutas y `package.json` (D9), pero todavía no tiene lógica.
  Hoy se crea el caso de uso de contacto sin tocar las rutas públicas.
- **10.0.2 Comando:**
  ```powershell
  git switch dev
  git pull --ff-only
  git switch -c port/dia-10
  mkdir -p apps/api/src/modules/contact
  ```
- **10.0.3 Esperado:** rama limpia y directorio `apps/api/src/modules/contact` creado.
- **10.0.4 Si falla:** si `switch -c` dice que la rama ya existe, usar `git switch port/dia-10`.

#### Paso 10.1 — frontera de correo (📦 2 archivos / 65 líneas)

- **10.1.1 Explicación:** `MailSender` es una interfaz; permite testear sin SMTP real y cambiar
  Nodemailer por otro proveedor sin tocar el servicio. `SmtpMailSender` ya lee `SmtpConfig` desde
  `env.ts` (compatible con `SMTP_*`, decidido en D3), así que no hay que renombrar nada.
- **10.1.2 Comando:**
  ```powershell
  Copy-Item 'F:\ccip\nuevProj\ccxp\apps\api\src\modules\contact\mail-sender.ts' 'apps\api\src\modules\contact\mail-sender.ts'
  Copy-Item 'F:\ccip\nuevProj\ccxp\apps\api\src\modules\contact\smtp-mail-sender.ts' 'apps\api\src\modules\contact\smtp-mail-sender.ts'
  ```
- **10.1.3 Esperado:** 2 archivos nuevos sin ninguna línea editada (`📦`).
- **10.1.4 Verificación:** `pnpm --filter @ccxp/api typecheck`.
- **10.1.5 Si falla:** el error más común es `Cannot find module 'nodemailer/lib/smtp-transport'`;
  significa que falta la dependencia en `apps/api/package.json` (se copió en el D9, verificar).

#### Paso 10.2 — servicio (📦 1 archivo / 79 líneas)

- **10.2.1 Explicación:** concentra validación, composición del correo y envío. Conserva el contrato
  histórico (`send` devuelve siempre HTTP 200 con `success:false` si falla) y añade `sendStrict`
  para que `/api/v1` pueda devolver 422/504/500 sin romper al frontend actual.
- **10.2.2 Comando:** copiar `ORIGEN/apps/api/src/modules/contact/contact.service.ts` al mismo
  destino. No editar: ya importa desde `@ccxp/contracts`.
- **10.2.3 Esperado:** `pnpm --filter @ccxp/api typecheck` resuelve `@ccxp/contracts` mediante
  `workspace:*` (paquete creado en D7).
- **10.2.4 Verificación:** `git grep -n "@ccxp/contracts" apps/api/src/modules/contact`.
- **10.2.5 Si falla:** si no resuelve, ejecutar `pnpm install` desde la raíz y revisar que
  `packages/contracts/package.json` tenga `"name": "@ccxp/contracts"`.

#### Paso 10.3 — plantilla (📦 1 archivo + 1 borrado)

- **10.3.1 Explicación:** la nueva plantilla usa `escapeHtml`, con lo que el escape del D3 queda
  centralizado en un solo lugar. La vieja `contactEmailTemplate.ts` (traída por `drodriguez-dev`)
  ya no se usa y dejaría dos plantillas compitiendo.
- **10.3.2 Comandos:**
  ```powershell
  Copy-Item 'F:\ccip\nuevProj\ccxp\apps\api\src\modules\contact\email-template.ts' 'apps\api\src\modules\contact\email-template.ts'
  git rm server/utils/contactEmailTemplate.ts
  ```
- **10.3.3 Esperado:** 1 archivo nuevo, 1 archivo borrado, 0 líneas adaptadas.
- **10.3.4 Verificación:** `git grep -n "contactEmailTemplate"` → sin resultados.
- **10.3.5 Si falla:** si `git rm` se queja de que el archivo ya no está, significa que D2 se
  resolvió de otra forma; continuar sin borrar.

#### Cierre del día

- **10.4.1 Checks:** `pnpm --filter @ccxp/api typecheck`, `pnpm test` (20 tests).
- **10.4.2 Commits:**
  ```text
  port(api): anadir frontera MailSender y SMTP (CCXP-034)
  port(api): anadir servicio de contacto (CCXP-035)
  port(api): unificar plantilla de correo (CCXP-036)
  ```
- **10.4.3 PR:** `Port CCXP · Día 10` → `dev`, sin excepciones.

---

### D11 — Jue 17 dic · Caso de uso de ubigeo

#### Preparación

- **11.0.1 Explicación:** el JSON de ubigeo ya fue movido a `apps/api/src/modules/ubigeo/data/` en
  el D9. Hoy se crea la lógica que lo consulta; las rutas siguen sirviendo lo mismo que en `dev`.
- **11.0.2 Comando:**
  ```powershell
  git switch dev
  git pull --ff-only
  git switch -c port/dia-11
  mkdir -p apps/api/src/modules/ubigeo
  ```
- **11.0.3 Si falla:** si el directorio ya existe por el D9, continuar (no recrear).

#### Paso 11.1 — tipos e interfaz (📦 2 archivos / 10 líneas)

- **11.1.1 Explicación:** `UbigeoData` tipa el JSON como `dep → prov → distritos:string[]` y
  `UbigeoRepository` es la frontera de acceso a datos. Así el servicio no sabe que el origen es JSON.
- **11.1.2 Comando:** copiar desde ORIGEN a `apps/api/src/modules/ubigeo/`:
  ```text
  apps/api/src/modules/ubigeo/ubigeo.types.ts        (4 líneas)
  apps/api/src/modules/ubigeo/ubigeo.repository.ts   (6 líneas)
  ```
- **11.1.3 Verificación:** `pnpm --filter @ccxp/api typecheck`.
- **11.1.4 Si falla:** `ubigeo.types.ts` reexporta desde `@ccxp/contracts`; si no resuelve, repetir
  el `pnpm install` del D10.

#### Paso 11.2 — repositorio y servicio (📦 2 archivos / 86 líneas)

- **11.2.1 Explicación:** `JsonUbigeoRepository` implementa la interfaz leyendo el JSON movido en D9.
  `UbigeoService` mantiene el contrato histórico (parámetros malos o inexistentes → `[]` con HTTP 200)
  y expone variantes `Strict` que luego usará `/api/v1`. `decodeParam` atrapa `URIError` en lugar
  de dejar que un `%` mal formado tumbe el servidor.
- **11.2.2 Comando:** copiar `json-ubigeo.repository.ts` (19 líneas) y `ubigeo.service.ts`
  (67 líneas) al mismo directorio.
- **11.2.3 Esperado:** 2 archivos nuevos, sin adaptaciones.
- **11.2.4 Verificación:** `pnpm --filter @ccxp/api typecheck`.
- **11.2.5 Si falla:** comprobar que el JSON esté en `apps/api/src/modules/ubigeo/data/`; el
  repositorio recibe el objeto por constructor, no lo importa directamente.

#### Paso 11.3 — controllers delgados (📦 2 archivos / 33 líneas)

- **11.3.1 Explicación:** separar la capa HTTP del caso de uso permite cambiar Nitro sin tocar la
  lógica. Cada handler solo lee parámetros y delega.
- **11.3.2 Comando:** copiar `controller.ts` de `contact` y de `ubigeo` a sus respectivas carpetas.
- **11.3.3 Esperado:** 2 archivos nuevos (`createContactControllers`, `createUbigeoControllers`).
- **11.3.4 Verificación:** los handlers de `apps/api/routes/api/**` todavía funcionan porque aún
  no se ha cambiado su contenido; el cableado al container se hace en D12.
- **11.3.5 Si falla:** no modificar las rutas hoy: el servicio aún no está inyectado.

#### Verificación manual

```powershell
pnpm --filter @ccxp/api dev
# en otra terminal
curl http://localhost:3001/api/ubigeo/provincias/Arequipa
```

Esperado: un array JSON de provincias, igual que en `dev`.

#### Cierre del día

- **11.4.1 Commits:**
  ```text
  port(api): anadir tipos y repositorio de ubigeo (CCXP-037)
  port(api): anadir servicio de ubigeo (CCXP-038)
  port(api): anadir controllers delgados (CCXP-039)
  ```

---

### D12 — Vie 18 dic · DI, tests y observabilidad

#### Preparación

- **12.0.1 Explicación:** hoy se conectan las piezas de D10 y D11. Hasta ahora las rutas siguen
  usando el handler antiguo; después de hoy usan el servicio inyectado, sin cambiar su contrato.
- **12.0.2 Comando:**
  ```powershell
  git switch dev
  git pull --ff-only
  git switch -c port/dia-12
  mkdir -p apps/api/src/config apps/api/plugins
  ```

#### Paso 12.1 — composition root (📦 2 archivos / 39 líneas)

- **12.1.1 Explicación:** es el *composition root*: el único lugar que conoce Nodemailer, el JSON y
  las credenciales. El resto del código recibe dependencias por constructor y no importa nada de
  infraestructura. Esto es lo que permite testear sin SMTP.
- **12.1.2 Comando:** copiar `ORIGEN/apps/api/src/container.ts` y `ORIGEN/apps/api/src/index.ts` a
  `DESTINO/apps/api/src/`.
- **12.1.3 Esperado:** `getSmtpConfig()` lee `SMTP_*` (D4); `ContactService` y `UbigeoService` se
  construyen aquí; `closeServices()` cierra el transporter.
- **12.1.4 Verificación:** `pnpm --filter @ccxp/api typecheck`.
- **12.1.5 Si falla:** si el contenedor importa `@ccxp/config`, verificar que D6 copió
  `packages/config` y que `pnpm install` resolvió el workspace.

#### Paso 12.2 — tests (📦 2 archivos / 97 líneas)

- **12.2.1 Explicación:** los tests usan un `MailSender` falso, así que no envían correos reales y
  son deterministas. Cubren el contrato histórico (`success:false` sin lanzar excepción).
- **12.2.2 Comando:** copiar `contact.service.test.ts` (70 líneas, 4 tests) y
  `ubigeo.service.test.ts` (27 líneas, 4 tests) a `apps/api/src/modules/{contact,ubigeo}/`.
- **12.2.3 Esperado:** 8 tests nuevos de API; con los 12 de contratos (D7) suman 20.
- **12.2.4 Verificación:** `pnpm test`.
- **12.2.5 Si falla:** si Vitest no encuentra los tests, revisar que `scripts.test` sea
  `vitest run` en `apps/api/package.json` (copiado en D9).
- **12.2.6 Nota:** los tests v1 (`contact.service.v1.test.ts` 77 líneas/4 tests y
  `ubigeo.v1.test.ts` 32 líneas/5 tests) se copian en D14 con sus rutas; total final 29.

#### Paso 12.3 — observabilidad (📦 1 archivo / 42 líneas + 2 renames)

- **12.3.1 Explicación:** `pino-http` genera un `x-request-id` por petición y centraliza errores.
  Mover `logger.ts` y `env.ts` a `apps/api/src/config/` evita que la API dependa de `server/` de la
  web. Los renames cuentan 0 líneas; solo se ajustan los imports relativos en el mismo commit.
- **12.3.2 Comando:** copiar `ORIGEN/apps/api/plugins/observability.ts` a `apps/api/plugins/` y luego:
  ```powershell
  git mv server/utils/logger.ts apps/api/src/config/logger.ts
  git mv server/utils/env.ts apps/api/src/config/env.ts
  ```
- **12.3.3 Esperado:** 1 archivo nuevo + 2 renames; `git diff --cached --name-status` muestra `R`.
- **12.3.4 Verificación:** `pnpm test` y `curl -I http://localhost:3001/` → aparece `x-request-id`.
- **12.3.5 Si falla:** `getAllowedOrigins` ahora se importa desde `./config/env`; ajustar el CORS
  movido en D4 si quedó apuntando a `../utils/env`.

#### Cierre del día

- **12.4.1 Verificación global:** `pnpm test` → 20 tests (12 contratos + 8 API). Los 9 tests v1
  se añaden en D14; el total final debe ser 29, idéntico al fork.
- **12.4.2 Commits:**
  ```text
  port(api): anadir composition root (CCXP-040)
  port(api): anadir tests de contacto y ubigeo (CCXP-041)
  port(api): anadir observabilidad y mover config (CCXP-042)
  ```

---

### D13 — Lun 21 dic · Deploy (excepción #5)

#### Preparación

- **13.0.1 Explicación:** hasta hoy todo funciona en local. Hoy se hace reproducible en VPS: dos
  imágenes (web :3000, API :3001) detrás de Nginx, con un solo dominio público.
- **13.0.2 Comando:**
  ```powershell
  git switch dev
  git pull --ff-only
  git switch -c port/dia-13
  mkdir -p deploy/nginx
  ```

#### Paso 13.1 — Dockerfiles (📦 2 commits / 1 archivo cada uno)

- **13.1.1 Explicación:** multi-stage para no copiar `node_modules` del host; usuario no root y
  `NODE_ENV=production`. Se commitean por separado para cumplir la regla de ≤8 archivos y porque
  son dos unidades de build independientes.
- **13.1.2 Comandos:**
  ```powershell
  Copy-Item 'F:\ccip\nuevProj\ccxp\apps\api\Dockerfile' 'apps\api\Dockerfile'
  Copy-Item 'F:\ccip\nuevProj\ccxp\apps\web\Dockerfile' 'apps\web\Dockerfile'
  ```
- **13.1.3 Esperado:** `apps/api/Dockerfile` (27 líneas) y `apps/web/Dockerfile` (33 líneas), sin editar.
- **13.1.4 Verificación:** `docker build -t ccxp-api ./apps/api` (opcional si Docker está disponible).
- **13.1.5 Si falla:** comprobar que `pnpm-lock.yaml` esté en la raíz; los Dockerfiles lo copian
  desde ahí antes de instalar con `--frozen-lockfile`.

#### Paso 13.2 — compose + Nginx (⚠ excepción #5, 2 archivos / 199 líneas adaptadas)

- **13.2.1 Explicación:** Compose define la topología (web, api, nginx) y Nginx enruta `/api` a la
  API. Son indivisibles: publicar solo uno dejaría el proxy apuntando a un servicio inexistente.
- **13.2.2 Comandos:**
  ```powershell
  Copy-Item 'F:\ccip\nuevProj\ccxp\deploy\docker-compose.yml' 'deploy\docker-compose.yml'
  Copy-Item 'F:\ccip\nuevProj\ccxp\deploy\nginx\ccip.conf' 'deploy\nginx\ccip.conf'
  ```
- **13.2.3 Adaptación:** buscar `tu-dominio.com`. Si el dominio ya fue confirmado por el equipo,
  reemplazarlo; si no, **dejar el placeholder** y anotar en el PR: "pendiente de dominio real".
  No inventar un dominio.
- **13.2.4 Esperado:** 2 archivos, 97 + 102 líneas.
- **13.2.5 Verificación:**
  ```powershell
  docker compose -f deploy/docker-compose.yml config --quiet
  ```
  Debe terminar sin errores (no hace falta que los contenedores estén corriendo).
- **13.2.6 Si falla:** error de variables sin definir → revisar `.env` del deploy contra
  `.env.example` (D3). Error de volumen → comprobar que las rutas `./apps/...` existen.
- **13.2.7 Justificación de la excepción:** partir Nginx y Compose en commits menores dejaría un
  estado intermedio donde `docker compose config` falla; no aporta revisabilidad.

#### Paso 13.3 — `.dockerignore` y runbook (📦 2 archivos / 138 líneas)

- **13.3.1 Explicación:** `.dockerignore` evita enviar `.git` y artefactos al daemon (el fork tiene
  ~35 MB en `demo/` y `experiment/`). El README explica cómo arrancar en producción.
- **13.3.2 Comando:** copiar `.dockerignore` y `deploy/README.md` desde ORIGEN.
- **13.3.3 Verificación:** `docker compose ... config --quiet` sigue pasando.

#### Cierre del día

- **13.4.1 Commits:**
  ```text
  port(deploy): anadir Dockerfile de API (CCXP-043)
  port(deploy): anadir Dockerfile de web (CCXP-044)
  port(deploy): anadir compose y Nginx (EXCEPCION) (CCXP-045)
  port(deploy): anadir dockerignore y runbook (CCXP-046)
  ```
- **13.4.2 PR:** incluir la excepción #5 y el estado del dominio (real o placeholder).

---

### D14 — Mar 22 dic · SEO, v1, muestra visual y cierre (excepción #6)

#### Preparación

- **14.0.1 Explicación:** último día. Se cierran SEO, la API versionada, una muestra del rediseño y
  la documentación. Solo el commit de documentación usa la excepción #6 (la última del presupuesto);
  el resto son copias literales (`📦`) o adaptaciones de 1–2 líneas.
- **14.0.2 Comando:**
  ```powershell
  git switch dev
  git pull --ff-only
  git switch -c port/dia-14
  ```

#### Paso 14.1 — SEO dinámico (📦 3 archivos / 69 líneas + 2 borrados)

- **14.1.1 Explicación:** los archivos estáticos de `public/` tenían la URL de Vercel quemada.
  Las rutas `.get.ts` leen `NUXT_PUBLIC_SITE_URL`, así que el mismo build sirve para cualquier dominio.
- **14.1.2 Comandos:**
  ```powershell
  Copy-Item 'F:\ccip\nuevProj\ccxp\apps\web\server\routes\sitemap.xml.get.ts' 'apps\web\server\routes\'
  Copy-Item 'F:\ccip\nuevProj\ccxp\apps\web\server\routes\robots.txt.get.ts' 'apps\web\server\routes\'
  Copy-Item 'F:\ccip\nuevProj\ccxp\apps\web\server\utils\site-url.ts' 'apps\web\server\utils\'
  git rm apps/web/public/sitemap.xml apps/web/public/robots.txt
  ```
- **14.1.3 Esperado:** 3 archivos nuevos + 2 borrados, 0 líneas adaptadas.
- **14.1.4 Verificación:**
  ```powershell
  curl http://localhost:3000/sitemap.xml
  curl http://localhost:3000/robots.txt
  ```
- **14.1.5 Si falla:** si `git rm` no encuentra los estáticos, están en la raíz `public/` (D8 los
  movió); ajustar la ruta.

#### Paso 14.2 — `/api/v1` (📦 8 archivos / ~207 líneas + 2 líneas adaptadas)

- **14.2.1 Explicación:** la API v1 usa `Problem+JSON` (400/404/422/429/504/500) en vez del
  contrato histórico (siempre 200). Así el frontend actual sigue funcionando mientras el nuevo
  puede distinguir errores. Se copian también sus tests para cerrar con 29.
- **14.2.2 Comandos:** copiar desde ORIGEN a las mismas rutas de DESTINO:
  ```text
  apps/api/routes/api/v1/contacto.post.ts
  apps/api/routes/api/v1/ubigeo/departamentos.get.ts
  apps/api/routes/api/v1/ubigeo/provincias/[dep].get.ts
  apps/api/routes/api/v1/ubigeo/distritos/[dep]/[prov].get.ts
  apps/api/src/shared/http-error.ts          (33 líneas)
  apps/api/src/modules/ubigeo/ubigeo.errors.ts (15 líneas)
  apps/api/src/modules/contact/contact.service.v1.test.ts (77 líneas / 4 tests)
  apps/api/src/modules/ubigeo/ubigeo.v1.test.ts            (32 líneas / 5 tests)
  ```
- **14.2.3 Adaptación:** registrar los controllers v1 en `apps/api/src/container.ts` (2 líneas).
  Es la única edición manual del paso; no consumen excepción.
- **14.2.4 Esperado:** `pnpm test` → 29 tests (12 contratos + 8 API del D12 + 9 v1).
- **14.2.5 Verificación:**
  ```powershell
  curl -i http://localhost:3001/api/v1/ubigeo/provincias/Arequipa
  ```
  Debe responder 200 con `content-type: application/json`. Un parámetro inválido responde 400 con
  `application/problem+json`.
- **14.2.6 Si falla:** si los handlers v1 aún llaman a `send` en vez de `sendStrict`, revisar el
  `container.ts` copiado en D12: las rutas v1 se inyectan desde ahí.

#### Paso 14.3 — muestra visual (📦 4 archivos / 101 líneas)

- **14.3.1 Explicación:** es una muestra verificable del rediseño aprobado (`experiment/`), sin
  importar sus 21 MB de artefactos QA. El resto queda para Fase 4 (§5).
- **14.3.2 Comandos:** copiar los archivos **que sí existen** en el fork:
  ```powershell
  Copy-Item 'F:\ccip\nuevProj\ccxp\experiment\app\components\base\BaseReveal.vue' 'apps\web\app\components\'
  Copy-Item 'F:\ccip\nuevProj\ccxp\experiment\app\components\ui\BrandLogo.vue' 'apps\web\app\components\'
  Copy-Item 'F:\ccip\nuevProj\ccxp\apps\web\app\styles\tokens.css' 'apps\web\app\assets\css\'
  Copy-Item 'F:\ccip\nuevProj\ccxp\apps\web\app\styles\tokens.scss' 'apps\web\app\assets\css\'
  ```
  > No existen `BaseButton.vue` ni `BaseInput.vue` en `experiment/`; usar `BaseReveal.vue` (22 líneas)
  > y `BrandLogo.vue` (37 líneas). Tokens: 23 y 19 líneas. Total 101 líneas en 4 archivos.
- **14.3.3 Esperado:** `pnpm build` sigue pasando; los componentes nuevos no se registran en ninguna
  página todavía (solo están disponibles para el siguiente sprint).
- **14.3.4 Verificación:** `pnpm --filter @ccxp/web typecheck`.
- **14.3.5 Si falla:** si `BrandLogo.vue` importa desde `@/components/ui/...`, ajustar el alias en
  `apps/web/nuxt.config.ts` (1 línea adaptada) o copiar también `ui/StatusDot.vue` (12 líneas).

#### Paso 14.4 — cierre (⚠ excepción #6, docs)

- **14.4.1 Explicación:** el README de `dev` describe un Nuxt simple; ya no es cierto. Debe explicar
  el workspace, los comandos y el deploy, o el equipo no podrá operar lo portado.
- **14.4.2 Acción:** reemplazar `README.md` de la raíz con: arquitectura (`apps/web`, `apps/api`,
  `packages/contracts`, `packages/config`), tabla de scripts (`dev`, `build`, `test`, `lint`,
  `format`), variables de entorno (`.env.example`) y enlace a `deploy/README.md`.
- **14.4.3 Smoke completo:**
  ```powershell
  curl http://localhost:3000/
  curl http://localhost:3000/proyectos
  curl http://localhost:3000/api/ubigeo/departamentos
  curl http://localhost:3000/api/v1/ubigeo/departamentos
  curl http://localhost:3000/health
  curl http://localhost:3000/sitemap.xml
  curl http://localhost:3000/robots.txt
  ```
  Las 7 URLs deben devolver 200.
- **14.4.4 Checks finales:**
  ```powershell
  pnpm format:check
  pnpm typecheck
  pnpm lint
  pnpm test
  pnpm build
  ```
- **14.4.5 Tag:**
  ```powershell
  git tag -a v1.0.0-port -m 'Entrega CCIP port desde fork'
  ```
- **14.4.6 Commits:**
  ```text
  port(seo): generar sitemap y robots desde la URL publica (CCXP-047)
  port(api): anadir API v1 semantica y sus tests (CCXP-048)
  port(ui): anadir muestra del diseno del fork (CCXP-049)
  docs(port): documentar arquitectura y operacion tras el traslado (EXCEPCION) (CCXP-050)
  ```

---

## 4. Registro diario

```markdown
### Día NN — 2026-12-NN

- PR: <url>
- Rama: port/dia-NN → dev
- Subpasos ejecutados: ...
- Commits:
  - CCXP-NNN `port(scope): ...` — N archivos / L líneas ✅|⚠|📦
- Origen: <hash>:<ruta>
- Excepciones acumuladas: N / 6
- Checks: format ☐ · typecheck ☐ · lint ☐ · test ☐ · build ☐
- Smoke: <urls con 200>
- Estado: Abierto / Aprobado / Mergeado
- Novedades / bloqueos: ...
```

---

## 5. Backlog — Fase 4

1. Rediseño completo de `experiment/app/**` (PlanetScene 746 L, Contact 487 L, SiteFooter 328 L…).
2. Unificar `experiment/server/api/**` con `apps/api` bajo un solo contrato v1.
3. Reemplazar `setTimeout(1100)` de `Contact.vue` por `POST /api/v1/contacto`.
4. Borrar la copia duplicada `demo/src` (idéntica a `experiment/src`).
5. Regenerar lockfiles por fase; no copiar `package-lock.json` (13.855 L).
6. Optimizar assets (video 11 MB, duplicados jpg/webp) solo con aprobación.
7. Probar `docker compose up -d` en VPS con dominio y SMTP reales.
8. Rotar la app password: sigue expuesta en el historial del primer commit del fork.

---

## 6. Decisiones cerradas y riesgos

**Cerradas:** documento en el fork · ≤15 líneas adaptadas con 6 excepciones · backend primero ·
merge sin squash · base `origin/dev` · integrar `drodriguez-dev` · variables `SMTP_*` · push confirmado.

**Riesgos vigilados:**

1. El rename `NUXT_SMTP_*` → `SMTP_*` cambia el `.env.example` del equipo: avisar en el PR D3.
2. No portar `prettier.config.mjs` hasta el D6: Prettier quedaría roto.
3. No cambiar `build`/`dev` a `--filter` hasta el D8: no habría paquetes que construir.
4. Si el equipo fusiona `drodriguez-dev` en `dev` antes del D2, omitir el merge del paso 2.3.
5. Las copias literales (`📦`) no consumen excepciones; las adaptaciones sí. No abusar de esta
   distinción: si se edita un archivo copiado, las líneas editadas se cuentan.
