# proyectos.md — Runbook de traslado CCXP → ccip-website (nivel de subpasos)

> **Documento de control.** ORIGEN: `C:\Users\dante\work\ccxp` (fork de referencia).
> DESTINO: `C:\Users\dante\work\ccip-website`. Ventana: 2 → 22 dic 2026 (14 días hábiles; 8 feriado).
> Estado: D1 cerrado en `port/dia-01`; D2 en curso en `port/dia-02`. Este archivo es la guía de
> ejecución y se corrige cuando la realidad lo contradice.

---

## 0. Cómo leer y usar este runbook

### 0.1 Glosario mínimo

| Término | Explicación |
| --- | --- |
| `ORIGEN` | `C:\Users\dante\work\ccxp` (nuestro fork; aquí está todo lo que queremos llevar). |
| `DESTINO` | `C:\Users\dante\work\ccip-website` (proyecto del otro equipo; aquí se aplica el port). |
| `port/dia-NN` | Rama del día NN. Se crea encadenada de `port/dia-NN-1`, no de `dev`. |
| `git mv` | Mueve/renombra un archivo **y lo registra en Git**. No equivale a `Move-Item` + `git add`. |
| `--ff-only` | Actualiza la rama solo si puede hacerlo sin merge; evita merge commits accidentales. |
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
5. **5 excepciones en total** (2 en S1, 1 en S2, 2 en S3). Cada PR con excepción lleva:
   ```text
   ⚠ EXCEPCIÓN: <motivo>. Archivos: <n>. Líneas adaptadas: <n>. Alternativa descartada: <por qué>.
   ```
6. Un PR por día. Las ramas se apilan (`port/dia-NN` sobre `port/dia-NN-1`) y el PR se abre
   contra `dev` solo cuando el día está cerrado; nunca se trabaja directo en `dev`.
   **Merge sin squash** para conservar los commits pequeños.
7. Después de abrir el PR, **no force-push**: los ajustes de review son commits nuevos.
8. Antes de pedir review: `typecheck`, `lint`, `test`, `build`. `pnpm format` y `pnpm format:check`
   solo se ejecutan en lunes (§0.7).
9. **Nada se descarta en silencio.** Lo que no se implemente en el día (desviación, observación
   menor, deuda de formato, verificación pendiente o decisión operativa) se registra en §7 como
   `DIF-NNN` y se implementa al cierre (D14 o Fase 4), salvo que sea bloqueante. Las observaciones
   externas que no estén en este runbook no se implementan en el día: se anotan en §7 para
   evaluarlas al cierre.

### 0.4 Plantillas

**Commit:**

```text
CCIP-NNN (tipo): <verbo> <qué en inglés>

Origen: <hash>:<ruta>
[⚠ EXCEPCIÓN: ...]
```

`tipo` ∈ `refactor` · `feat` · `fix` · `test` · `docs` · `chore` · `format`. Asunto en inglés,
imperativo, sin cuerpo salvo `Origen`/excepción. Sin `Co-authored-by`.

**PR:**

```text
Título: Port CCIP · Día NN
Base: dev ← port/dia-NN
Cuerpo:
- Ítems: ...
- Commits: CCIP-NNN, ...
- Excepciones usadas: N / 5
- Checks: ✅ typecheck / lint / test / build · format solo si es lunes (§0.7)
- Evidencia: <curl o captura>
```

### 0.5 Cómo contar las líneas (clave para no romper el acuerdo)

- **📦 Traslado literal:** copiar un archivo del fork **sin editar nada** = 1 archivo / 0 líneas.
  Se trata igual que un `git mv`: no se está escribiendo código, se está reproduciendo un archivo
  ya revisado y testeado en el fork.
- **✅ Adaptación:** cada línea que se escriba o cambie en DESTINO sí cuenta (imports, nombres de
  variables, dominios, constantes).
- **⚠ Excepción:** adaptación extensa que supera 15 líneas. Presupuesto cerrado: 5.

