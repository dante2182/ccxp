# AGENTS.md — Contexto y reglas del proyecto CCIP

> Este archivo se lee antes de cualquier acción en el chat. Vive **solo** en `ccxp` (el destino
> `ccip-website` no lleva `.md` de contexto). `proyectos.md` manda en el detalle de cada día; este
> archivo manda en el proceso.

---

## 1. Qué estamos haciendo

Refactorizar y actualizar **`ccip-website`**, el proyecto heredado de un equipo anterior (tiene
malas prácticas o ausencia de ellas). En paralelo, **`ccxp`** es un fork guía: un proyecto
prácticamente terminado, con buenas prácticas y mejoras ya probadas.

No se traslada todo de golpe: se **porta por días** según `proyectos.md`, en commits pequeños y
revisables (puede haber más de un commit por día, uno por unidad lógica, para facilitar la
implementación y su explicación).

Equipo: **Dante** y **aalfaro** (2 devs).

---

## 2. Repos y carpetas

| Rol                | Ruta local                    | Remoto                        | Regla                                                                 |
| ------------------ | ----------------------------- | ----------------------------- | --------------------------------------------------------------------- |
| Guía (ORIGEN)      | `F:\ccip\nuevProj\ccxp`       | `dante2182/ccxp`              | Código ya terminado = referencia. No se modifica código; solo docs/runbook. |
| Destino            | `F:\ccip\nuevProj\ccip-website` | `CCIP-CONPROCCO/ccip-website` | Aquí se aplica el port. Ramas `port/dia-NN` → `dev`.                   |

- En la máquina de Dante las carpetas son hermanas: `C:\Users\dante\work\ccxp` y
  `C:\Users\dante\work\ccip-website`. Los comandos del runbook usan rutas absolutas de esa máquina:
  en esta, sustituirlas por `F:\ccip\nuevProj\...` o usar rutas relativas.
- **`ccxp - copia`** existe en la carpeta padre: no usarla, es un duplicado.

---

## 2.1 Opacidad del repo guía (regla dura)

`ccxp` está alojado en **otro repositorio**, interno del equipo. El evaluador revisa **solo**
`CCIP-CONPROCCO/ccip-website` y **no sabe ni debe saber** que `ccxp` existe. Nada de lo que llega al
destino puede revelarlo:

- Nunca escribir `ccxp`, `dante2182/ccxp`, la URL de su remoto, rutas exclusivas del fork
  (`apps/api/...`) ni expresiones como “fork de referencia”, “guía”, “proyecto fuente” o
  “repositorio origen”.
- Aplica a **todo** lo que vive en el destino: asunto y cuerpo de los **commits**, **PR** (título,
  descripción, comentarios), **código** (comentarios, TSDoc, `TODO`), `README`, `.env.example`,
  nombres de rama y mensajes de revisión. Tampoco se suben `AGENTS.md` ni `proyectos.md`.
- La numeración de días (`D4`, `D12`), el prefijo `CCIP-NNN` y la palabra “port” **sí** pueden
  aparecer: son el plan interno del proyecto y no identifican al repo guía.
- `Origen: <hash>:<ruta>` se mantiene, pero **sin** nombre ni URL de repositorio. Si preguntan por
  el hash: *“referencia a un repositorio interno del equipo, no público”*. No se amplía (ver
  `DIF-001`).
- Si algo solo se explica nombrando `ccxp`, se reformula en términos del destino o se registra como
  diferido.
- El runbook `proyectos.md` replica esta regla en §0.9; ambos deben decir lo mismo.

---

## 3. Documento de control: `proyectos.md`

Ubicación: `F:\ccip\nuevProj\ccxp\proyectos.md` (desde el destino, `../ccxp/proyectos.md`).

- **Se lee al iniciar cada chat** y antes de tocar código.
- **Se actualiza al cerrar cada día** (y cuando la realidad contradiga el plan).
- Contiene: distribución por días, pasos con verificación, estructura de commits, plantillas,
  registro diario y (al final) los diferidos.
