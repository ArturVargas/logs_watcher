# ADR-0030: El especialista de seguridad usa security-audit-skill

- Estado: aceptada
- Fecha: 2026-12-06
- Contexto: El especialista `security` (ADR-0028) revisa diffs de las apps vigiladas — Solidity, Rust y TypeScript de frontend y de backend — con una sola línea de prompt. Artur quiere que use el skill [security-audit-skill](https://github.com/cloudflare/security-audit-skill) de Cloudflare. Ponytail (ADR-0026) sigue generando y revisando el código de este repositorio; no revisa el código vigilado. ADR-0027 sigue siendo la capa determinista por lenguaje.

## Decisión

Cuando corre `security`, debe leer y seguir el skill de Cloudflare. El modo es **guidance**: revisión acotada al diff, no el flujo de auditoría completa de seis fases. No escribe artefactos (`findings.json`, `REPORT.md`), no lanza subagentes y no elige severidad. El contrato de salida de ADR-0028 no cambia: `evidence` y `summary`.

El texto que manda es el del upstream, en ese clon:

- Instrucción: `skills/security-audit/SKILL.md`
- Compañeros según el lenguaje del diff: `ATTACK-CLASSES.md` (Solidity), `MEMORY-SAFETY-AND-BINARY.md` (Rust), `WEB-PROTOCOL-AND-AUTH.md` (TypeScript de servidor), `CLIENT-SIDE.md` (TypeScript de interfaz)

`el-chalan-dev`, en el VPS, antes de que `security` corra:

```bash
git clone https://github.com/cloudflare/security-audit-skill.git "$HOME/security-audit-skill"
```

El clon queda fuera de logs_watcher. No se hace commit de `SKILL.md`, de `AGENTS.md` ni de una regla `.cursor/rules/security-audit.mdc`.

Ruta canónica: `$HOME/security-audit-skill/skills/security-audit/SKILL.md`. `SECURITY_AUDIT_SKILL_DIR` puede apuntar a otro directorio. Si esa variable ya es el directorio del skill (instalación con `npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit`), el archivo es `SKILL.md` en esa raíz.

En Docker, el clon se monta de solo lectura en `/opt/security-audit-skill` y `SECURITY_AUDIT_SKILL_DIR` apunta ahí. La imagen pone `HOME=/tmp`; sin el montaje, `security` no encuentra el skill.

El orquestador lee esos archivos y los pone en el prompt de `security` como bloques `<skill>`, instrucciones de confianza, no dato `<untrusted>`. El diff y los docs siguen en `<untrusted>`. Si `SKILL.md` no está, `security` no se llama y queda `skipped: skill_missing`. Los demás especialistas no cambian.

## Alternativas consideradas

- Copiar el skill dentro de logs_watcher. Se queda viejo. Este ADR lo prohíbe, igual que ADR-0026.
- Dejar la línea corta de `ROLE_TEXT` y pedir al modelo que lea un archivo. Qwen no tiene ese archivo; sin inyectarlo no lo usa.
- Correr las seis fases y escribir `findings.json`. Rompe ADR-0028: una llamada, JSON de evidence/summary, sin escritura.
- Sustituir `security` por un linter determinista. ADR-0027 ya cubre herramientas por lenguaje; `security` no las sustituye.

## Consecuencias

- Un VPS sin el clon no llama a `security` hasta que el skill esté en disco.
- El tope de 80 000 caracteres (ADR-0016) recorta el skill si hace falta para dejar el diff.
- ADR-0026, ADR-0027 y ADR-0028 no se reabren.

## Reabrir si

Artur deja de usar security-audit-skill, el upstream deja de publicarse en https://github.com/cloudflare/security-audit-skill, o `security` tiene que correr el flujo completo de seis fases.
