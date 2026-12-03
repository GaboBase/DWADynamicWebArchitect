# Manual técnico y documental: Dynamic Web Architect

**Fuente revisada:** `D:\CODESPACES\DWAdynamic-web-architect`  
**Corte:** 2026-12-03  
**Versión de paquete declarada:** `2.0.0`  
**Git observado:** rama `main`, HEAD `c31995e6f047b4ee51256260f37a5d459c8b5dcd`, igual al último commit `main` consultado en GitHub. Ese commit modifica la SPA documental. `git status --short` falla en el entorno de lectura («must be run in a work tree»), por lo que limpieza del working tree no es determinable.  
**Pruebas/build/instalación:** no ejecutados para este manual.

## 1. Propósito y límites

Dynamic Web Architect (DWA) es un sistema determinista para clasificar proyectos web, seleccionar una arquitectura mínima suficiente, ubicar y promover archivos, auditar dependencias y planificar migraciones estructurales. Se distribuye como skill, plugin, CLI CommonJS y servidor MCP stdio sin dependencias npm de producción declaradas. Declara compatibilidad con Node.js `>=18` y cinco targets de distribución.

DWA es dueño del plano de arquitectura de archivos, límites DAG, convenciones de nombres y ciclo de vida de archivos. Su `sync` arquitectónico concilia un manifiesto de arquitectura y `ARCHITECTURE.md`; `sync:global` copia una instalación local del plugin. **Ninguna de esas dos operaciones significa sincronizar una versión con GitHub.**

## 2. Contratos arquitectónicos

### Seis patrones

| Patrón | Uso principal documentado |
|---|---|
| `classic-by-type` | Sitios estáticos y pequeños; evitar sobrearquitectura. |
| `atomic-design` | Sistemas de diseño y bibliotecas de UI. |
| `feature-driven-screaming` | Apps con dominios y funcionalidades de negocio diferenciados. |
| `hexagonal-clean` | APIs, workers y servicios con dominio aislado de infraestructura. |
| `modular-monolith-fullstack` | Aplicaciones fullstack en módulos de dominio, sin crear microservicios por defecto. |
| `monorepo-workspaces` | Múltiples apps y paquetes con topología de workspace explícita. |

La clasificación considera seis ejes: presentación; complejidad de dominio; datos/estado; seguridad y regulación; escala multi-app; autonomía de backend. La documentación anuncia 14 frameworks/stacks y perfiles verticales; esos números son declarativos en este manual, no recuentos dinámicos comprobados.

### DAG, nombres y límites

La regla general es dependencia descendente. En `feature-driven-screaming`, el routing shell delega a features; estas dependen de `shared`/`core`; `shared` no importa módulos internos y `core` no importa features/app. Features hermanas no deben importar sus archivos internos. En Hexagonal, `interfaces -> application -> domain`, con infraestructura separada y dominio sin frameworks/ORM/HTTP.

Las reglas recomiendan directorios `kebab-case`, componentes UI `PascalCase`, hooks `useCamelCase`, sufijos semánticos y aliases `@/*`. Restringen barrels a APIs públicas de feature/paquete, señalan carpetas genéricas y usan un umbral configurable de archivos sueltos. Las reglas de IA, servidor, bases de datos y secretos buscan bloquear imports server-only desde componentes `"use client"`.

### Manifiesto canónico

`schemas/architecture-manifest.schema.json` usa JSON Schema Draft 2020-12. Requiere versión de esquema, proyecto, patrón, nivel de complejidad, stack, aliases, fronteras, reglas de import, convenciones, política de barrels y límite de archivos sueltos. Puede declarar scores, routing shell, perfil de seguridad, promoción, features, topología de workspace, evolución y metadata con checksum/health score.

El manifiesto es un contrato estructural de arquitectura. **No concede permisos del filesystem, Git, host o despliegue**. La validación del esquema tampoco prueba que una recomendación describa fielmente el proyecto ni que el linter haya ejecutado.

