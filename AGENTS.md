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

- **Corte: 2026-12-10.**
- **D1, D2 y D3 cerrados y mergeados en `origin/dev`** (PR #6, merge `d335180`; commits
  `CCIP-002`…`CCIP-010`).
  - D1: `.gitattributes` LF + puerto de depuración 3000.
  - D2: `.prettierignore` para workspaces + tipado de ubigeo sin `any`.
  - D3: SMTP por entorno + escape HTML + logger + validación de entorno al arranque.
- **D4 no iniciado** (pino, pino-http, Vitest, lockfile; `CCIP-011`…`CCIP-013`).
- Próxima rama: `port/dia-04`, creada desde `port/dia-03` (igual a `dev` actual).
- Excepciones usadas: **2 / 5** (ambas del D3).
- El calendario del runbook quedó desfasado (D4 estaba previsto para el 7 dic). Registrar la
  **fecha real** de ejecución en el registro diario.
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
7. Commit: `CCIP-NNN (tipo): <verbo> <qué en inglés>` + `Origen: <hash>:<ruta>`. Sin
   `Co-authored-by`. `tipo` ∈ `refactor` · `feat` · `fix` · `test` · `docs` · `chore` · `format`.
8. **Nada se descarta en silencio** (ver §6).

---

## 6. Diferidos — regla de cierre

Todo lo que **no se implemente en el día** (desviación de proceso, observación menor, adaptación que
se salió del guion, deuda de formato, verificación pendiente o decisión operativa) se registra **al
final de `proyectos.md`** como `DIF-NNN`, con: día/ref, descripción, tipo, prioridad, ventana y
estado.

- Correlativo, nunca reutilizar un ID; no se borra, se cierra con su commit.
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
4. Actualizar §4 de este archivo (estado actual).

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

---

## 9. Cómo responder

- Español, conciso y directo.
- Explicar el plan antes de cambios grandes; pedir confirmación para avanzar de día.
- Citar archivos con su ruta y, cuando aplique, el ID `CCIP-NNN` o `DIF-NNN`.
