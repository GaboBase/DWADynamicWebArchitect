# 01 — Arquitectura y Reglas DAG de Dynamic Web Architect (`DWA v2.0`)

**Dynamic Web Architect (`dwa`)** actúa como motor determinista de clasificación de proyectos web, enrutamiento de archivos, promoción de acoplamiento compartido, auditoría estructural DAG y gobernanza evolutiva.

## Invariantes Arquitectónicos Fundamentales

1. **Fuente de Verdad en Raíz:** Antes de crear o mover archivos, leer `architecture-manifest.json` o `ARCHITECTURE.md` para preservar el patrón declarado, fronteras y alias (`@/*`).
2. **DAG Unidireccional Estricto:** Mantener dependencias descendentes (`app/pages/routes -> features -> shared/core`; o `interfaces -> application -> domain` en Hexagonal). Prohibido importar archivos internos entre *features* hermanas (`features/a/*` no debe importar `features/b/components/*`).
3. **Nomenclatura y Barrels Controlados:** Directorios en `kebab-case`, componentes UI en `PascalCase`, hooks `useCamelCase` y sufijos semánticos (`*.service.ts`, `*.use-case.ts`, `*.schema.ts`, `*.types.ts`, `*.util.ts`). Prohibidas carpetas genéricas (`helpers/`, `misc/`, `common/`).
4. **Co-localización y Promoción Compartida:** Todo archivo nuevo nace dentro de su *feature* propietaria; cuando `>= 2` *features* requieren el mismo recurso, se promueve a `src/shared/` (o `src/core/`) actualizando imports vía `@/*`.
5. **Seguridad y No Sobre-Ingeniería:** Los SDKs de IA (`@google/genai`, `openai`) y clientes de BD/secretos viven únicamente en `src/core/ai/` o `src/infrastructure/` (nunca en archivos `"use client"`).