## 3. Arquitectura del repositorio

El código del paquete declara un DAG propio de cuatro features sobre `src/core`:

- `src/core/`: constantes, clasificación, lectura JSONC, convenciones de nombres y parser estático de imports/aliases.
- `src/features/scaffolding/`: construcción del manifiesto, árbol y documentación de arquitectura; escritura de scaffolding cuando se aplica.
- `src/features/routing/`: colocación y promoción, incluyendo cálculo/reemplazo de imports.
- `src/features/auditing/`: lint de límites, ciclos, naming, barrels, densidad y fugas cliente/servidor.
- `src/features/evolution/`: sincronización del manifiesto/documentación y evaluación de migración.
- `src/index.cjs`: fachada CommonJS pública.
- `bin/dwa.cjs`: CLI.
- `src/mcp/server.cjs`: servidor MCP JSON-RPC sobre stdio.
- `scripts/dwa-boundary-guard.cjs`: hook PostToolUse.
- `skills/dynamic-web-architect/`: skill canónica, referencias, ejemplos y runner alternativo.

La arquitectura del propio proyecto declara `feature-driven-screaming`, nivel alto y las cuatro features anteriores. Su `ARCHITECTURE.md` identifica `architecture-manifest.json` como fuente de verdad y preserva notas humanas bajo `<!-- DWA:CUSTOM_NOTES_START -->`.

## 4. Interfaz y efectos

### CLI declarado

Comandos: `classify`, `init`, `place-file`, `promote`, `audit`, `sync`, `migrate`, `diagram`.

| Operación | Efecto de fuente observado |
|---|---|
| `classify`, `place-file`, `audit`, `migrate`, `diagram` | Lectura/cálculo y salida, según documentación y fachada. |
| `init` | Preview por defecto; `--apply` escribe scaffolding/manifiesto/documentación. |
| `promote` | Preview por defecto; `--apply` mueve/promueve archivo y reescribe imports. |
| `sync` | **Escribe por defecto**; `--dry-run` solicita preview. `src/features/evolution/syncer.cjs` guarda el manifiesto y, si se entrega un renderer, también `ARCHITECTURE.md`. |
| `npm run sync:global` | **Escritura de instalación** a `~/.gemini/config/plugins/dynamic-web-architect/`; el script elimina con `fs.rmSync(..., {recursive:true, force:true})` cada subárbol incluido que ya exista antes de copiar la fuente. |

El nombre `sync` se usa para propósitos distintos. El comando de arquitectura no compara ni descarga la rama GitHub; el script global no actualiza el repositorio Git y puede borrar archivos del destino dentro de sus rutas incluidas.

### Servidor MCP

`src/mcp/server.cjs` registra seis herramientas con anotaciones read-only: `dwa_classify`, `dwa_place_file`, `dwa_audit`, `dwa_promote_preview`, `dwa_migrate_check` y `dwa_diagram`. Declara además el recurso `dwa://schema/architecture-manifest.json`. No encontré un tool MCP `dwa_sync`; el acceso MCP al `promote` es preview. La mutación explícita queda en el CLI con `--apply` o en el proceso de sync global.

El hook PostToolUse ejecuta la guardia de fronteras en modo no destructivo según `hooks.json` y sus condiciones de configuración. Su presencia declarada no demuestra que un host concreto haya cargado o ejecutado el hook.

## 5. Interoperabilidad y hosts

Los paquetes describen compatibilidad para Antigravity, OpenCode, Gemini CLI, Codex, ChatGPT y VS Code/Copilot. El generador enumera cinco targets: `antigravity`, `gemini-cli`, `openai-chatgpt`, `opencode` y `vscode-codex`. Los adaptadores incluyen manifiestos, instrucciones, comandos, reglas y configuración MCP propia de cada host.

