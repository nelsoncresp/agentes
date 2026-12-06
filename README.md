# Agent Kit — Plantilla Multiagente Reutilizable (OpenCode + Claude Code)

Motor agnóstico al negocio: ningún agente tiene reglas quemadas de un solo proyecto. Todo contexto proviene de `DOMAIN.md` y `memory/HOT_CONTEXT.md`.

## Cómo usar este repo en un proyecto NUEVO

1. Crea el proyecto desde este repo como **GitHub Template** o clónalo:
   ```bash
   git clone <url-de-este-repo> mi-nuevo-proyecto
   ```
2. Ejecuta `/bologna`: cuestionario interactivo que rellena `DOMAIN.md` (nombre, misión, usuarios, stack, entidades, reglas críticas), reinicia la memoria y prepara las carpetas del stack elegido. También puedes editar `DOMAIN.md` a mano.
3. Mientras `DOMAIN.md` contenga `POR DEFINIR`, cualquier tarea redirige a `/bologna` (Regla 0 en `AGENTS.md`): ningún agente trabaja con suposiciones.

## Cómo adaptarlo a un proyecto VIEJO (existente)

1. Copia `AGENTS.md`, `CLAUDE.md`, `DOMAIN.md`, `WORKFLOW_STATE.md`, `rules/`, `memory/`, `.opencode/` y `.claude/` a la raíz del proyecto existente.
2. En `DOMAIN.md`, deja en `POR DEFINIR` los campos de negocio y ejecuta `/bologna` indicando *"analiza el repo actual y completa DOMAIN.md según el stack existente"*.
3. Activa en `DOMAIN.md` (`## Skills Activas`) solo las reglas que correspondan al stack real (ej. `rules/core-clean.md`, `rules/security-audit.md`, etc.).

## Ciclo iterativo (estilo Husky + Security Audit)

Cada iteración sigue un bucle **Acción → Experto Especializado → Estado (`WORKFLOW_STATE.md`)**:
```
/milano  -> diseña flujo UI/UX y criterios de aceptación (DESIGN.md + WORKFLOW_STATE.md)
/torino  -> implementa la spec mínima y funcional
/verona  -> smoke test E2E rápido contra el entorno real (SMOKE_PASS / SMOKE_FAIL)
/venezia -> poda AI-Slop y aplica Clean Code estricto
/roma    -> ejecuta QA real + auditoría multifase (rules/security-audit.md)
/firenze -> compacta la memoria (máx. 60 líneas) y cierra la tarea
```

Regla: máximo 3 iteraciones entre @torino, @venezia y @roma antes de escalar al humano.

## Compatibilidad con Claude Code

- `CLAUDE.md` es copia exacta de `AGENTS.md` (lectura automática al iniciar sesión).
- `.claude/agents/` contiene copias exactas de los 6 subagentes definidos en `.opencode/agents/`.

## Estructura

```
AGENTS.md / CLAUDE.md      Constitución estricta (Clean Code + escuadrón)
DOMAIN.md                  Único archivo editable al clonar
WORKFLOW_STATE.md          Pizarra de contratos entre agentes
DESIGN.md                  Sistema visual (@milano)
opencode.json              Comandos slash (/bologna, /milano, ...)
memory/HOT_CONTEXT.md      Memoria caliente (máx. 60 líneas)
memory/ARCHITECTURE_LOG.md ADRs (máx. 3 líneas por decisión)
memory/sessions/           Archivo de sesiones cerradas
.opencode/agents/          Subagentes OpenCode
.claude/agents/            Subagentes Claude Code
```
