# proyectos.md — Traslado incremental CCXP → proyecto original

> **Borrador en modo plan.** No aplicado al repositorio. Al cambiar de agente se copia a
> `F:\ccip\nuevProj\ccxp\proyectos.md` (y, si se decide, se abre un PR al repo original).
>
> **Ventana:** desde miércoles 2 de diciembre de 2026 hasta martes 22 de diciembre de 2026 (3 semanas).
> **Días hábiles dentro de la ventana:** 14 (se omite el martes 8 por feriado en Perú).
> **Fuente (fork):** `F:\ccip\nuevProj\ccxp` → GitHub `dante2182/ccxp`.
> **Destino (proyecto viejo):** `F:\ccip\nuevProj\ccip-website` → GitHub `CCIP-CONPROCCO/ccip-website`.
> **Documento de control:** vive en el fork, como pidió el equipo; el proyecto viejo se actualiza poco a poco.
> **Base del port:** `origin/dev` del repo original (no `main`). Ver §1.0.

---

## 0. Reglas de oro

### 0.1 Límite por commit

| Regla | Valor | Cómo se mide |
| --- | --- | --- |
| Archivos por commit | **≤ 8** (estricto) | `git show --name-only --format= <sha> \| wc -l` |
| Líneas modificadas por commit | **10–15 objetivo, 15 máximo** | `git show --numstat --format= <sha>` → `add + del` |
| Renames puros | 0 líneas, 1 archivo | `git diff-tree -M` |
| Binarios / assets | 1 archivo, 0 líneas | commit propio con etiqueta `asset` |
| Lockfiles y generados | 1 excepción por fase | regenerar al cierre de fase, no línea por línea |

**Excepción controlada:** si un archivo es indivisible (Dockerfile, `docker-compose.yml`, `nginx.conf`, componentes grandes), se permite superar el límite **solo** si:

1. El cuerpo del PR lleva `⚠ EXCEPCIÓN: <motivo>`.
2. Se aplica la etiqueta `port:exception`.
3. Máximo **2 excepciones por semana** (6 en total).

### 0.2 Convención de commits

```text
port(<scope>): <verbo en imperativo> <qué> (CCXP-NNN)
```

Scopes permitidos: `base`, `secretos`, `workspace`, `api`, `contratos`, `web`, `seo`, `deploy`, `qa`, `docs`.

Ejemplos reales del plan:

```text
port(secretos): eliminar configuracion SMTP del arbol (CCXP-004)
port(api): tipar handlers de ubigeo sin any (CCXP-005)
port(contratos): anadir ContactRequestSchema (CCXP-014)
```

### 0.3 Flujo en GitHub

1. En `F:\ccip\nuevProj\ccip-website`: `git remote add ccxp F:\ccip\nuevProj\ccxp`
   (o la URL de GitHub del fork) para consultar el historial fuente sin mezclar árboles.
2. `git fetch --all`. **Base del port: `origin/dev`**, no `main`: el árbol de
   `origin/dev@676411b` es idéntico al del primer commit del fork (`8f3b0ee`, tree `0dd4002`).
   `main` quedó en `dd28ab9` (24 ene, npm, sin tooling); portar sobre `main` duplicaría SDI-237.
3. Crear cada rama desde `origin/dev`: `git switch -c port/dia-03 origin/dev`.
3. **No hacer `cherry-pick` de los commits grandes del fork**: reapply manual de los
   hunks, en commits pequeños. El cherry-pick traería 12k–28k líneas de una vez.
4. Un PR por día contra `origin/dev`: base `port/dia-NN`, título `Port CCXP · Día NN`.
   La promoción `dev → main` se coordina con el equipo al final; no se hace en cada PR.
5. **Merge sin squash** ("Rebase and merge" o "Create a merge commit") para que la
   granularidad de commits sobreviva en el repo original. Si el repo obliga a squash,
   la regla de commits no se puede cumplir en el historial destino: decidirlo antes.
6. Nunca force-push después de abrir el PR; los ajustes de review van como commits nuevos.
7. Checklist del PR: `≤8 archivos` · `10–15 líneas` · `format:check` · `typecheck` ·
   `lint` · `test` · `build` · captura/smoke si aplica.
8. CI: `scripts/check-commit-size.mjs` + `.github/workflows/port-policy.yml` validan el
   tamaño por commit; la etiqueta `port:exception` solo exime el tamaño, nunca los checks.

### 0.4 Regla de cierre diario

- `git status` limpio.
- Checks verdes en el repo destino antes de pedir review.
- Actualizar la tabla de este documento con fecha, PR, commits, hash de origen y estado.
- Si un ítem no cabe en el día: se mueve al backlog, **no se mete un commit grande**.

---

## 1. Inventario del fork y clasificación

### 1.0 Estado real del destino (verificado 2026-11-30)