La guía para ChatGPT declara que el host web no ejecuta CLIs locales salvo que se aporten archivos y una herramienta de ejecución apropiada. Esto es una limitación documentada, no una afirmación sobre todo modo o producto de ChatGPT. Los paquetes y los pasos de instalación del handoff no prueban que un host haya aceptado el plugin ni que un MCP esté conectado.

Las sinergias descritas asignan DWA a arquitectura del filesystem y límites DAG; IntentOrbit a fines/medios y diagnóstico de sobreingeniería; KDE a conocimiento/grafos; Omni Engine V5 a capacidades web y salidas posteriores. El documento de sinergias menciona IntentOrbit `v3.0`, mientras la fuente IntentOrbit revisada en este ecosistema declara `3.2.0`; actualizar o fechar esa referencia. Los cruces son documentación declarativa, no dispatch automático.

## 6. Índice exhaustivo de documentación fuente

Se revisaron los 24 Markdown rastreados y la SPA HTML generada. La SPA embebe nueve documentos Markdown; comparación textual estática con los nueve archivos locales dio cero diferencias tras normalizar finales de línea. La SPA no representa toda la documentación.

| Fuente | Función |
|---|---|
| `README.md` | Capacidades, comandos, instalación, MCP, hook, targets y comandos de verificación. |
| `ARCHITECTURE.md` | Perfil DAG del propio DWA, features activas, reglas y sección reservada para notas ADR. |
| `MULTI_HOST_HANDOFF.md` | Runtime, herramienta/recurso MCP, targets, permisos y comandos por host. |
| `rules/AGENTS.md` | Guardrails de arquitectura, source-of-truth-first, read-only por defecto y límites de escritura. |
| `agents/dwa-master.md` | Rol de agente maestro y enrutamiento a herramientas MCP/CLI. |
| `skills/dynamic-web-architect/SKILL.md` | Protocolo canónico, decisiones de patrón, fases, salida y validación. |
| `skills/dynamic-web-architect/references/decision-matrix.md` | Seis ejes, seis patrones y reglas del routing shell por framework. |
| `skills/dynamic-web-architect/references/dynamic-operations.md` | Reglas para colocación/promoción, hallazgos del audit, sync y guardarraíl de migración. |
| `skills/dynamic-web-architect/references/ecosystem-synergies.md` | Propiedad funcional e interoperabilidad declaradas con KDE, IntentOrbit, Omni V5 y Gemini API. |
| `skills/dynamic-web-architect/references/multi-host-activation.md` | Activación/instalación en Antigravity, Codex, ChatGPT y VS Code. |
| `skills/dynamic-web-architect/references/naming-and-dag-rules.md` | Nombres, DAG, barrels, alias JSONC y límites server-only. |
| `skills/dynamic-web-architect/examples/scenarios-walkthrough.md` | Ejemplos de clasificación, colocación y promoción; ilustrativos, no resultados reales de este audit. |
| `docs/README.md` | Índice documental del proyecto. |
| `docs/01-architecture-and-dag.md` | Invariantes DAG y seguridad. |
| `docs/02-adapters-and-hooks.md` | Herramientas MCP, hook y targets. |
| `docs/03-quickstart-and-cli.md` | Quickstart y comandos principales. |
| `docs/TOOL_SPECIFICATION.md` | Especificación extensa de patrones, componentes, contratos y distribución. |
| `portable-adapters/README.md` | Matriz general de seis hosts/adaptadores. |
| `portable-adapters/antigravity/AGENTS_SNIPPET.md` | Reglas que se pueden incorporar al contexto de Antigravity. |
| `portable-adapters/chatgpt/GPT_INSTRUCTIONS.md` | Instrucciones prompt-native para Custom GPT/Project. |
| `portable-adapters/codex/CODEX_GUIDE.md` | Instalación/uso local en Codex. |
| `.github/instructions/dynamic-web-architect.instructions.md` | Instrucciones para rutas de workspace VS Code. |
| `.github/prompts/dynamic-web-architect.prompt.md` | Prompt/entrada de comandos Copilot. |
| `.github/skills/dynamic-web-architect/SKILL.md` | Adaptador de skill para VS Code; duplica parte del flujo canónico. |
| `docs/dwa-docs-spa.html` | SPA offline derivada con nueve documentos fuente embebidos. |

