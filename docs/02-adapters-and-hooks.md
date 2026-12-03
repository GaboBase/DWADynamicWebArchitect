# Adaptadores Multi-Host, Servidor MCP y Boundary Guard

## 1. Servidor MCP (`src/mcp/server.cjs`) — 6 Herramientas

| Herramienta | Propósito |
|---|---|
| `dwa_classify` | Clasifica contexto de proyecto contra 6 patrones canónicos y 14 frameworks. |
| `dwa_place_file` | Asigna ruta canónica normalizada y revisa impacto en barriles. |
| `dwa_audit` | Ejecuta el linter estático DAG con Health Score (0–100). |
| `dwa_promote_preview` | Previsualiza promoción a `src/shared/` o `src/core/` sin mutar archivos. |
| `dwa_migrate_check` | Evalúa migración evolutiva bajo el Guardarraíl de Costo de Transición. |
| `dwa_diagram` | Genera proyecciones de arquitectura del proyecto. |

## 2. Hook `PostToolUse` (`hooks.json`)

`hooks.json` registra `dwa-boundary-guard` (`PostToolUse` sobre `write_to_file`, `replace_file_content`, `multi_replace_file_content`, `edit_file`, `write_file`), ejecutando `node scripts/dwa-boundary-guard.cjs` con timeout de 5s en modo de solo lectura cuando `architecture-manifest.json` existe o `DWA_BOUNDARY_GUARD=1`.

## 3. Adaptadores Portables y Targets

- `portable-adapters/` provee guías para `antigravity`, `chatgpt`, `codex` y `vscode`.
- `npm run build:targets` (`scripts/build-host-packages.cjs`) construye `dist/targets/{antigravity,gemini-cli,openai-chatgpt,opencode,vscode-codex}` y `npm run validate:packages` (`scripts/validate-packages.cjs`) valida su integridad.