Las 5 excepciones reales del plan: **D3** (#1 config SMTP, #2 `env.ts` validado),
**D6** `packages/config` adaptado, **D13** compose+Nginx, **D14** docs finales.

**Numeración:** los IDs van de `CCIP-002` a `CCIP-049`, contiguos. `CCIP-006` a `CCIP-009`
pertenecen al D3; al mover la validación de entorno desde el D4, ambos días conservan el mismo
total de commits y ningún ID posterior se desplaza.
Un commit viejo (`919504c`) de la rama descartada `drodriguez` usó ese mismo ID; quedó fuera
del port y no se reutiliza para otra cosa.

### 0.6 Arranque y rollback de cada día

Las ramas se encadenan: cada día parte de la rama del día anterior.

```powershell
# Arranque (NN > 01)
git switch port/dia-(NN-1)
git switch -c port/dia-NN

# Día 01: parte de dev
git switch dev
git switch -c port/dia-01

# Deshacer antes de abrir PR
git switch port/dia-(NN-1)
git branch -D port/dia-NN

# Deshacer después de abrir PR
git revert <sha>
```

### 0.7 Calendario de formato (solo lunes)

`pnpm format` y `pnpm format:check` se ejecutan **únicamente en lunes**. Ningún otro día invoca
Prettier, ni siquiera en el cierre del día.

| Día | Fecha | Formato |
| --- | --- | --- |
| D1–D3 | mié 2 – vie 4 dic | no |
| D4 | lun 7 dic | no aplica: la config de Prettier cambia el D6 |
| D5–D7 | mié 9 – vie 11 dic | no |
| D8 | lun 14 dic | sí: `pnpm format` y después `pnpm format:check` |
| D9–D12 | mar 15 – vie 18 dic | no |
| D13 | lun 21 dic | sí: `pnpm format` y después `pnpm format:check` |
| D14 | mar 22 dic | no: el cierre no ejecuta Prettier |

Reglas:

1. El lunes se ejecuta `pnpm format` y después `pnpm format:check` hasta que pase.
2. El commit del reformateo usa el tipo `(format)` en el asunto y no consume excepción ni cuenta
   contra el límite de líneas (§0.5).
3. Si un archivo nuevo no pasa el check en un día no lunes, se corrige a mano o se espera al lunes
   siguiente; no se ejecuta `pnpm format`.
4. Un lunes sin cambios pendientes: `format:check` se ejecuta igual; `format` puede no producir
   commit.

---

## 1. Estado verificado (2026-11-30)

### 1.1 Mapa de referencias

| Ref | Repo | Estado | Uso |
| --- | --- | --- | --- |
| `main` = `dd28ab9` | DESTINO | 24 ene, npm, sin tooling | **No se usa**. |
| `dev` = `a365442` | DESTINO | 30 nov, pnpm + ESLint/Prettier | Origen de `port/dia-01`. |
| `port/dia-01` = `76df258` | DESTINO | CCIP-002 + CCIP-003 | Base de `port/dia-02`. |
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
validación de entorno, escapeo de HTML con `escape-html` (npm), `/health`, `pino`, Zod, `/api/v1`, SEO dinámico.

---

## 2. Mapa origen → destino

> Las filas que dicen "copiar" se contabilizan como `📦` según §0.5, aunque en la columna "Tipo" diga `⚠`.

| # | ORIGEN | DESTINO | Acción | Tipo |
| --- | --- | --- | --- | --- |
| 1 | `.gitattributes` | `.gitattributes` | copiar | ✅ |
| 2 | `.vscode/launch.json` | idem | cambiar `8080`→`3000` | ✅ |
| 3 | `.prettierignore` | idem | reemplazar | ✅ |
| 4 | `escape-html` (npm) | `package.json` + `pnpm-lock.yaml` | instalar | ✅ |
| 5 | `server/api/contacto.post.ts` | idem | usar `escapeHtml` | ✅ |
| 6 | `apps/web/app/utils/logger.ts` | `server/utils/logger.ts` | copiar | 📦 |
| 7 | `apps/api/src/config/env.ts` | `server/utils/env.ts` | adaptar (sin `MAIL_FROM`/CORS) + validar al arranque | ⚠ #2 (D3) |
| 8 | `apps/api/routes/health.ts` | `server/api/health.ts` | copiar + 1 import | ✅ |
| 9 | `apps/api/src/config/version.ts` | `server/utils/version.ts` | copiar | 📦 |
| 10 | `pnpm-workspace.yaml` | idem | añadir `packages:` | ✅ |
| 11 | `package.json` root | idem | scripts | ✅ |
| 12 | `packages/config/**` (6 archivos) | idem | copiar en 2 commits | ⚠ #3 (D6) |
| 13 | `packages/contracts/src/*` (8 archivos) | idem | copiar en 4 commits | 📦 |
| 14 | `app/**`, `public/**`, configs | `apps/web/**` | `git mv` en 2 tandas | 📦 |
| 15 | `server/api/**` | `apps/api/routes/api/**` | `git mv` | 📦 |
| 16 | `app/data/ubigeo-peru.json` | `apps/api/src/modules/ubigeo/data/` | `git mv` | 📦 |
| 17 | módulos `contact` / `ubigeo` | `apps/api/src/modules/**` | copiar | 📦 |
| 18 | `apps/api/routes/api/**` (fork) | idem | re-export desde container | ✅ |
| 19 | `container.ts`, `observability.ts`, tests | `apps/api/src/**`, `plugins/**` | copiar | 📦 |
| 20 | Dockerfiles, `deploy/**` | idem | copiar | ⚠ #4 (D13) |
| 21 | sitemap/robots, `/api/v1` | `apps/web/server`, `apps/api/routes` | copiar | 📦 |
| 22 | `BaseReveal`, `BrandLogo`, `tokens.css`, `tokens.scss` | `apps/web/app/**` | copiar (muestra visual) | 📦 |
| 23 | README final + tag | DESTINO | adaptar | ⚠ #5 (D14) |

---

## 3. Instrucciones día por día

### D1 — Mié 2 dic · Cimientos (sin excepciones)

**Objetivo:** normalizar saltos de línea y arreglar la depuración. No tocar dependencias ni código.

#### Preparación

- **1.0.1 Explicación:** el D1 es la única excepción: parte de `dev` actualizado. Del D2 en adelante
  cada día parte de la rama del día anterior (§0.6).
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

- **1.3.1 Checks:** sin Prettier: D1 es miércoles y el formato se ejecuta solo en lunes (§0.7).
  El primer gate de formato será el D8.
- **1.3.2 Commits:**
  ```text
  CCIP-002 (refactor): add gitattributes with lf
  CCIP-003 (refactor): fix debug port to 3000
  ```
- **1.3.3 PR:** `Port CCIP · Día 01` → `dev`, sin excepciones.
- **1.3.4 Registro:** copiar la plantilla de §4 con fecha 2026-12-02.

---

### D2 — Jue 3 dic · Tipado y base de formato (sin excepciones)

**Objetivo:** que `typecheck` pase y dejar `.prettierignore` listo para el workspace futuro.

#### Preparación

- **2.0.1 Preparación:** la rama del día parte de `port/dia-01`, no de `dev`:
  ```powershell
  git switch port/dia-01
  git switch -c port/dia-02
  ```
- **2.0.2 Explicación:** no se integra ninguna rama externa. El SMTP que traía la rama del equipo se
  rehace en D3 con la convención `SMTP_*`; así el historial queda lineal, rama por día.

#### Paso 2.1 — `.prettierignore` (✅ 1 archivo / 7 líneas)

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
  ```
- **2.1.3 Esperado:** `git diff --numstat` da `6 6`: los 6 patrones que no son lockfile ganan `**/`;
  `pnpm-lock.yaml` queda intacto. No se añaden `demo` ni `experiment`.
- **2.1.4 Verificación:** `git diff --numstat -- .prettierignore` debe mostrar solo ese archivo.
  El efecto real se comprueba el lunes D8 con `pnpm format:check` (§0.7).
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

#### Cierre del día

- **2.3.1 Checks:** `pnpm typecheck`, `pnpm lint`. Sin Prettier: D2 es jueves (§0.7).
- **2.3.2 Commits:**
  ```text
  CCIP-004 (refactor): expand prettierignore for future workspaces
  CCIP-005 (refactor): type ubigeo handlers without any
  ```
- **2.3.3 PR:** `Port CCIP · Día 02`, sin excepciones.
- **2.3.4 Registro:** copiar la plantilla de §4 con fecha 2026-12-03.

---

### D3 — Vie 4 dic · Configuración SMTP, entorno validado, escape y logger (excepciones #1 y #2)

**Objetivo:** unificar la convención acordada `SMTP_*`, validar el entorno al arrancar y cerrar la inyección HTML del correo.

#### Paso 3.1 — configuración SMTP en entorno (⚠ excepción #1)

- **3.1.1 Explicación:** el handler actual lee `app/data/contact-config.json`, con credenciales dentro
  del repo y sin validación. Se sustituye por `.env`. Se usa la convención
  `SMTP_*` del fork para que D9/D10 no tengan que renombrar nada. En 3.1 se cablea con
  `runtimeConfig`; en 3.4 se reemplaza por `env.ts` validado.
- **3.1.2 Crear `DESTINO/.env.example`:**
  ```text
  NODE_ENV=
  SMTP_PORT=465
  SMTP_HOST=smtp.gmail.com
  SMTP_SECURE=true
  SMTP_USER=
  SMTP_PASSWORD=
  MAIL_TO=
  LOG_LEVEL=info
  ```
- **3.1.3 `DESTINO/nuxt.config.ts`:** añadir al objeto de configuración:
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
  `!== 'false'` es deliberado: `SMTP_SECURE=true` debe dar `true`. Este bloque se elimina en 3.4
  cuando entra `env.ts`.
- **3.1.4 `DESTINO/server/api/contacto.post.ts`:** reemplazar `contactConfig` por `useRuntimeConfig()`;
  el remitente pasa a ser `smtp.user`. Borrar
  `app/data/contact-config.json` y `app/types/contact-config.types.ts`. En 3.4 el handler pasa a
  `getSmtpConfig()`.
- **3.1.5 Verificación:**
  ```powershell
  Test-Path app/data/contact-config.json   # False
  git grep -n NUXT_SMTP_                   # sin resultados
  git check-ignore .env                    # debe imprimir .env
  ```
- **3.1.6 Justificación de la excepción:** son 5 archivos y ~40 líneas entre config, handler y
  borrados; partirla dejaría el formulario roto entre commits.
- **3.1.7 Aviso:** el `.env` local debe recrearse desde `.env.example` con la contraseña **rotada**;
  la anterior quedó expuesta y no se commitea nunca.

#### Paso 3.2 — escape HTML con librería (✅ 3 archivos / ~10 líneas adaptadas)

- **3.2.1 Explicación:** el handler interpola `body.*` directamente en el HTML. Un `<script>` en el
  mensaje llega al correo. El dueño del repositorio pidió no portar un util propio: se usa la
  librería `escape-html` (la misma que usa Express), que escapa `& < > " '`.
- **3.2.2 Instalar dependencias:**
  ```powershell
  pnpm add escape-html@1.0.3
  pnpm add -D @types/escape-html@1.0.4
  ```
  `package.json` y `pnpm-lock.yaml` entran en el mismo commit: la dependencia existe solo para este
  fix y no se parte en un commit `(chore)` aparte.
- **3.2.3 Editar `DESTINO/server/api/contacto.post.ts`:**
  ```diff
  +import escapeHtml from 'escape-html'
  ...
  -      <p><b>Tipo:</b> ${body.tipo}</p>
  -      <p><b>Nombre:</b> ${body.nombres} ${body.apellidos}</p>
  -      <p><b>DNI:</b> ${body.dni}</p>
  -      <p><b>Empresa:</b> ${body.empresa || '-'}</p>
  -      <p><b>Teléfono:</b> ${body.telefono}</p>
  -      <p><b>Email:</b> ${body.email}</p>
  -      <p>${body.departamento} / ${body.provincia} / ${body.distrito}</p>
  -      <p>${body.mensaje}</p>
  +      <p><b>Tipo:</b> ${escapeHtml(body.tipo)}</p>
  +      <p><b>Nombre:</b> ${escapeHtml(body.nombres)} ${escapeHtml(body.apellidos)}</p>
  +      <p><b>DNI:</b> ${escapeHtml(body.dni)}</p>
  +      <p><b>Empresa:</b> ${escapeHtml(body.empresa || '-')}</p>
  +      <p><b>Teléfono:</b> ${escapeHtml(body.telefono)}</p>
  +      <p><b>Email:</b> ${escapeHtml(body.email)}</p>
  +      <p>${escapeHtml(body.departamento)} / ${escapeHtml(body.provincia)} / ${escapeHtml(body.distrito)}</p>
  +      <p>${escapeHtml(body.mensaje).replace(/\r?\n/g, '<br />')}</p>
  ```
  Sin archivo propio en `server/utils/`: la librería se importa directo.
- **3.2.4 Esperado:** el correo sigue viéndose igual; los caracteres peligrosos salen como entidades.
- **3.2.5 Verificación:**
  ```powershell
  git grep -n "from 'escape-html'" server/api/contacto.post.ts
  ```
  Enviar un payload de prueba con `mensaje: "<script>alert(1)</script>"` y revisar el HTML generado
  (o el test del D10).
- **3.2.6 Si falla:** si TypeScript no resuelve el default import, comprobar que
  `@types/escape-html` esté en `devDependencies`; `esModuleInterop` ya es `true` en
  `.nuxt/tsconfig.*`. `empresa` puede llegar `undefined` y el `|| '-'` ya lo cubre.

#### Paso 3.3 — logger (📦 1 archivo / 10 líneas)

- **3.3.1 Explicación:** centraliza el formato de logs antes de meter `pino` en el D4.
- **3.3.2 Copiar** `ORIGEN/apps/web/app/utils/logger.ts` → `DESTINO/server/utils/logger.ts`.
- **3.3.3 Verificación:** `pnpm lint` (no debe haber `console.error` nuevo).

#### Paso 3.4 — entorno validado al arranque (⚠ excepción #2)

- **3.4.1 Explicación:** `runtimeConfig` de 3.1 lee `process.env` sin validar tipos. `env.ts` del
  fork usa `@t3-oss/env-core` + Zod para validar puerto, booleano, `NODE_ENV` y `LOG_LEVEL` al
  importar el módulo. Un plugin de Nitro lo importa al arrancar para que la validación ocurra antes
  de la primera petición. Los valores SMTP pueden seguir vacíos: el handler conserva el contrato
  `{ success: false }` cuando faltan credenciales.
- **3.4.2 Instalar dependencias** (runtime, no `devDependencies`):
  ```powershell
  pnpm add @t3-oss/env-core@0.13.11 zod@4.6.7
  ```
- **3.4.3 Copiar** `ORIGEN/apps/api/src/config/env.ts` → `DESTINO/server/utils/env.ts`
  y quitar `MAIL_FROM`, `CORS_ORIGINS` y `getAllowedOrigins()` (53 líneas). El resto queda igual
  al fork; `from` se resuelve con `SMTP_USER`.
- **3.4.4 Crear `DESTINO/server/plugins/env.ts`:**
  ```ts
  import { env } from '../utils/env'

  // Importar env en un plugin de Nitro fuerza la validación al arrancar el servidor.
  export default defineNitroPlugin(() => {
    void env
  })
  ```
- **3.4.5 Editar `DESTINO/server/api/contacto.post.ts`:** sustituir `useRuntimeConfig()` por
  `getSmtpConfig()`; usar `smtp.password`, `smtp.from` y `smtp.mail_to`; el guard pasa a
  `!smtp.host || !smtp.user || !smtp.password || !smtp.mail_to`. `smtp.from` equivale a `SMTP_USER`
  porque `MAIL_FROM` se eliminó.
- **3.4.6 Quitar de `DESTINO/nuxt.config.ts`** el bloque `runtimeConfig.smtp` y `runtimeConfig.mailTo`.
  `env.ts` pasa a ser la única fuente de configuración del servidor. En el `.env` local, renombrar
  `NUXT_SMTP_*` → `SMTP_*` y `NUXT_MAIL_TO` → `MAIL_TO`: `runtimeConfig` ya no las mapea.
- **3.4.7 Verificación:**
  ```powershell
  pnpm typecheck
  pnpm build
  git grep -n "useRuntimeConfig\|runtimeConfig" -- server nuxt.config.ts   # sin resultados
  ```
  Arrancar con `SMTP_PORT=abc` debe fallar al inicio con `Invalid environment variables` y el
  detalle de Zod (`path: ['SMTP_PORT']`); con valores válidos debe arrancar normal (verificado con
  Nuxt 4.6.4 / Nitro 2.13.6: arranca y `/api/ubigeo/departamentos` responde 200).
- **3.4.8 Si falla:** si Nuxt no reconoce `defineNitroPlugin`, importarlo desde
  `nitropack/runtime`. Si el build falla por `NODE_ENV`, revisar que `.env` no tenga un valor fuera
  de `development`, `production` o `test`.
- **3.4.9 Justificación de la excepción #2:** el commit toca 7 archivos y ~30 líneas entre
  `package.json`, `.env.example`, el handler, `nuxt.config.ts`, `env.ts` (adaptado, sin
  `MAIL_FROM`/CORS) y el plugin. Alternativa descartada: dejar `runtimeConfig` sin validar permite arrancar con
  `SMTP_PORT=abc` y fallar recién en el primer envío.

#### Cierre del día

- **3.5.1 Checks:** `pnpm typecheck`, `pnpm build`, `pnpm lint`. Sin Prettier: D3 es viernes (§0.7).
- **3.5.2 Commits:**
  ```text
  CCIP-006 (refactor): move SMTP config to env variables
  CCIP-007 (fix): escape HTML with escape-html library
  CCIP-008 (refactor): add centralized logger
  CCIP-009 (feat): validate env at startup
  ```
- **3.5.3 Excepciones:** 2 / 5 usadas en este día (#1 SMTP y #2 entorno validado).

---

### D4 — Lun 7 dic · Dependencias de logging y tests (sin excepción)

**Objetivo:** preparar `pino`, `pino-http` y Vitest. La validación de entorno ya se cerró en D3.

#### Paso 4.1 — dependencias de logging (✅ 1 archivo / 3 líneas)

- **4.1.1 Explicación:** `pino` y `pino-http` dan logs JSON con request-id. Vitest entra aparte
  como herramienta de desarrollo.
- **4.1.2 Editar `DESTINO/package.json`, bloque `dependencies`:**
  ```json
  "pino": "10.4.0",
  "pino-http": "11.0.0"
  ```

#### Paso 4.2 — test runner (✅ 1 archivo / 3 líneas)

- **4.2.1 Explicación:** Vitest ejecuta los tests que hoy no existen en DESTINO.
- **4.2.2 Editar `DESTINO/package.json`:**
  ```json
  "devDependencies": {
    "vitest": "5.1.2"
  }
  ```
  (Y en `scripts`: `"test": "vitest run"`.)

#### Paso 4.3 — lockfile (⚠ generado)

- **4.3.1 Comando:**
  ```powershell
  pnpm install
  ```
- **4.3.2 Esperado:** `pnpm-lock.yaml` cambia. Se commitea aparte.
- **4.3.3 Verificación:** `pnpm --version` debe devolver **12.15.0**, el fijado en el `packageManager` de DESTINO (no el 12.23.0 del fork). Si devuelve otro valor, no ejecutar `pnpm install` hasta corregirlo.

#### Cierre del día

- **4.4.1 Checks:** `pnpm typecheck`, `pnpm build`.
- **4.4.2 Nota de formato:** D4 es lunes, pero no se ejecuta Prettier: `.prettierrc` todavía usa
  `tabWidth: 4` y la config centralizada (`tabWidth: 2`) llega el D6. El primer formateo real es
  el D8 (§0.7).
- **4.4.3 Commits:**
  ```text
  CCIP-010 (chore): add logging dependencies
  CCIP-011 (chore): add test runner
  CCIP-012 (chore): regenerate lockfile
  ```

---

### D5 — Mié 9 dic · Health, shutdown y primer test

**Objetivo:** darle a Compose/PM2 una señal de vida y cerrar recursos limpio.

#### Preparación

- **5.0.1 Comando:**
  ```powershell
  git switch port/dia-04
  git switch -c port/dia-05
  ```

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
  import { getSmtpConfig } from './env'

  describe('getSmtpConfig', () => {
    it('normaliza puerto, secure y remitente', () => {
      const config = getSmtpConfig()
      expect(typeof config.port).toBe('number')
      expect(typeof config.secure).toBe('boolean')
      expect(config.from).toBe(config.user)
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
- **5.4.2 Commits:** `CCIP-013` health, `CCIP-014` shutdown, `CCIP-015` test env.

---

### D6 — Jue 10 dic · Skeleton del workspace (excepción #3)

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

#### Paso 6.3 — `packages/config` (⚠ excepción #3)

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
- **6.4.4 Verificación:** `pnpm lint`. No se ejecuta Prettier: la config recién cambió y el
  reformateo va al lunes D8 (§0.7).

#### Cierre del día

- **6.5.1 Checks:** `pnpm install`, `pnpm typecheck`, `pnpm lint`. Sin Prettier: D6 es jueves (§0.7).
- **6.5.2 Commits:** `CCIP-016` workspace, `CCIP-017` scripts, `CCIP-018`/`019` config, `CCIP-020` prettier.

---

### D7 — Vie 11 dic · Contratos Zod

**Objetivo:** una sola fuente de tipos y validación para web y API.

#### Preparación

- **7.0.1 Comando:**
  ```powershell
  git switch port/dia-06
  git switch -c port/dia-07
  ```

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

- **7.4.1 Commits:** `CCIP-021` package, `CCIP-022` contact, `CCIP-023` ubigeo+problem, `CCIP-024` tests.

---

### D8 — Lun 14 dic · Mover el frontend a `apps/web`

> **Verificación real de estructura:** en `dev` no existen `servicios/index.vue`, `favicon.ico`,
> `app/layouts`, `app/plugins` ni `app/utils`. No inventar esos `git mv`.

**Objetivo:** convertir la app actual en un paquete del workspace sin cambiar rutas públicas.

#### Preparación

- **8.0.1 Comando:**
  ```powershell
  git switch port/dia-07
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
  CCIP-025 (refactor): move app and public to apps/web (part 1)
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
- **8.2.3 Crear `DESTINO/apps/web/package.json`:**
  ```json
  {
    "name": "@ccxp/web",
    "private": true,
    "type": "module",
    "scripts": {
      "dev": "nuxt dev",
      "build": "nuxt build",
      "preview": "nuxt preview",
      "postinstall": "nuxt prepare",
      "typecheck": "nuxt typecheck",
      "lint": "eslint ."
    }
  }
  ```
  Sin `dependencies` todavía: las del root resuelven por el `node_modules` superior. Copiar el
  `package.json` literal del fork (Nuxt 4.7.0, `@ccxp/contracts`, `sass`, Tailwind) se hace en D14
  si se decide alinear versiones; hacerlo hoy rompe el lockfile y el alcance del día.
- **8.2.4 Commit:**
  ```text
  CCIP-026 (refactor): move config to apps/web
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
- **8.3.4 Commit:** `CCIP-027`.

#### Cierre del día

- **8.4.1 Checks de formato (lunes, §0.7):**
  ```powershell
  pnpm format
  pnpm format:check
  ```
  Esperado: el primero reescribe el código a `tabWidth: 2`; el segundo termina sin avisos.
- **8.4.2 Commit del reformateo:**
  ```text
  <ID> (format): apply formatting with centralized config
  ```
  Al ser un commit generado no consume excepción y no cuenta contra el límite de líneas (§0.5).
- **8.4.3 Checks del día:** `pnpm typecheck`, `pnpm lint`, `pnpm build`.

---

### D9 — Mar 15 dic · Nace `apps/api`

**Objetivo:** servidor independiente con las mismas 4 rutas públicas.

#### Preparación

- **9.0.1 Comando:**
  ```powershell
  git switch port/dia-08
  git switch -c port/dia-09
  ```

#### Paso 9.1 — configuración de Nitro (📦 1 archivo / 6 líneas)

- **9.1.1 Copiar** `ORIGEN/apps/api/nitro.config.ts` → `DESTINO/apps/api/nitro.config.ts`.
- **9.1.2 Explicación:** fija `preset: 'node-server'`, igual que ya usa el fork; es lo que permite
  desplegar en VPS sin adaptar el runtime.

#### Paso 9.2 — `package.json` de la API (📦 1 archivo / 37 líneas)

- **9.2.1 Copiar** `ORIGEN/apps/api/package.json`.
- **9.2.2 Verificar** que `name` sea `@ccxp/api` y que las dependencias ya estén en el lockfile D3/D4.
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

- **9.6.1 Commits:** `CCIP-028` nitro config, `CCIP-029` package, `CCIP-030` routes,
  `CCIP-031` datos, `CCIP-032` proxy.

---

### D10 — Mié 16 dic · Caso de uso de contacto

**Objetivo:** separar HTTP, lógica y transporte de correo.

#### Preparación

- **10.0.1 Explicación:** la API ya tiene rutas y `package.json` (D9), pero todavía no tiene lógica.
  Hoy se crea el caso de uso de contacto sin tocar las rutas públicas.
- **10.0.2 Comando:**
  ```powershell
  git switch port/dia-09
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
  Copy-Item 'C:\Users\dante\work\ccxp\apps\api\src\modules\contact\mail-sender.ts' 'apps\api\src\modules\contact\mail-sender.ts'
  Copy-Item 'C:\Users\dante\work\ccxp\apps\api\src\modules\contact\smtp-mail-sender.ts' 'apps\api\src\modules\contact\smtp-mail-sender.ts'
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

#### Paso 10.3 — plantilla (📦 1 archivo / 1 import adaptado)

- **10.3.1 Explicación:** la plantilla del fork usa `escapeHtml` y sustituye al HTML inline que hoy
  vive en la ruta de contacto. Se copia ahora; la ruta antigua se reemplaza en D12 cuando las rutas
  se cableen al container, y el HTML inline desaparece con ella. El fork importa un
  `shared/escape-html.ts` que ya no existe: desde D3 se usa la librería `escape-html`.
- **10.3.2 Comando:**
  ```powershell
  Copy-Item 'C:\Users\dante\work\ccxp\apps\api\src\modules\contact\email-template.ts' 'apps\api\src\modules\contact\email-template.ts'
  ```
  Y en el archivo copiado, adaptar 1 import:
  ```diff
  -import { escapeHtml } from '../../shared/escape-html'
  +import escapeHtml from 'escape-html'
  ```
- **10.3.3 Esperado:** 1 archivo nuevo, 1 línea adaptada.
- **10.3.4 Verificación:** `git grep -n "from 'escape-html'" apps/api/src/modules/contact`.
- **10.3.5 Si falla:** la dependencia se instaló en D3; revisar que `escape-html` siga en el
  `package.json` que corresponda al workspace.

#### Cierre del día

- **10.4.1 Checks:** `pnpm --filter @ccxp/api typecheck`, `pnpm test` (20 tests).
- **10.4.2 Commits:**
  ```text
  CCIP-033 (feat): add MailSender boundary and SMTP
  CCIP-034 (feat): add contact service
  CCIP-035 (refactor): unify email template
  ```
- **10.4.3 PR:** `Port CCIP · Día 10` → `dev`, sin excepciones.

---

### D11 — Jue 17 dic · Caso de uso de ubigeo

#### Preparación

- **11.0.1 Explicación:** el JSON de ubigeo ya fue movido a `apps/api/src/modules/ubigeo/data/` en
  el D9. Hoy se crea la lógica que lo consulta; las rutas siguen sirviendo lo mismo que en `dev`.
- **11.0.2 Comando:**
  ```powershell
  git switch port/dia-10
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
  CCIP-036 (feat): add ubigeo types and repository
  CCIP-037 (feat): add ubigeo service
  CCIP-038 (refactor): add thin controllers
  ```

---

### D12 — Vie 18 dic · DI, tests y observabilidad

#### Preparación

- **12.0.1 Explicación:** hoy se conectan las piezas de D10 y D11. Hasta ahora las rutas siguen
  usando el handler antiguo; después de hoy usan el servicio inyectado, sin cambiar su contrato.
- **12.0.2 Comando:**
  ```powershell
  git switch port/dia-11
  git switch -c port/dia-12
  mkdir -p apps/api/src/config apps/api/plugins
  ```

#### Paso 12.1 — composition root (📦 2 archivos / 39 líneas)

- **12.1.1 Explicación:** es el *composition root*: el único lugar que conoce Nodemailer, el JSON y
  las credenciales. El resto del código recibe dependencias por constructor y no importa nada de
  infraestructura. Esto es lo que permite testear sin SMTP.
- **12.1.2 Comando:** copiar `ORIGEN/apps/api/src/container.ts` y `ORIGEN/apps/api/src/index.ts` a
  `DESTINO/apps/api/src/`.
- **12.1.3 Esperado:** `getSmtpConfig()` lee `SMTP_*` (D3); `ContactService` y `UbigeoService` se
  construyen aquí; `closeServices()` cierra el transporter. El `container.ts` del fork usa
  `to: smtpConfig.to`; en DESTINO el campo se llama `mail_to`, así que adaptar esa línea
  (`to: smtpConfig.mail_to`).
- **12.1.4 Verificación:** `pnpm --filter @ccxp/api typecheck`.
- **12.1.5 Si falla:** si el contenedor importa `@ccxp/config`, verificar que D6 copió
  `packages/config` y que `pnpm install` resolvió el workspace.

#### Paso 12.2 — cablear rutas al container (✅ 4 archivos / ~10 líneas)

- **12.2.1 Explicación:** el D9 movió los handlers **tal cual**, así que siguen ejecutando la lógica
  antigua. Se reemplaza su contenido por el re-export del fork, que delega en el controller
  inyectado. Sin este paso el container nunca se usa y los servicios de D10/D11 quedan muertos.
- **12.2.2 Contenido exacto de las 4 rutas:**
  ```ts
  // apps/api/routes/api/contacto.post.ts
  export { contactController as default } from '../../src/container'

  // apps/api/routes/api/ubigeo/departamentos.get.ts
  import { ubigeoControllers } from '../../../src/container'
  export default ubigeoControllers.getDepartamentos

  // apps/api/routes/api/ubigeo/provincias/[dep].get.ts
  import { ubigeoControllers } from '../../../../src/container'
  export default ubigeoControllers.getProvincias

  // apps/api/routes/api/ubigeo/distritos/[dep]/[prov].get.ts
  import { ubigeoControllers } from '../../../../../src/container'
  export default ubigeoControllers.getDistritos
  ```
- **12.2.3 Esperado:** mismas respuestas que en `dev`, pero a través del servicio.
- **12.2.4 Verificación:**
  ```powershell
  git grep -n "contact-config" apps/api/routes   # sin resultados
  pnpm --filter @ccxp/api typecheck
  ```
- **12.2.5 Si falla:** contar los `../` desde el archivo de ruta hasta `apps/api/src`; el error típico
  es un salto de menos.
- **12.2.6 Commit:** entra con CCIP-039 junto al composition root: uno sin el otro no funciona.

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
- **12.3.5 Si falla:** revisar que `getSmtpConfig` se importe desde `./config/env` después de los
  renames.

#### Cierre del día

- **12.4.1 Verificación global:** `pnpm test` → 20 tests (12 contratos + 8 API). Los 9 tests v1
  se añaden en D14; el total final debe ser 29, idéntico al fork.
- **12.4.2 Commits:**
  ```text
  CCIP-039 (feat): add composition root and wire routes
  CCIP-040 (test): add contact and ubigeo service tests
  CCIP-041 (feat): add observability and move config
  ```

---

### D13 — Lun 21 dic · Deploy (excepción #4)

#### Preparación

- **13.0.1 Explicación:** hasta hoy todo funciona en local. Hoy se hace reproducible en VPS: dos
  imágenes (web :3000, API :3001) detrás de Nginx, con un solo dominio público.
- **13.0.2 Comando:**
  ```powershell
  git switch port/dia-12
  git switch -c port/dia-13
  mkdir -p deploy/nginx
  ```

#### Paso 13.1 — Dockerfiles (📦 2 commits / 1 archivo cada uno)

- **13.1.1 Explicación:** multi-stage para no copiar `node_modules` del host; usuario no root y
  `NODE_ENV=production`. Se commitean por separado para cumplir la regla de ≤8 archivos y porque
  son dos unidades de build independientes.
- **13.1.2 Comandos:**
  ```powershell
  Copy-Item 'C:\Users\dante\work\ccxp\apps\api\Dockerfile' 'apps\api\Dockerfile'
  Copy-Item 'C:\Users\dante\work\ccxp\apps\web\Dockerfile' 'apps\web\Dockerfile'
  ```
- **13.1.3 Esperado:** `apps/api/Dockerfile` (27 líneas) y `apps/web/Dockerfile` (33 líneas), sin editar.
- **13.1.4 Verificación:** `docker build -t ccxp-api ./apps/api` (opcional si Docker está disponible).
- **13.1.5 Si falla:** comprobar que `pnpm-lock.yaml` esté en la raíz; los Dockerfiles lo copian
  desde ahí antes de instalar con `--frozen-lockfile`.

#### Paso 13.2 — compose + Nginx (⚠ excepción #4, 2 archivos / 199 líneas adaptadas)

- **13.2.1 Explicación:** Compose define la topología (web, api, nginx) y Nginx enruta `/api` a la
  API. Son indivisibles: publicar solo uno dejaría el proxy apuntando a un servicio inexistente.
- **13.2.2 Comandos:**
  ```powershell
  Copy-Item 'C:\Users\dante\work\ccxp\deploy\docker-compose.yml' 'deploy\docker-compose.yml'
  Copy-Item 'C:\Users\dante\work\ccxp\deploy\nginx\ccip.conf' 'deploy\nginx\ccip.conf'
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

- **13.4.1 Checks de formato (lunes, §0.7):**
  ```powershell
  pnpm format
  pnpm format:check
  ```
- **13.4.2 Commits:**
  ```text
  CCIP-042 (build): add API Dockerfile
  CCIP-043 (build): add web Dockerfile
  CCIP-044 (build): add compose and Nginx (EXCEPTION)
  CCIP-045 (docs): add dockerignore and deploy runbook
  ```
  Si `pnpm format` produce cambios, se commitean aparte con el tipo `(format)`.
- **13.4.3 PR:** incluir la excepción #4 y el estado del dominio (real o placeholder).

---

### D14 — Mar 22 dic · SEO, v1, muestra visual y cierre (excepción #5)

#### Preparación

- **14.0.1 Explicación:** último día. Se cierran SEO, la API versionada, una muestra del rediseño y
  la documentación. Solo el commit de documentación usa la excepción #5 (la última del presupuesto);
  el resto son copias literales (`📦`) o adaptaciones de 1–2 líneas.
- **14.0.2 Comando:**
  ```powershell
  git switch port/dia-13
  git switch -c port/dia-14
  ```

#### Paso 14.1 — SEO dinámico (📦 3 archivos / 69 líneas + 2 borrados)

- **14.1.1 Explicación:** los archivos estáticos de `public/` tenían la URL de Vercel quemada.
  Las rutas `.get.ts` leen `NUXT_PUBLIC_SITE_URL`, así que el mismo build sirve para cualquier dominio.
- **14.1.2 Comandos:**
  ```powershell
  Copy-Item 'C:\Users\dante\work\ccxp\apps\web\server\routes\sitemap.xml.get.ts' 'apps\web\server\routes\'
  Copy-Item 'C:\Users\dante\work\ccxp\apps\web\server\routes\robots.txt.get.ts' 'apps\web\server\routes\'
  Copy-Item 'C:\Users\dante\work\ccxp\apps\web\server\utils\site-url.ts' 'apps\web\server\utils\'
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
  Copy-Item 'C:\Users\dante\work\ccxp\experiment\app\components\base\BaseReveal.vue' 'apps\web\app\components\'
  Copy-Item 'C:\Users\dante\work\ccxp\experiment\app\components\ui\BrandLogo.vue' 'apps\web\app\components\'
  Copy-Item 'C:\Users\dante\work\ccxp\apps\web\app\styles\tokens.css' 'apps\web\app\assets\css\'
  Copy-Item 'C:\Users\dante\work\ccxp\apps\web\app\styles\tokens.scss' 'apps\web\app\assets\css\'
  ```
  > No existen `BaseButton.vue` ni `BaseInput.vue` en `experiment/`; usar `BaseReveal.vue` (22 líneas)
  > y `BrandLogo.vue` (37 líneas). Tokens: 23 y 19 líneas. Total 101 líneas en 4 archivos.
- **14.3.3 Esperado:** `pnpm build` sigue pasando; los componentes nuevos no se registran en ninguna
  página todavía (solo están disponibles para el siguiente sprint).
- **14.3.4 Verificación:** `pnpm --filter @ccxp/web typecheck`.
- **14.3.5 Si falla:** si `BrandLogo.vue` importa desde `@/components/ui/...`, ajustar el alias en
  `apps/web/nuxt.config.ts` (1 línea adaptada) o copiar también `ui/StatusDot.vue` (12 líneas).

#### Paso 14.4 — cierre (⚠ excepción #5, docs)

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
- **14.4.4 Checks finales:** sin Prettier: el último lunes de formato es el D13 (§0.7).
  ```powershell
  pnpm typecheck
  pnpm lint
  pnpm test
  pnpm build
  ```
  Si un archivo nuevo del D14 no pasa `prettier --check` sobre ese archivo concreto, corregirlo a
  mano; no ejecutar `pnpm format` (D14 es martes).
- **14.4.5 Tag:**
  ```powershell
  git tag -a v1.0.0-port -m 'Entrega CCIP port desde fork'
  ```
- **14.4.6 Commits:**
  ```text
  CCIP-046 (feat): generate sitemap and robots from public URL
  CCIP-047 (feat): add semantic v1 API and tests
  CCIP-048 (feat): add fork design showcase
  CCIP-049 (docs): document architecture and operation (EXCEPTION)
  ```

---

## 4. Registro diario

```markdown
### Día NN — 2026-12-NN

- PR: <url>
- Rama: port/dia-NN → dev
- Subpasos ejecutados: ...
- Commits:
  - CCIP-NNN `(tipo): ...` — N archivos / L líneas ✅|⚠|📦
- Origen: <hash>:<ruta>
- Excepciones acumuladas: N / 5
- Checks: typecheck ☐ · lint ☐ · test ☐ · build ☐ · format ☐ (solo lunes, §0.7)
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

**Cerradas:** documento en el fork · ≤15 líneas adaptadas con 5 excepciones · backend primero ·
merge sin squash · ramas encadenadas `port/dia-NN` · variables `SMTP_*` ·
formato solo los lunes (§0.7) · push confirmado.

**Riesgos vigilados:**

1. El D3 mueve SMTP a `.env`: avisar en el PR que el `.env` productivo debe crearse y que la
   contraseña anterior se rota antes del despliegue.
2. No portar `prettier.config.mjs` hasta el D6: Prettier quedaría roto.
3. No cambiar `build`/`dev` a `--filter` hasta el D8: no habría paquetes que construir.
4. El D12 sin el paso 12.2 deja la API con la lógica vieja aunque los tests pasen.
5. Las copias literales (`📦`) no consumen excepciones; las adaptaciones sí. No abusar de esta
   distinción: si se edita un archivo copiado, las líneas editadas se cuentan.

---

## 7. Diferidos por día — desviaciones y observaciones menores

> **Qué registra esta sección.** Todo lo que se detecta al revisar un día y **no se corrige en el
> momento**: desviaciones de proceso, adaptaciones que se salieron del guion, deuda de formato,
> verificaciones que faltan y decisiones operativas que dependen de un día posterior. La idea es
> **no perderlas** y **implementarlas al final** (D14 o Fase 4), no dejar que se diluyan en la
> conversación o se redescubran tarde.
>
> **Qué NO va aquí.** Un fallo que rompe `typecheck`, `lint`, `test` o `build`, o que deja una ruta
> sin responder. Eso es **bloqueante** y se corrige el mismo día, aunque consuma excepción (§0.3 y
> §0.5). Un diferido no es una excusa para cerrar un día roto.
>
> **Regla de cierre.** Si algo no se implementa en el día, no se descarta ni se olvida: se
> registra aquí como `DIF-NNN`. Esta sección es el único destino de los diferidos hasta que se
> implementen en D14 o en la Fase 4.

### 7.1 Cómo se usa (rutina de cierre)

1. Al cerrar cada día, comparar el diff real contra el runbook y añadir una fila a §7.2 por cada
   desviación u observación.
2. Asignar `DIF-NNN` correlativo; nunca reutilizar un ID.
3. Marcar `bloqueante` solo si impide mergear; el resto va a `alta`, `media` o `baja`.
4. Anotar la **ventana** en la que se puede implementar sin violar §0.7 (formato solo lunes) ni
   adelantar trabajo de otro día.
5. En D14, recorrer §7.3 y cerrar cada ítem con su commit/tipo; actualizar §7.2 a `cerrado`.
6. Si un diferido cambia de alcance, se edita la fila y se anota el motivo; no se borra.

### 7.2 Registro actual (revisión D1–D3)

| ID | Día / ref | Desviación u observación | Tipo | Prioridad | Ventana | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| DIF-001 | D1–D3 (`CCIP-002`…`CCIP-009`) | Los cuerpos de commit no llevan `Origen: <hash>:<ruta>` ni el marcador `⚠ EXCEPCIÓN` que pide §0.4. | proceso | media | D4+ (commits nuevos) y anexo en D14 | abierto |
| DIF-002 | D1–D3 (PR #4, #5, #6) | Títulos de PR `Port/dia 01/02` en vez de `Port CCIP · Día NN`; #6 probablemente repite el patrón. | proceso | baja | PR #6 (editable) y #7+ | abierto |
| DIF-003 | D3 (`CCIP-009`) | `server/utils/env.ts` quitó `PORT` y `NITRO_SHUTDOWN_TIMEOUT`, además de lo previsto (`MAIL_FROM`, `CORS_ORIGINS`, `getAllowedOrigins`). No se usan en el fork, pero el plan decía “el resto queda igual”. | código | alta | D9/D12 | abierto |
| DIF-004 | D3 (PR #6) | No se ejecutaron/verificaron `typecheck`, `lint` y `build` sobre `port/dia-03`; el PR #6 es la base de D4+. | proceso | **bloqueante** | antes de mergear #6 | abierto |
| DIF-005 | D3 (`CCIP-006` → `CCIP-009`) | `.env.example` se creó con `MAIL_FROM`/`CORS_ORIGINS` y se corrigió en `CCIP-009`; el estado final es correcto. | código | baja | ya corregido | cerrado |
| DIF-006 | D3 (`CCIP-006`, `CCIP-007`) | `contacto.post.ts` usa indentación de 4 espacios; el Prettier centralizado (2) llega en D6 y se aplica en D8. | formato | media | D8 (`pnpm format`) | abierto |
| DIF-007 | Documento | `proyectos.md` tenía marcadores de conflicto en §0.5, §3.2 y §4.4 (`<<<<<<<`, `=======`, `>>>>>>>`); resueltos antes de subir el runbook. | docs | alta | resuelto | cerrado |
| DIF-008 | D3 (riesgo §6.1) | `.env` productivo sin crear y app password SMTP sin rotar; sigue expuesta en el historial del fork. | deploy | alta | D13/D14 | abierto |
| DIF-009 | D3 (PR #6) | El cuerpo del PR debe declarar ítems, commits, excepciones 2/5, checks y evidencia; no es verificable con la cuenta `adab-code`. | proceso | media | PR #6 | abierto |

### 7.3 Detalle, justificación y caso de uso

#### DIF-001 — Trazabilidad en los cuerpos de commit

- **Qué pasó:** los ocho commits de D1–D3 tienen asunto correcto pero cuerpo vacío. §0.4 pide
  `Origen: <hash>:<ruta>` y, cuando aplica, `⚠ EXCEPCIÓN: ...`.
- **Por qué se difiere:** D1 y D2 ya están mergeados; reescribir historia para añadir el cuerpo
  rompería los PR y el acuerdo de “merge sin squash”. En D3 todavía se podría, pero no es
  bloqueante.
- **Cómo ayuda después / caso de uso:** permite responder “¿de qué archivo del fork salió esta
  línea?” sin abrir el fork. Es la base para actualizar el port cuando el fork cambie y para que el
  otro equipo audite qué se copió, qué se adaptó y qué se dejó fuera.
- **Implementación:** (a) en `CCIP-010` en adelante, incluir siempre `Origen:`; (b) en D14, crear
  `docs/trazabilidad-port.md` con una tabla `CCIP-NNN → commit → ORIGEN hash:ruta`; (c) no
  reescribir los commits ya mergeados.
- **Cierre:** tabla 002–049 completa y ningún commit nuevo sin `Origen:`.

#### DIF-002 — Formato de los títulos de PR

- **Qué pasó:** los merge commits de #4 y #5 muestran `Port/dia 01` y `Port/dia 02`; la plantilla
  §0.4 pide `Port CCIP · Día NN`.
- **Por qué se difiere:** no afecta código ni checks; renombrar PRs mergeados no cambia la historia.
- **Cómo ayuda después / caso de uso:** el listado de PRs queda legible y filtrable por “Día NN”,
  coincide con el registro §4 y sirve como acta para el traspaso. Con decenas de PRs, un título
  inconsistente hace difícil saber qué día está cerrado.
- **Implementación:** renombrar el PR #6 a `Port CCIP · Día 03` antes de mergear; usar la plantilla
  en #7 en adelante. No hace falta tocar commits.
- **Cierre:** PRs abiertos y futuros con el formato `Port CCIP · Día NN`.

#### DIF-003 — `PORT` y `NITRO_SHUTDOWN_TIMEOUT` fuera de `env.ts`

- **Qué pasó:** el `env.ts` de D3 copió la estructura del fork pero eliminó también `PORT` y
  `NITRO_SHUTDOWN_TIMEOUT`. Verifiqué que `env.PORT` no se referencia en ningún archivo del fork y
  que `NITRO_SHUTDOWN_TIMEOUT` solo se declara; por eso D3 no se rompe.
- **Por qué se difiere:** su utilidad real aparece cuando `env.ts` se mueva a `apps/api` (D12) y se
  despliegue con Compose (D13). Reincorporarlos hoy sería adelantar trabajo de otro día.
- **Cómo ayuda después / caso de uso:** `PORT` documenta y valida el puerto de la API (3001) sin
  depender solo de `NITRO_PORT`/CLI; `NITRO_SHUTDOWN_TIMEOUT` acota el cierre ordenado del
  transporter SMTP y los hooks de Nitro en contenedores. Sin ellos, un cambio de entorno puede
  arrancar en el puerto equivocado o cortar el shutdown antes de terminar.
- **Implementación:** en D9/D12, decidir si se reincorporan. Si sí: `git mv`, añadir las 2 claves,
  actualizar `.env.example` y verificar `pnpm --filter @ccxp/api build` + arranque en 3001.
- **Cierre:** decisión registrada en el PR de D12 (“reincorporado” o “descartado porque …”).

#### DIF-004 — Checks de D3 sin verificar (bloqueante)

- **Qué pasó:** no había `node_modules` en el clon y la cuenta `gh` activa (`adab-code`) no tiene
  acceso al repo, así que no se pudieron leer CI ni el cuerpo del PR #6.
- **Por qué se difiere:** es el único bloqueante de la lista; no debe mergearse #6 sin esto.
- **Cómo ayuda después / caso de uso:** evita arrastrar a D4+ un error de tipos por `escape-html`,
  Zod o `@t3-oss/env-core`, o un plugin de Nitro que falla en `build`. También valida que
  `getSmtpConfig()` siga arrancando sin credenciales, que es el contrato de D3.
- **Implementación:** en un worktree limpio de `port/dia-03`:
  ```powershell
  pnpm install --frozen-lockfile
  pnpm typecheck
  pnpm lint
  pnpm build
  ```
  Alternativa: leer `statusCheckRollup` del PR #6 con la cuenta `aalfaroCcip`.
- **Cierre:** los tres checks en verde y la evidencia pegada en el PR #6.

#### DIF-005 — `.env.example` intermedio (cerrado, sin acción)

- **Qué pasó:** `CCIP-006` creó un `.env.example` de 9 líneas con `MAIL_FROM` y `CORS_ORIGINS`;
  `CCIP-009` lo dejó en las 8 líneas correctas de §3.1.2.
- **Por qué se registra:** para que nadie lo “corrija” de vuelta a la versión vieja.
- **Caso de uso:** deja constancia de que el estado final es el del runbook y evita reabrir el
  debate en review.
- **Cierre:** ya está; no consume excepción ni requiere commit.

#### DIF-006 — Indentación de `contacto.post.ts`

- **Qué pasó:** el handler quedó con 4 espacios, mientras el Prettier centralizado usa 2.
- **Por qué se difiere:** §0.7 prohíbe ejecutar Prettier fuera de lunes; D6 recién centraliza la
  config y D8 es el primer formateo real.
- **Cómo ayuda después / caso de uso:** homogeneiza el workspace y evita que cada PR posterior
  arrastre líneas reformateadas (ruido que esconde cambios reales en el diff).
- **Implementación:** en D8, `pnpm format` y después `pnpm format:check`; commit `(format)` que no
  consume excepción ni cuenta contra el límite de líneas (§0.5 y §0.7).
- **Cierre:** `format:check` sin avisos y `git diff` del commit solo con cambios de formato.

#### DIF-007 — Marcadores de conflicto en este runbook

- **Qué pasó:** el documento tenía bloques `<<<<<<<` / `=======` / `>>>>>>>` en §0.5
  (líneas ~103–109), §3.2 (líneas ~530–533) y §4.4 (líneas ~581–590).
- **Por qué se difirió:** es documentación; no bloqueaba código, pero podía confundir el arranque
  de D4 y hacer que alguien ejecutara la numeración vieja.
- **Cómo ayuda después / caso de uso:** un runbook sin ambigüedad evita errores de numeración,
  permite que el equipo lo lea sin interpretar y deja una sola secuencia `CCIP-002`…`CCIP-049`.
- **Implementación (hecha):** se conservó el lado `HEAD` (el que siguió el remoto: `CCIP-006` a
  `CCIP-009` en D3) y se borraron los tres marcadores.
- **Cierre (verificado):** `Select-String -Pattern '^(<<<<<<<|=======|>>>>>>>)'` sin resultados y
  una sola numeración en todo el archivo.

#### DIF-008 — Entorno y credenciales de producción

- **Qué pasó:** el `.env` productivo no existe y la app password SMTP anterior sigue expuesta en
  el historial del primer commit del fork (§6.1).
- **Por qué se difiere:** no hay VPS ni dominio confirmado hasta D13; rotar la contraseña antes no
  cambia el despliegue.
- **Cómo ayuda después / caso de uso:** sin esto, D13 no puede levantar `docker compose` con envío
  real; la rotación elimina una credencial comprometida y evita que el primer despliegue herede un
  secreto público.
- **Implementación:** en D13/D14, crear `.env` desde `.env.example`, rotar la app password en
  Google, cargar el secreto solo en el VPS y probar un envío real.
- **Cierre:** envío de prueba OK, `git check-ignore .env` imprime `.env` y
  `git log --all -S '<password>'` no encuentra la credencial nueva.

#### DIF-009 — Evidencia y excepciones en el cuerpo del PR #6

- **Qué pasó:** la plantilla §0.4 pide ítems, commits, excepciones usadas (2/5), checks y
  evidencia. Con `adab-code` no se puede leer el cuerpo del PR.
- **Por qué se difiere:** es acceso, no código; se completa sin tocar la rama.
- **Cómo ayuda después / caso de uso:** el revisor entiende el alcance y el presupuesto de
  excepciones sin abrir el diff; además deja el acta que alimenta el registro §4.
- **Implementación:** con `aalfaroCcip`, completar el cuerpo del PR #6 con los cinco bloques de la
  plantilla y enlazar el registro del día. No requiere commits nuevos.
- **Cierre:** cuerpo del PR #6 con ítems, commits, “Excepciones usadas: 2 / 5”, checks y evidencia.

### 7.4 Ventana de implementación (resumen)

| Ventana | Diferidos | Acción |
| --- | --- | --- |
| Antes de mergear #6 | DIF-004, DIF-002, DIF-009 | Checks en verde, título `Port CCIP · Día 03` y cuerpo completo. |
| Antes de D4 | DIF-007 | Resolver los marcadores de conflicto del runbook. |
| D4 en adelante | DIF-001 | Incluir `Origen:` en cada commit nuevo. |
| D8 | DIF-006 | `pnpm format` + `pnpm format:check`. |
| D9/D12 | DIF-003 | Decidir y, si aplica, reincorporar `PORT`/`NITRO_SHUTDOWN_TIMEOUT`. |
| D13/D14 | DIF-008 | `.env` productivo y rotación de la app password. |
| D14/Fase 4 | DIF-001 | Anexo `docs/trazabilidad-port.md` con la tabla 002–049. |

### 7.5 Plantilla para nuevas entradas

```markdown
#### DIF-NNN — <título corto>

- **Qué pasó:** <hecho verificable, con día/commit/PR>.
- **Por qué se difiere:** <no es bloqueante | §0.7 | depende de DNN | acceso>.
- **Cómo ayuda después / caso de uso:** <qué se gana al implementarlo>.
- **Implementación:** <comando, archivo o commit previsto>.
- **Cierre:** <verificación concreta>.
```

Y en la tabla §7.2:

```markdown
| DIF-NNN | DNN (`CCIP-NNN`) | <desviación> | <tipo> | <prioridad> | <ventana> | abierto |
```

### 7.6 Checklist de cierre (D14)

- [ ] DIF-001: tabla de trazabilidad 002–049 completa.
- [ ] DIF-002: PRs con el título de la plantilla.
- [ ] DIF-003: decisión sobre `PORT`/`NITRO_SHUTDOWN_TIMEOUT` registrada.
- [ ] DIF-004: `typecheck`, `lint` y `build` en verde.
- [ ] DIF-005: sin acción (cerrado).
- [ ] DIF-006: `format:check` sin avisos.
- [ ] DIF-007: sin marcadores de conflicto en el runbook.
- [ ] DIF-008: `.env` productivo y password rotada.
- [ ] DIF-009: cuerpo del PR #6 completo.