| Ref en `ccip-website` | Estado | Implicación para el port |
| --- | --- | --- |
| `main` / `origin/test` = `dd28ab9` | 24 ene 2026, npm, sin ESLint/Prettier, con `contact-config.json` | **No es la base**: está detrás de `dev`. |
| `origin/dev` = `a365442` | 30 nov 2026, pnpm + ESLint/Prettier + `@types/node` fijo | **Base correcta**: su árbol en `676411b` es el mismo desde el que nació nuestro fork. |
| `origin/drodriguez-dev` = `df3b3c4` | 24 nov 2026, SMTP → `.env` (`NUXT_SMTP_*`), plantilla de correo separada, borrado de `contact-config.json` | **No fusionado en `dev`**. Se integra primero (decisión del equipo) y después se renombran sus variables a `SMTP_*`. |

Consecuencia: una parte de lo que nuestro fork hizo (secretos fuera del repo, `.env.example`,
plantilla separada) **ya existe en otra rama del equipo**. En vez de duplicarla, se integra
`drodriguez-dev` y se le aplica el cambio de nombres acordado: `NUXT_SMTP_*` → `SMTP_*`.
Ese rename debe comunicarse al equipo porque modifica su `.env.example`.

| Prioridad | Ítems (commit de origen) | Tratamiento |
| --- | --- | --- |
| **P0 — cabe en la regla** | Typing de ubigeo, escape HTML, `/health`, logger, shutdown, CORS, sitemap/robots, esquemas Zod, utilidades compartidas (`52b25b1`, `1a393d8`) | 2–3 commits pequeños por día |
| **P0 — reconciliar, no duplicar** | Borrado de `contact-config.json`, `.env.example`, plantilla de correo (ya en `drodriguez-dev`) | Integrar `drodriguez-dev` y renombrar `NUXT_SMTP_*` → `SMTP_*` (decisión cerrada) |
| **P1 — cabe con excepciones** | `pnpm-workspace`, `package.json` root, `tsconfig.base`, `packages/*`, renames `app/`→`apps/web/`, `apps/api` Nitro, Dockerfiles, compose, Nginx, componentes base (`52b25b1`, `dc0fff9`) | Renames en tandas de 8; archivos grandes con `⚠` |
| **P1 — vertical slice visual** | Tokens, tema claro/oscuro, ruta `/blog`, un componente base (`dc0fff9`, `5e21b62`) | Solo una muestra representativa en 3 semanas |
| **P2 — backlog post-3 semanas** | Rediseño completo (`PlanetScene` 746 L, `Contact.vue` 487 L, `SiteFooter` 328 L, `Hero` 321 L), 21 MB de QA, copia duplicada `demo/src`, `package-lock` (13.855 L), video 11 MB, optimización de assets | Fase 4 (fuera de la ventana) |

**Alcance realista de la ventana:** ~42 commits · ≤336 archivos · ≤630 líneas.
El núcleo (seguridad + backend + operabilidad + SEO) entra. El rediseño completo no.

---

## 2. Calendario día a día

Leyenda: `✅` cabe en la regla · `⚠` excepción documentada · `(fork)` commit que no se porta, solo registra.

### Semana 1 — Cimientos y seguridad (2, 3, 4, 7, 9, 10, 11 dic)

| Día | Fecha | Commits previstos |Ítems a portar | Desde |
| --- | --- | --- | --- | --- |
| D1 | Mié 2 dic | 3 | `(fork) crear proyectos.md ⚠ docs` · CI de política de commits ⚠ (2 archivos) · `.gitattributes` + `prettier.config.mjs` ✅ | `7776ed0`, `52b25b1` |
| D2 | Jue 3 dic | 3 | `.prettierignore` + `.vscode/*` ✅ · tipado de ubigeo sin `any` ✅ · integrar `drodriguez-dev` (`303bf9a`, `df3b3c4`) en la rama de port ⚠ — trae borrado de `contact-config.json`, `.env.example` y plantilla | `52b25b1` + `df3b3c4` |
| D3 | Vie 4 dic | 3 | Migrar `NUXT_SMTP_*` → `SMTP_*` en `.env.example`/`runtimeConfig` ⚠ (avisar al equipo) · escapar HTML en `contacto.post.ts` ✅ · logger centralizado `app/utils/logger.ts` ✅ | `52b25b1` |
| D4 | Lun 7 dic | 3 | `src/config/env.ts` con Zod ⚠ · middleware CORS ✅ · test de env ✅ | `52b25b1` |
| — | Mar 8 dic | 0 | **Feriado.** Sin commits; revisión opcional de PRs abiertos. | — |
| D5 | Mié 9 dic | 3 | `/health` ✅ · graceful shutdown ⚠ · test de health ✅ | `52b25b1` |
| D6 | Jue 10 dic | 3 | `pnpm-workspace.yaml` ✅ · `package.json` root ✅ · `tsconfig.base.json` ✅ | `52b25b1` |
| D7 | Vie 11 dic | 3 | `packages/config` (4 archivos pequeños) ✅ · `ContactRequestSchema` + test ✅ · `UbigeoParamsSchema` + test ✅ | `52b25b1` |

### Semana 2 — Monorepo, API y contratos (14, 15, 16, 17, 18 dic)

