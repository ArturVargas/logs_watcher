# Architecture Decision Records

Cada ADR conserva una decisión difícil de revertir, las alternativas y la condición que justificaría reabrirla.

| ADR | Decisión |
| --- | --- |
| [ADR-0001](ADR-0001-github-issues.md) | Los tickets viven en GitHub Issues, detrás de un puerto. |
| [ADR-0002](ADR-0002-docs-en-el-repositorio.md) | La documentación vive en `docs/`, detrás de un puerto. |
| [ADR-0003](ADR-0003-aprobacion-humana.md) | Aprobación humana de lo que no se fusiona solo. Reemplazada en la prohibición absoluta por ADR-0022. |
| [ADR-0004](ADR-0004-github-app-y-autor.md) | El servicio actúa como GitHub App. |
| [ADR-0005](ADR-0005-datos-no-confiables.md) | Sentry, PostHog y GitHub son datos no confiables. |
| [ADR-0006](ADR-0006-servicio-node-postgres.md) | Un servicio Node.js y Postgres en un VPS. |
| [ADR-0007](ADR-0007-contrato-llm.md) | Una llamada LLM con JSON y parches literales. |
| [ADR-0008](ADR-0008-estados-de-propuesta.md) | Estados de propuesta y concurrencia optimista. |
| [ADR-0009](ADR-0009-idempotencia.md) | Idempotencia por entrega y por marcador. |
| [ADR-0010](ADR-0010-rubrica-de-severidad.md) | La severidad la calcula el servicio. |
| [ADR-0011](ADR-0011-elegibilidad-del-fix.md) | El auto-fix solo cubre tres clases. |
| [ADR-0012](ADR-0012-deriva-de-docs.md) | La deriva de docs usa un prefiltro barato. |
| [ADR-0013](ADR-0013-posthog-sin-pii.md) | PostHog solo publica agregados. |
| [ADR-0014](ADR-0014-idioma-de-los-issues.md) | El idioma del issue lo elige el target. |
| [ADR-0015](ADR-0015-un-issue-por-grupo.md) | Un issue de GitHub por grupo externo. |
| [ADR-0016](ADR-0016-coste-y-reintentos.md) | Tope de coste y reintentos. |
| [ADR-0017](ADR-0017-targets-como-coleccion.md) | El blanco es una colección de targets. |
| [ADR-0018](ADR-0018-sentry-en-el-despliegue.md) | Sentry se elige al desplegar el target. |
| [ADR-0019](ADR-0019-posthog-en-el-despliegue.md) | PostHog se elige al desplegar el target. |
| [ADR-0020](ADR-0020-logs-de-plataforma.md) | Los logs de plataforma también son fuente de verdad. |
| [ADR-0021](ADR-0021-clasificador-de-importancia.md) | Importancia y urgencia las clasifica un modelo System One. |
| [ADR-0022](ADR-0022-fusion-automatica.md) | Fusión automática solo con urgencia baja. |
| [ADR-0023](ADR-0023-worktrees.md) | Un worktree por job, sin ours ni theirs. |
| [ADR-0024](ADR-0024-fase-de-ci.md) | La CI se mejora en una fase posterior, con diffs pequeños. |
| [ADR-0025](ADR-0025-parches-con-qwen-cloud.md) | Los parches los escribe Qwen Cloud. |
| [ADR-0026](ADR-0026-generacion-y-revision-con-ponytail.md) | La generación y la revisión de código usan ponytail. |
| [ADR-0027](ADR-0027-revision-por-lenguaje.md) | La revisión determinista usa la herramienta del archivo. |
| [ADR-0028](ADR-0028-especialistas-del-fix.md) | El job de fix orquesta como máximo ocho especialistas. |
| [ADR-0029](ADR-0029-typescript-estricto.md) | TypeScript estricto en lugar de JavaScript. |
| [ADR-0030](ADR-0030-security-audit-skill.md) | El especialista de seguridad usa security-audit-skill. |
