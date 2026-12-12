# Contexto del agente — buckshot-tracker-pro

Calculadora de probabilidades para Buckshot Roulette: lleva la cuenta de las balas reales y de fogueo y muestra las chances del próximo disparo (ver `README.md`).

**Stack:** React 18 + Vite 6 + TypeScript 5 + Tailwind 3.4 (versiones de `package.json`)
**Dueño:** personal

> La metodología completa todavía no está instalada acá (plantilla: `guarnold-hub/base-proyectos/`).
> Hasta entonces, este archivo y `README.md` son todo el contexto del repo.

## Estructura y comandos

- El código está en la raíz del repo, no en `src/`: `App.tsx`, `index.tsx`, `types.ts` y `components/` (`SetupForm`, `SlotCard`, `StatusBoard`, `HistoryLog`, `BrandFooter`).
- `npm run dev` · `npm run build` (`tsc && vite build`) · `npm run preview`. No hay linter ni tests configurados: «listo» = el build pasa.

## Reglas duras

- **Git**: el agente commitea en `dev`. `main` es producción: entra solo por PR desde `dev` y el merge lo autoriza el owner. Nunca un commit directo a `main`. El agente no hace `git push` a `main`, ni a `dev` sin que el owner lo pida o el flujo lo necesite; el owner pushea por su cuenta (no se le recuerda, y antes de afirmar `ahead`/`behind` se hace `git fetch`).
- **PR**: se abre solo cuando el owner pide el merge y lo siguiente es mergearlo. Un PR abierto corre GitHub Actions en cada push a `dev` y los minutos son limitados: un PR que queda esperando los gasta sin motivo. No se abre «para ir adelantando» ni «para que quede listo».
- Staging explícito: `git add <archivo>`, nunca `git add -A` ni `git add .`.
- **Listo** = compila + lint limpio (donde esté configurado) + tests en verde (donde existan), ejecutados de verdad. Si algo falla, se reporta la salida real. Nunca `--no-verify` para esquivar un hook.
- **Docker corre en el server, no en esta PC.** La base local de Supabase se usa con `supa <cmd>` (mismos argumentos que `supabase`); nunca `supabase start`, `npx supabase`, `docker exec` local ni Docker Desktop.
- **Tareas**: todas en GuarNote, por el MCP `guarnote`, con el `project_id` de este repo en **cada** llamada (sección «Tareas → GuarNote»). Las carga la sesión principal; un subagente devuelve los pendientes en su informe. Si el MCP falla, se anota en `.borrador-guarnote.md` y se sigue trabajando.
- **Plan primero** para cualquier cambio no trivial: toca la base, permisos, varios archivos o cambia comportamiento.
- **Agentes de verificación** (buscar huecos o contradicciones): preguntar al owner solo antes de un barrido grande o caro (muchos agentes, Ultracode, workflow grande). Revisiones normales: sin preguntar.
- **Autonomía**: terminar el trabajo hasta que quede bien; no preguntar «¿sigo?» ni pedir permiso para lo básico; preguntar solo decisiones reales.
- Todo lo propio, en español.

Detalle de la forma de trabajo, en el hub (repo hermano `guarnold-hub`; si no está en esta máquina, alcanzan las reglas de este archivo): `guarnold-hub/base-proyectos/docs/reglas-de-trabajo.md`, `guarnold-hub/base-proyectos/docs/guides/tareas-en-guarnote.md`, `guarnold-hub/base-proyectos/docs/principles/trabajo-con-varios-agentes.md` y `guarnold-hub/docs/docker-en-el-server.md`.

## Contexto

- Vive en `D:/Repositorios_GitHub/personal/buckshot-tracker-pro`, dentro de un contenedor de repos independientes; el `AGENTS.md` de esa raíz explica el conjunto.
- Reglas genéricas del owner: `guarnold-hub/.claude/memory/MEMORY.md` (índice; se abre solo el tema que la tarea necesita). Si el hub no está en esta máquina, este archivo alcanza solo.
- Qué hace el proyecto: `README.md`.

## Tareas → GuarNote

Proyecto en GuarNote: Buckshot Tracker Pro
`project_id`: `0070797e-12a3-4b10-b02c-a59f9fa2b110`

Las tareas, los pendientes y su estado viven en GuarNote y se leen y escriben con su MCP (`mcp__guarnote__*`). No se crean `TODO.md` de pendientes ni archivos en `.agents/tasks/` (los que haya son historial de solo lectura).

Cómo se usa:
1. El `project_id` de arriba se pasa en **cada** llamada (`list_tasks`, `get_task`, `create_task`, `update_task`, `add_task_comment`). El token cubre toda la cuenta: sin `project_id` la llamada falla. Si el id no sirve, `list_projects` y buscar el título exacto.
2. Los estados son `planning`, `todo`, `doing`, `qa`, `done` y `canceled`. `in_progress`, `partial` y `blocked` no son estados: son el prefijo del comentario que se agrega en cada transición.
3. El número lo asigna la base. `#2026-0123` es `task_number: 123`.

Quién carga: la sesión principal. Un subagente no carga tareas por su cuenta: devuelve los pendientes en su informe. Solo lo hace si el pedido se lo indica y trae el `project_id`.

Si el MCP no responde: anotar en `.borrador-guarnote.md` (excluido en `.git/info/exclude`), seguir trabajando y avisar al owner. Cuando vuelve, se cargan las tareas y se borra el archivo.

Al cerrar un trabajo, los pendientes importantes se cargan con `create_task` sin preguntar y se avisan los números.

Formato, estados y flujo completos: `guarnold-hub/base-proyectos/docs/guides/tareas-en-guarnote.md` (solo en el hub).

## Memoria

Lo útil solo en este repo se anota en este archivo, versionado con el código. Lo útil en cualquier proyecto va al hub.
