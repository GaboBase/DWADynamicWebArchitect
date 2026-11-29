# Dynamic Web Architect (DWA v2.0) — Multi-Host Operational Handoff

Operational setup, MCP wiring, CLI usage, plugin/permission management, and verification guide for **OpenAI Codex / ChatGPT**, **Claude Code**, **OpenCode**, **Gemini CLI**, **VS Code / GitHub Copilot**, and **Antigravity**.

## 1. Plugin Architecture & Runtime Components

- **Dual Manifests**: `plugin.json` (Antigravity / `agent-plugins.org/1.0.0` with `assets/logo.svg` and `suggestedPrompts`) and `.codex-plugin/plugin.json` (OpenAI Codex).
- **Canonical Skill**: `skills/dynamic-web-architect/SKILL.md` (with references, examples, and `skills/dynamic-web-architect/scripts/dwa-runner.cjs`).
- **Governing Master Agent**: `agents/dwa-master.md` (`subagent: true`, `model: inherit`).
- **Governing Rules**: `rules/AGENTS.md` (plain Markdown, no YAML frontmatter, `<= 24,000` bytes).
- **Deterministic CLI**: `bin/dwa.cjs` (`classify`, `init`, `place-file`, `promote`, `audit`, `sync`, `migrate`, `diagram`).
- **Zero-Dependency Stdio MCP Server (`dwa`)**: `src/mcp/server.cjs` (read-only/preview by default).
- **Safe `PostToolUse` Boundary Guard**: `hooks.json` -> `scripts/dwa-boundary-guard.cjs` (strictly read-only, exits `0`, inert on non-DWA workspaces lacking `architecture-manifest.json`, opt-out via `DWA_HOOK_DISABLED=1` or `DWA_BOUNDARY_GUARD=0`, opt-in override via `DWA_BOUNDARY_GUARD=1`).

## 2. MCP Tools (`serverKey`: `dwa`) & Resource

All exposed MCP tools use `snake_case`, are read-only/preview by default, and satisfy `^[a-zA-Z0-9_-]{1,64}$`:

| Tool | Behavior |
| :--- | :--- |
| `dwa_classify` | 6-axis complexity scoring, framework & pattern selection |
| `dwa_place_file` | Canonical path, naming normalization, barrel impact (`apply: false`) |
| `dwa_audit` | DAG, cycle, naming, barrel, density & AI/server leak linter |
| `dwa_promote_preview` | Shared-coupling promotion preview with import rewrites (`apply: false`) |
| `dwa_migrate_check` | Transition Cost Guardrail evaluation (`Strategic Value` vs `Transition Cost`) |
| `dwa_diagram` | Mermaid DAG topology from manifest or classified preview |

Exposed MCP resource: `dwa://schema/architecture-manifest.json` (`schemas/architecture-manifest.schema.json`).

## 3. Host Setup Matrix (`dist/targets/`)

Build self-contained multi-host targets via `npm run build:targets` (`node scripts/build-host-packages.cjs`):

| Host / Environment | Generated Target | Native Config & Entrypoints | Install / Registration |
| :--- | :--- | :--- | :--- |
| **OpenAI Codex / ChatGPT (`codex` / `gpt`)** | `dist/targets/vscode-codex/` | `.codex-plugin/plugin.json`, `.mcp.json` (`node ./src/mcp/server.cjs`), `AGENTS.md` | Copy/install target or run `codex mcp add dwa -- node <TARGET_OR_REPO>/src/mcp/server.cjs`. |
| **Claude Code (`claude`)** | `dist/targets/vscode-codex/` or repo root | `AGENTS.md`, `.mcp.json` (`mcpServers.dwa`) | Point `.mcp.json` or run `claude mcp add dwa -- node <TARGET_OR_REPO>/src/mcp/server.cjs`. |
| **OpenCode** | `dist/targets/opencode/` | `opencode.json` (`mcp.dwa`), `.opencode/`, `AGENTS.md`, `.agents/skills/` | Open target or copy `opencode.json`, `.opencode/`, `AGENTS.md`, `.agents/skills/` into project. |
| **Gemini CLI** | `dist/targets/gemini-cli/` | `gemini-extension.json` (`${extensionPath}/src/mcp/server.cjs`), `GEMINI.md`, `commands/dwa.toml` | Run `gemini extensions install <PATH_TO_TARGET>` or link target directory. |
| **VS Code / GitHub Copilot** | `dist/targets/vscode-codex/` | `.vscode/mcp.json` (`${workspaceFolder}/src/mcp/server.cjs`), `.vscode/tasks.json`, `.github/` | Open target or merge `.vscode/mcp.json` and `.github/` into workspace. |
| **Antigravity** | `dist/targets/antigravity/` | `plugin.json`, `mcp_config.json` (`${PLUGIN_ROOT}/src/mcp/server.cjs`), `hooks.json`, `agents/`, `rules/`, `skills/` | Run `agy plugin validate --strict dist/targets/antigravity` then `agy plugin install dist/targets/antigravity`. |

## 4. Plugin & Permission Management (All Hosts)

- **Read-Only Default & Mutation Gate**: All `dwa_*` MCP tools execute read-only (`apply: false`). Disk writes via `node bin/dwa.cjs ... --apply` require explicit user authorization.
- **Antigravity (`agy plugin`)**: `agy plugin list [--json]`, `agy plugin validate --strict dist\targets\antigravity`, `agy plugin install <target>`, `agy plugin enable dynamic-web-architect`, `agy plugin disable dynamic-web-architect`, `agy plugin uninstall dynamic-web-architect`.
- **OpenCode (`opencode.json` & `.opencode/agents/dynamic-web-architect.md`)**: Toggle `mcp.dwa.enabled` (`true` / `false`); subagent permissions enforce `edit: deny`, `bash: deny`, `skill: allow`.
- **Gemini CLI (`gemini-extension.json`)**: Restrict or disable tools via `excludeTools: [...]`.
- **OpenAI Codex / ChatGPT, Claude Code & VS Code Copilot**: Manage `dwa` MCP via `codex mcp` / `claude mcp`, `.mcp.json`, or VS Code Workspace Trust + `.vscode/mcp.json`. `.agents/plugins/marketplace.json` declares `policy.installation: "AVAILABLE"` and `policy.authentication: "ON_USE"`.
- **Hook Permission & Opt-Out (`hooks.json`)**: `scripts/dwa-boundary-guard.cjs` (`PostToolUse`) is read-only, exits `0`, stays inert without `architecture-manifest.json`, and supports opt-out (`DWA_HOOK_DISABLED=1` or `DWA_BOUNDARY_GUARD=0`) or explicit override (`DWA_BOUNDARY_GUARD=1`).

## 5. Build & Validation Commands

### POSIX (`bash` / `zsh`)

```bash
npm test
npm run build:targets
npm run validate:packages
```

### Windows PowerShell 5.1 (Safe Chaining — Never Use `&&`)

```powershell
npm.cmd test; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
npm.cmd run build:targets; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
npm.cmd run validate:packages; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
agy plugin validate --strict dist\targets\antigravity; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
```
