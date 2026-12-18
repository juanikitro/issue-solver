# issue-solver

Delegate one GitHub issue to Codex or Claude Code. Target a merge-ready PR with linked evidence, never an automatic merge.

## Install once for both tools

Review the revision before installing. From the root of a trusted local clone on Linux or macOS:

```sh
mkdir -p "$HOME/.agents/skills" "$HOME/.claude/skills"
ln -sT "$PWD/issue-solver" "$HOME/.agents/skills/issue-solver"
ln -sT "$PWD/issue-solver" "$HOME/.claude/skills/issue-solver"
```

These commands require GNU ln. They refuse to replace an existing entry. With BSD ln, check that both destinations are absent and use ln -s instead. Keep the clone in place. Both links follow the same file, including uncommitted edits. Pin a reviewed commit for stable use. Do not install a second Codex copy. To remove, unlink only links you verified point to this clone.

Start a new session in the target repository. Check the skill picker, then try:

- Codex: `$issue-solver 42`
- Claude Code: `/issue-solver https://github.com/OWNER/REPO/issues/42`
- Natural language: “Resume OWNER/REPO#42. Keep changes local and draft the issue update.”

Use an already authorized GitHub integration. The skill grants no permissions, runs no daemon and cannot restore missing credentials. To permit a tracker update, explicitly authorize commenting on that issue through the selected account. Publishing code is separate.

## What to expect

For example: “Empty input now returns the documented validation error (regression test failed before and passed after). Existing valid requests still pass. Browser check blocked by missing fixture. Local only; independent review pending.” This is an illustrative partial report, not a test result.

Resume with the same identifier and checkout. Keep a durable handoff in the host's existing task record for interrupted work. Without a record or access to the previous diff, a new session may need to reconstruct progress.

## Why a skill rather than another framework?

| Reference | Reuse | Avoid imposing |
| --- | --- | --- |
| [Gentle AI](https://github.com/Gentleman-Programming/gentle-ai) | Host routing, memory and review controls | A second scheduler or review switch |
| [Superpowers](https://github.com/obra/superpowers) | Reproduction, test-first work and verification | A design ceremony for routine fixes |
| [Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin) | Persist reusable lessons near the work | A second knowledge base |
| [Spec Kit](https://github.com/github/spec-kit) | Observable criteria before implementation | Project scaffolding for every issue |
| [claude-plan](https://github.com/sergei-gaponik/claude-plan) | Separate author and critic | Mandatory cross-provider execution or open-ended loops |

These are comparisons, not runtime dependencies. With Gentle AI, use CodeGraph for mapping, Engram for scoped recovery and native risk rules for independent checks. In Orca, use the configured browser route. Without those tools, use permitted repository search, existing task notes and available reviewers. Report capability gaps. A prompt cannot enforce permissions, guarantee independent review or provide exactly-once remote writes.

See [evaluation protocol](evals/README.md), [scenario checks](SCENARIOS.md) and the [runtime instructions](issue-solver/SKILL.md).

When delegation requests `gpt-6.1-luna` and the runtime lacks that model, use `gpt-6-luna` for the same job. This does not change other model assignments or bypass consent.

## v1.1 · Contrato de entrega

El responsable técnico elige las perspectivas necesarias, no un equipo fijo.
Consulta [criterio técnico](issue-solver/references/judgment.md) y
[condiciones de entrega](issue-solver/references/delivery.md).
El resultado por defecto es un PR listo para mergear, con seguimiento breve
en español, documentación versionada y evidencia que se pueda consultar sin
levantar el entorno. Un PR con aprobación obligatoria pendiente no está listo.

Ejemplo de alcance explícito para un repositorio ya seleccionado:

> Resuelve #42. Con mi sesión de GitHub autorizada, actualiza tu comentario de
> seguimiento, publica una rama de tarea nueva, crea el PR hacia development
> y adjunta evidencia saneada al PR. No hagas merge ni cierres el issue.

Ajusta el destino y los permisos al proyecto. La skill no instala herramientas,
no evita controles ni garantiza que GitHub permita todas las operaciones.

## v1.2 · Decisiones y tablero

Prioriza la solución estable con mejor coste total y pruebas que detecten fallos distintos.
Con permiso de edición del proyecto, sigue los [estados reales del tablero](issue-solver/references/delivery.md):
inicio de implementación → en progreso, PR → revisión si existe y merge final confirmado → por probar.
Si el merge ocurre después de la sesión, vuelve a invocar la skill con el mismo issue para reconciliarlo, salvo que ya exista una automatización. No instala un servicio permanente.

## v1.3 · Orquestación adaptativa

El responsable técnico resuelve directamente lo acotado, delega por un motivo
concreto y verifica el resultado real. Si algo falla, distingue un problema del
entorno de una brecha de capacidad. Puede recuperar una tarea o reasignar solo
la parte pendiente dentro de las reglas existentes. No agrega un enrutador ni
modifica la configuración de modelos. Ver [criterios de intervención](issue-solver/references/judgment.md#orquestación-adaptativa).