Además hay dos manifiestos JSON de ejemplo (`hexagonal-api-manifest.json`, `saas-nextjs-manifest.json`) que sirven como fixtures ilustrativos; no son especificaciones ni pruebas de proyectos reales.

## 7. Hallazgos y recomendaciones

### Mayor — sync global potencialmente destructivo

`scripts/sync-global-plugin.cjs` borra recursivamente cada subdirectorio/ruta incluida ya existente antes de copiar. La documentación de raíz lo presenta como instalación rápida, sin destacar claramente que archivos propios del destino dentro de esas rutas se eliminan. Antes de emplearlo, se recomienda añadir previsualización de diferencias, respaldo y copia aditiva o una política explícita para archivos destino. No ejecuté el script.

### Mayor — `sync` arquitectónico escribe por defecto

La skill distingue previews en otras operaciones, pero el `sync` CLI establece `apply: !flags['dry-run']`; por tanto, `dwa sync <dir>` modifica `architecture-manifest.json` y posiblemente `ARCHITECTURE.md` salvo `--dry-run`. La guía de uso debería poner este efecto junto al comando, no inferirlo del alias “Documentation Governance”. La función de sync no es sincronización de plugin/GitHub.

### Menor — referencia de versión en sinergias

`ecosystem-synergies.md` usa IntentOrbit `v3.0`; la fuente IntentOrbit de este alcance declara versión `3.2.0`. La referencia puede ser histórica, pero no está fechada ni marcada como tal.

### Cobertura de documentos combinados

La SPA integra nueve de los 24 Markdown rastreados y coincide con esas fuentes. No embebe el skill ni sus cinco referencias, los adaptadores portables, reglas/agent o ejemplos. Conviene describirla como índice/documentación seleccionada, no como copia completa del repo.

### No verificado

- `git status` actual del directorio fuente, por error de Git/worktree en este host.
- Ejecución del CLI, pruebas, schema validator, hook, construcción de targets o instalación en Antigravity/Codex/ChatGPT/VS Code.
- Igualdad de todos los archivos de cada target generado o instalado con la fuente.

## 8. Operación correcta recomendada

1. Consultar primero el manifiesto y `ARCHITECTURE.md` del proyecto que se va a analizar; son datos del proyecto, no autorización.
2. Para clasificación, placement, auditoría o evaluación de patrón, escoger CLI local o MCP real según disponibilidad verificada. El MCP cubre análisis/previews, no sync mutativo.
3. Mantener preview: `init`, `place-file` y `promote` no aplican cambios sin `--apply`; `sync` necesita `--dry-run` para no escribir.
4. Tratar `sync:global` aparte: revisar exactamente el destino y sus archivos exclusivos antes de autorizar la sustitución; no extrapolar ese script a sincronización con GitHub.
5. Para emitir una afirmación sobre el host, validar el paquete final y después leerlo desde el destino/host. Un manifiesto, un paquete generado o un valor `PASS` local no prueba la carga del plugin en una sesión externa.

## 9. Fuentes canónicas

La autoridad del flujo es `skills/dynamic-web-architect/SKILL.md`; las reglas de proyecto están en `rules/AGENTS.md`; el esquema canónico es `schemas/architecture-manifest.schema.json`; la fachada pública está en `src/index.cjs`; la ejecución se distribuye entre `bin/dwa.cjs`, `src/mcp/server.cjs` y los módulos `src/core/` / `src/features/`. La documentación repetida en `.github/`, adaptadores y SPA sirve para cada host, pero no debe convertirse en una fuente de verdad paralela.
