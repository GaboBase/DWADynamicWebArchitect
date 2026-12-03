# Dynamic Web Architect (DWA v2.0) — Documentación

Índice de documentación técnica y operativa de **Dynamic Web Architect**.

## Documentos de Raíz

- [README.md](../README.md) — Capacidades principales, CLI (`classify`, `init`, `place-file`, `audit`, `promote`, `sync`, `migrate`, `diagram`), MCP y verificación.
- [MULTI_HOST_HANDOFF.md](../MULTI_HOST_HANDOFF.md) — Instalación y empaquetado multi-host (`antigravity`, `gemini-cli`, `openai-chatgpt`, `opencode`, `vscode-codex`).
- [rules/AGENTS.md](../rules/AGENTS.md) — Reglas de gobernanza arquitectónica.
- [ARCHITECTURE.md](../ARCHITECTURE.md) — Arquitectura propia del repositorio DWA.

- [REPOSITORY-REFERENCE.md](REPOSITORY-REFERENCE.md) — Manual técnico: Inventario documental, arquitectura, CLI/MCP, efectos de sync y distribución.

## Guías Modulares (`docs/`)

| Documento | Propósito |
|---|---|
| [01-architecture-and-dag.md](01-architecture-and-dag.md) | Invariantes DAG unidireccionales, co-localización, promoción compartida y seguridad. |
| [TOOL_SPECIFICATION.md](TOOL_SPECIFICATION.md) | Especificación técnica de herramientas, comandos CLI y contratos de salida. |
| [02-adapters-and-hooks.md](02-adapters-and-hooks.md) | Adaptadores portables, 6 herramientas MCP `dwa_*` y hook `PostToolUse` (`hooks.json`). |
| [03-quickstart-and-cli.md](03-quickstart-and-cli.md) | Quickstart del CLI `bin/dwa.cjs`, servidor MCP y validación local. |
| [dwa-docs-spa.html](dwa-docs-spa.html) | Versión documental combinada e interactiva (HTML offline autocontenido). |
