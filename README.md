# skillsLib

Bibliothèque de skills pour agents de code (format `SKILL.md` avec frontmatter `name` / `description`).
Ces skills sont copiés depuis `software-factory/factory/defaults/skills`.

## Structure

Chaque skill vit dans son propre dossier sous `skills/` :

```
skills/<nom>/
├── SKILL.md         # point d'entrée : frontmatter + instructions
├── <nom>.md         # règles complètes (skills tirés de livres)
├── <nom>.mini.md    # version condensée, pour économiser le contexte
└── LICENSE
```

## Skills

### Conception et architecture

| Skill | Inspiré de | Usage |
|---|---|---|
| [`a-philosophy-of-software-design`](skills/a-philosophy-of-software-design/SKILL.md) | John Ousterhout | Réduire la complexité, frontières de modules, revue d'API et d'abstractions |
| [`clean-architecture`](skills/clean-architecture/SKILL.md) | Robert C. Martin | Séparer la logique métier des frameworks, BDD, UI et infrastructure |
| [`domain-driven-design-distilled`](skills/domain-driven-design-distilled/SKILL.md) | Vaughn Vernon | DDD léger : bounded contexts, sous-domaines, context maps |
| [`designing-data-intensive-applications`](skills/designing-data-intensive-applications/SKILL.md) | Martin Kleppmann | Fiabilité, scalabilité, cohérence, réplication, transactions, streams, évolution de schéma |

### Évolution du code

| Skill | Inspiré de | Usage |
|---|---|---|
| [`refactoring`](skills/refactoring/SKILL.md) | Martin Fowler | Restructurer le code sans changer son comportement |
| [`working-effectively-with-legacy-code`](skills/working-effectively-with-legacy-code/SKILL.md) | Michael Feathers | Modifier du code difficile à tester : tests de caractérisation, seams, sprout/wrap |

### Production et sécurité

| Skill | Source | Usage |
|---|---|---|
| [`release-it`](skills/release-it/SKILL.md) | Michael T. Nygard | Timeouts, retries, circuit breakers, observabilité, déploiement |
| [`security-audit`](skills/security-audit/SKILL.md) | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Revue de sécurité ciblée ou audit complet / pen test, avec guides thématiques, schéma de rapport et validateurs |

### Interface

| Skill | Source | Usage |
|---|---|---|
| [`frontend-design`](skills/frontend-design/SKILL.md) | [anthropics/skills](https://github.com/anthropics/skills) | Direction visuelle et typographie distinctives, éviter le rendu « template » |
| [`ux-mockups`](skills/ux-mockups/SKILL.md) | — | Maquettes HTML/CSS statiques de chaque écran et état d'une GUI (phase UX) |

## Validateurs `security-audit`

```bash
node --test skills/security-audit/*.test.cjs
```

## Licences

Chaque skill garde sa propre licence dans son dossier :

- Skills tirés de livres : MIT, © 2026 Maciej Ciemborowicz
- `security-audit` : MIT, © 2025-2026 Cloudflare, Inc. (voir `SOURCE.md`)
- `frontend-design` : Apache 2.0 (voir `SOURCE.md`)
- `ux-mockups` : aucune licence fournie
