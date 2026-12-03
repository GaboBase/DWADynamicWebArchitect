# 03 — Quickstart, CLI (`bin/dwa.cjs`) y Validación

## Comandos Principales del CLI

El CLI determinista `bin/dwa.cjs` expone los siguientes flujos:
- `classify` — Clasifica la topología del proyecto web.
- `init` — Inicializa estructura y manifiesto (`architecture-manifest.json`).
- `place-file` — Determina la ruta exacta de colocación según patrón y fronteras DAG.
- `audit` — Ejecuta auditoría estructural DAG sin mutar archivos.
- `promote` — Previsualiza/ejecuta promoción de código compartido (`>= 2` features).
- `sync` / `migrate` — Sincroniza contratos y evalúa migraciones evolutivas.
- `diagram` — Genera representación estructural del grafo de módulos.

## Herramientas MCP (`dwa_*`) y Seguridad

El servidor MCP `dwa` expone 6 herramientas de solo lectura/análisis (`dwa_classify`, `dwa_place_file`, `dwa_audit`, `dwa_promote_preview`, `dwa_migrate_check`, `dwa_diagram`). Las auditorías son de solo lectura por defecto y no modifican el disco sin autorización expresa.

## Verificación Local

```powershell
npm.cmd test
npm.cmd run validate
npm.cmd run validate:packages
```
