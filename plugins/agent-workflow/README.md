# agent-workflow

Skills del flujo de trabajo con agentes.

## Install

```bash
/plugin marketplace add spulido99/claude-toolkit
/plugin install agent-workflow@spuli-plugins
```

## Skills

- `integrar-ticket` — aterriza un ticket terminado en la rama de integración del proyecto (`agent-development-<desarrollador>`): PR del ticket, merge de la rama de integración en la del ticket, pruebas locales sobre ese resultado, squash, cierre explícito del issue y verificación del PR de promoción a la rama por defecto. Si algo falla lo deja como pendiente para el desarrollador y no resuelve nada a ciegas. Se invoca con `/agent-workflow:integrar-ticket <issue> [rama-de-integración]`.