- No se inventan pasos: si algo no está en el runbook, se anota como diferido.

---

## 4. Estado actual

> Actualizar esta sección al cerrar cada día (fecha + día + rama/merge).

- **Corte: 2026-12-11.**
- **D1–D4 cerrados y mergeados en `origin/dev`** (PR #4…#7; merge del D4 `c54fade`; commits
  `CCIP-002`…`CCIP-013`).
  - D1: `.gitattributes` LF + puerto de depuración 3000.
  - D2: `.prettierignore` para workspaces + tipado de ubigeo sin `any`.
  - D3: SMTP por entorno + escape HTML + logger + validación de entorno al arranque.
  - D4: pino/pino-http, Vitest y lockfile (PR #7 mergeado como `c54fade`).
- **D5 ejecutado** el 2026-12-11 en `port/dia-05` (`CCIP-014`…`CCIP-016`: `/api/health`, hook de
  shutdown y primer test). Rama subida y **PR #8 abierto** hacia `dev`
  (https://github.com/CCIP-CONPROCCO/ccip-website/pull/8, `MERGEABLE`, pendiente de revisión).
- Checks D5: `typecheck` ✅, `test` ✅ (1 test), `build` ✅; `lint`/`format` no aplican (viernes).
- Próxima rama: `port/dia-06`, desde `port/dia-05`.
- Excepciones usadas: **2 / 5** (ambas del D3).
- Diferidos abiertos: **1** — `DIF-010` (verificar el log de shutdown en un cierre real; ventana
  D13). `DIF-001` cerrado en D5: se mantiene `Origen: <hash>:<ruta>` sin nombrar repositorio.
- Reglas vigentes desde el 2026-12-10: §2.1 (opacidad del repo guía, espejo de `proyectos.md`
  §0.9).
- El calendario del runbook quedó desfasado (D4 estaba previsto para el 7 dic; D5 para el 9 dic).
  Registrar la **fecha real** de ejecución en el registro diario.
- **No avanzar al día siguiente sin instrucción explícita del usuario.**

---

## 5. Reglas del port (no negociables)

1. **Un PR por día.** Ramas encadenadas `port/dia-NN` sobre `port/dia-NN-1`; nunca trabajar en
   `dev` ni en `main`.
2. **≤ 8 archivos por commit** y **10–15 líneas adaptadas por commit (máx. 15)**. Renames = 0
   líneas; copias literales = `📦` (1 archivo / 0 líneas).
3. **5 excepciones en total**: 2 en D3 (ya usadas), 1 en D6, 1 en D13, 1 en D14. Cada excepción se
   anota en el commit/PR como `⚠ EXCEPCIÓN: <motivo>. Archivos: <n>. Líneas: <n>.`.
4. **`lint` y Prettier solo los lunes** o cuando el usuario lo indique: `pnpm lint`, `pnpm format`
   y `pnpm format:check`. Ningún otro día (§0.7). Cuando se ejecuten, **todos los arreglos de
   lint/formato van en un único commit `(format)`**, separado del trabajo funcional del día, para
   que el encargado los revise sin ruido.
5. **Merge sin squash** para conservar los commits pequeños; después del PR **no force-push** (los
   ajustes de review son commits nuevos).
6. Antes de pedir review: `typecheck`, `test`, `build`; `lint` y formato solo si es lunes o el
   usuario lo pidió.
7. Commit: asunto `CCIP-NNN (tipo): <verbo> <qué en inglés>` y **cuerpo en inglés** con la
   explicación para el revisor humano:

   ```text
   Origen: <hash>:<ruta>  (o `n/a (generated by ...)` si no viene del fork)

   What: <qué cambió, concreto>
   Why now: <por qué entra en este día y no antes ni después>
   Enables: <qué habilita ahora y en días posteriores>
   Reviewer note: <cómo verificarlo, qué no cambia todavía, riesgos>
   [⚠ EXCEPCIÓN: <motivo>. Archivos: <n>. Líneas: <n>.]
   ```

   La revisión es **manual**: el cuerpo debe explicar el **porqué actual y futuro** de la
   implementación, no solo el qué, para que el revisor entienda la decisión sin preguntar.
   Sin `Co-authored-by`. `tipo` ∈ `refactor` · `feat` · `fix` · `test` · `docs` · `chore` · `format`.
8. **Nada se descarta en silencio** (ver §6).
9. **La descripción del PR va en español y es autocontenida.** El revisor no debe preguntar nada:
   el cuerpo repite, por cada commit, **qué cambió, por qué ahora, qué habilita y una nota para el
   revisor**, más tabla de commits (hash · asunto · archivos/líneas), comandos de verificación,
   checks ejecutados, excepciones acumuladas y qué **no** cambia todavía. Plantilla:

   ```text
   ## Port CCIP · Día NN — <título corto>

   ### Resumen            <alcance del día y qué no cambia en runtime>
   Base: dev ← port/dia-NN

   ### Cambios, uno por uno
   #### N. CCIP-NNN — <título> (<n> archivos / <n> líneas)
   - Qué cambió: ...
   - Por qué ahora: ...
   - Qué habilita: ...
   - Para el revisor: ...

   ### Commits             <tabla: hash · asunto · archivos/líneas>
   ### Cómo verificar      <comandos ejecutables>
   ### Checks ejecutados   <✅/⏸️ por check y su motivo>
   ### Excepciones         <N / 5>
   ### Notas para el revisor
   ```

   El asunto del PR es `Port CCIP · Día NN`. Al crearlo, **registrar número y URL** en
   `proyectos.md` (§1, sección del día y registro diario) y en §4 de este archivo.
10. **Instalación y lockfile.** Toda instalación usa `corepack pnpm`, nunca el `pnpm` global, para
    respetar la versión de `packageManager` (12.15.0). El lockfile regenerado va en **commit
    propio** (`CCIP-013`), separado de las declaraciones del `package.json`.

---

## 6. Diferidos — regla de cierre

Todo lo que **no se implemente en el día** (desviación de proceso, observación menor, adaptación que
se salió del guion, deuda de formato, verificación pendiente o decisión operativa) se registra **al
final de `proyectos.md`** como `DIF-NNN`, con: día/ref, descripción, tipo, prioridad, ventana y
estado.

- Correlativo, nunca reutilizar un ID; no se borra, se cierra con su commit.
- Cada `DIF-NNN` debe incluir el **porqué actual** (por qué no se hizo hoy) y **qué habilitará** al
  implementarse, para que la revisión manual entienda el futuro de la decisión.
- Se implementa en D14 o en la Fase 4.
- Si la sección `## 7. Diferidos por día` no existe, se **crea antes de cerrar el día**.
- Un fallo que rompe `typecheck`, `lint`, `test` o `build`, o deja una ruta sin responder, es
  **bloqueante**: se corrige el mismo día, aunque consuma excepción. Un diferido no es excusa para
  cerrar un día roto.

---

## 7. Rutina obligatoria

### Al iniciar el chat

1. Leer `proyectos.md` (día actual, cierre anterior y diferidos).
2. Verificar el estado real del destino:

   ```powershell
   cd F:\ccip\nuevProj\ccip-website
   git fetch --all --prune
   git log --oneline origin/dev -5
   git branch -r
   git status --short
   ```

3. Comparar con §4. Si hay diferencia (PR mergeado, rama nueva, commit extra, working tree sucio),
   corregir §4 y reportarlo.
4. Reportar al usuario: día cerrado, día siguiente, pendientes y diferidos.
   **No empezar a implementar sin confirmación.**

### Durante el día

- Ejecutar **solo** los pasos del día indicados en `proyectos.md`.
- Un commit por unidad lógica; respetar límites de archivos/líneas y las excepciones.
- No adelantar trabajo de días posteriores ni implementar mejoras fuera del runbook: se anotan como
  diferido.

### Al cerrar el día (o cuando el usuario lo pida)

1. Ejecutar y registrar el smoke y los checks del día; `lint`/`format` solo si es lunes o se avisó,
   y en ese caso en un **único commit `(format)`**.
2. Actualizar `proyectos.md`: estado del día, commits (`N archivos / L líneas`), excepciones
   acumuladas, checks, smoke y registro diario (§4 del runbook).
3. Mover lo no implementado a `## 7. Diferidos por día` con `DIF-NNN`.
4. **Subir la rama y abrir el PR** contra `dev` con la descripción en español (§5.9). Verificar
   después con `gh pr view <n> --json baseRefName,headRefName,commits,files,mergeable` que la base
   sea `dev`, que estén los commits del día y que diga `MERGEABLE`.
5. Registrar el número y la URL del PR en `proyectos.md` (encabezado, tabla §1.1, sección del día y
   registro diario) y en §4 de este archivo, en un **commit de docs** aparte.
6. Actualizar §4 de este archivo (estado actual).

### Notas de herramienta (PowerShell en Windows)

- **Cuerpos de commit:** usar **comillas simples** (`git commit -m '...'`). Con comillas dobles,
  PowerShell interpreta `"`, `(`, `$` y parte el texto; `git` recibe varios pathspecs y falla.
- **`gh` y cuentas:** `gh auth status` puede mostrar una cuenta sin acceso a la org
  (`adab-code`) aunque el push funcione por SSH (`aalfaroCcip`). Verificar antes de crear el PR:
  ```powershell
  gh api repos/CCIP-CONPROCCO/ccip-website --jq .full_name   # 404 = cuenta equivocada
  ```
  Si da 404, pedir al usuario un **PAT temporal** de la cuenta correcta (fine-grained: repo
  `CCIP-CONPROCCO/ccip-website`, `Contents: RW` + `Pull requests: RW`) y usarlo solo como
  `$env:GH_TOKEN` en esos comandos. **Nunca** escribirlo en archivos, `.env`, commits ni en el
  runbook; al terminar, pedir su revocación.
- **Version de pnpm:** `corepack pnpm --version` debe devolver `12.15.0`. Si no, no instalar.

---

## 8. Prohibiciones

- No modificar el código de `ccxp` (es la guía); solo documentación/runbook.
- No portar todo de golpe ni mezclar pasos de días distintos.
- No trabajar directo en `dev` ni en `main`; no force-push; no squash.
- No commitear secretos ni `.env`; rotar credenciales expuestas.
- No copiar lockfiles del fork; se regeneran con `pnpm install`.
- No inventar dominio productivo: dejar el placeholder y anotarlo.
- No ejecutar `lint` ni Prettier fuera de lunes, salvo que el usuario lo pida.
- No mezclar arreglos de lint/formato con commits de código: van en un solo commit `(format)`.
- No usar `ccxp - copia`.
- No descartar tareas en silencio.
- No pegar tokens ni credenciales en archivos, `.env`, commits o en el runbook: solo como variable
  de entorno efímera, y pedir su revocación al terminar.
- No usar el `pnpm` global (12.23.0) para instalar: siempre `corepack pnpm` (12.15.0).
- No abrir el PR sin la descripción en español del §5.9, ni cerrar el día sin registrar su número y
  URL en `proyectos.md`.
- No mencionar `ccxp`, su remoto, su ruta ni el concepto de “fork/guía” en nada que se suba a
  `ccip-website` (§2.1). Tampoco se suben `AGENTS.md` ni `proyectos.md` al destino.

---

## 9. Cómo responder

- Español, conciso y directo.
- Cada commit debe poder explicarse a un revisor humano: **qué**, **por qué ahora** y **qué habilita**.
- Explicar el plan antes de cambios grandes; pedir confirmación para avanzar de día.
- Citar archivos con su ruta y, cuando aplique, el ID `CCIP-NNN` o `DIF-NNN`.
- Si el revisor pregunta por un hash de `Origen` o por el origen del trabajo, responder
  “referencia a un repositorio interno del equipo, no público”, sin nombrar `ccxp` (§2.1).