| Día | Fecha | Commits previstos | Ítems a portar | Desde |
| --- | --- | --- | --- | --- |
| D8 | Lun 14 dic | 3 | Renames `app/`→`apps/web/` en tandas de **8 archivos** (3 commits, 0 líneas) | `52b25b1` |
| D9 | Mar 15 dic | 3 | `apps/api/package.json` + `nitro.config.ts` ✅ · mover 4 handlers a `routes/api/**` (renames) ✅ · mover `ubigeo-peru.json` ✅ | `52b25b1` |
| D10 | Mié 16 dic | 3 | `MailSender` + `SmtpMailSender` ⚠ · `ContactService` ⚠ · `escape-html.ts` + test ✅ | `52b25b1` |
| D11 | Jue 17 dic | 3 | `UbigeoRepository` + `JsonUbigeoRepository` ✅ · `UbigeoService` + test ✅ · controller de contacto delgado ✅ | `52b25b1` |
| D12 | Vie 18 dic | 3 | container/DI ✅ · tests Vitest de contacto ✅ · observabilidad `pino` ⚠ | `52b25b1` |

### Semana 3 — Deploy, SEO, corte visual y cierre (21, 22 dic)

| Día | Fecha | Commits previstos | Ítems a portar | Desde |
| --- | --- | --- | --- | --- |
| D13 | Lun 21 dic | 3 | `Dockerfile` web + api ⚠ (2 commits) · `docker-compose.yml` + Nginx ⚠ (1 commit) | `52b25b1` |
| D14 | Mar 22 dic | 3 | sitemap/robots + `site-url.ts` ✅ · `/api/v1` contacto+ubigeo con `Problem+JSON` ⚠ · tokens + tema + ruta `/blog` ⚠ (muestra visual) | `1a393d8`, `5e21b62`, `dc0fff9` |
| Cierre | Mar 22 dic | 1 | README final, smoke de rutas, tag `v1.0.0-port`, cierre de este documento ⚠ docs | `7776ed0` |

> El deploy real en VPS y la aprobación visual definitiva siguen siendo tareas externas,
> igual que en `pasos.md`; el plan no las inventa como completadas.

---

## 3. Plantilla de registro diario (copiar y rellenar cada día)

```markdown
### Día NN — YYYY-MM-DD

- PR: <url>
- Commits:
  - CCXP-NNN `port(scope): mensaje` — N archivos / L líneas ✅|⚠
  - CCXP-NNN `port(scope): mensaje` — N archivos / L líneas ✅|⚠
  - CCXP-NNN `port(scope): mensaje` — N archivos / L líneas ✅|⚠
- Origen en el fork: <hash>:<ruta>
- Checks: format:check ☐ · typecheck ☐ · lint ☐ · test ☐ · build ☐
- Estado: Abierto / Aprobado / Mergeado
- Notas: <bloqueos, decisiones, excepciones usadas>
```

---

## 4. Backlog después del 22 de diciembre (Fase 4)

1. Rediseño completo: mover `experiment/app/**` a `apps/web`, con excepción por componente grande.
2. Unificar los dos contratos HTTP: `experiment/server/api/**` (contenido) → `apps/api`.
3. Conectar el formulario real: reemplazar `setTimeout(1100)` en `Contact.vue` por `POST /api/v1/contacto`.
4. Eliminar la copia duplicada `demo/src` (idéntica a `experiment/src`) y decidir destino de `demo/`.
5. Regenerar lockfile una sola vez por fase; no portar `package-lock.json` línea por línea.
6. Optimización de assets (11 MB de video, duplicados jpg/webp) — solo con aprobación.
7. Ejecutar `docker compose up -d` y smoke HTTPS con el dominio productivo.
8. Rotar la app password (sigue expuesta en el historial del primer commit).

---

## 5. Decisiones

### Cerradas con el equipo (2026-11-30)

1. **Ubicación de `proyectos.md`** → vive en el fork `ccxp`; el proyecto viejo se actualiza poco a poco.
2. **Límite de líneas** → máximo 15 con 6 excepciones controladas en toda la ventana.
3. **Prioridad** → backend y seguridad primero; rediseño visual al final.
4. **Merge** → sin squash; se conserva la granularidad de commits en el historial destino.
5. **Rama base** → `origin/dev` (idéntica al punto de partida del fork); no se toca `main`.
6. **`drodriguez-dev`** → se integra primero (`303bf9a`, `df3b3c4`) para no duplicar SMTP/`.env`.
7. **Variables SMTP** → gana la convención de nuestro fork: `SMTP_*`. Se renombran las `NUXT_SMTP_*` del equipo y se les avisa.
8. **Permisos** → hay push a `CCIP-CONPROCCO/ccip-website`; los PRs se abren contra `dev`.

### Riesgo a vigilar (no bloquea)

- El rename `NUXT_SMTP_*` → `SMTP_*` cambia el `.env.example` del otro equipo: debe comunicarse en el PR D3 y reflejarse en el runbook de deploy.
