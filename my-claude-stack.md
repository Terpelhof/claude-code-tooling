# Mein Claude-Code-Stack

Bestandsaufnahme der installierten und in der Praxis genutzten Skills, Plugins und MCP-Server. Abgeleitet aus lokaler Konfiguration und Nutzungspraxis über Web-/App-Projekte und ein Infra-/Ops-Projekt hinweg. Projekt- und kundenneutral.

## Installierte Standalone-Skills

| Skill | Zweck |
|---|---|
| `save-and-learn` | Resume- + Learnings-Dateien vor `/clear` / `/compact` schreiben |
| `graphify` | Beliebigen Input → Knowledge-Graph (geclusterte Communities, HTML/JSON/Audit) |
| `ui-ux-pro-max` | UI/UX-Design-Intelligenz (Styles, Paletten, Font-Pairings, Stacks) |
| `web-design-guidelines` | UI-Code gegen Web-Interface-Guidelines reviewen (a11y, UX) |
| `emil-design-eng` | UI-Polish-Philosophie, Component-/Animations-Feinheiten |
| `app-store-screenshots` | App-Store-/Play-Store-Screenshot-Generatoren |

## Aktivierte Plugins

| Plugin | Marketplace | Inhalt (Auszug) |
|---|---|---|
| `superpowers` | claude-plugins-official | brainstorming, writing-/executing-plans, TDD, systematic-debugging, code-review (requesting/receiving), verification-before-completion, dispatching-parallel-agents, git-worktrees |
| `engineering` | knowledge-work-plugins | architecture (ADR), code-review, debug, deploy-checklist, documentation, incident-response, standup, system-design, tech-debt, testing-strategy + MCP-Connectors |
| `vercel` | claude-plugins-official | Deploy, env, nextjs, ai-sdk, shadcn, functions, storage u.v.m. |
| `impeccable` | impeccable (pbakaus) | Design-Skills: polish, distill, critique, animate, harden, layout, typeset … |

## Registrierte Marketplaces

- `claude-plugins-official`
- `knowledge-work-plugins` (`anthropics/knowledge-work-plugins`)
- `impeccable` (`pbakaus/impeccable`)

## MCP-Server

| Server | Zweck |
|---|---|
| `brave-search` | Web-/Local-Search für Research |
| `shadcn` | shadcn/ui-Komponentensuche & Beispiele |
| `mempalace` | Memory-Palace / Knowledge-Graph-Speicher |

## In der Praxis tatsächlich genutzte Workflows

- **Research & Verifikation:** `deep-research` (Fan-out-Web-Recherche mit adversarialer Claim-Verifikation), `brave-search`, Multi-Agent-Workflows (`Workflow`-Harness).
- **Planung & Ausführung:** `brainstorming` → `writing-plans` → `executing-plans`; `dispatching-parallel-agents` für unabhängige Teilaufgaben.
- **Qualität:** `code-review` / `security-review`, `systematic-debugging`, TDD, `verification-before-completion`, adversariale Reviewer-Agenten.
- **Design/Frontend:** `ui-ux-pro-max`, `web-design-guidelines`, `emil-design-eng`, `impeccable`-Skills.
- **Deployment:** `vercel:deploy` / `vercel:env` und weitere Vercel-Skills.
- **Kontinuität:** `save-and-learn` (Resume/Learnings vor jedem Context-Reset), Datei-basierte Memory.
- **Interaktion:** strukturierte Rückfragen (`AskUserQuestion`) bei echten Nutzer-Entscheidungen.

## Lücken / noch nicht im Einsatz

Aus bereits registrierten Marketplaces ungenutzt, aber potenziell wertvoll je nach Projekt: die Business-Funktions-Plugins aus `knowledge-work-plugins` (`operations`, `legal`, `finance`, `human-resources`, `productivity`, `design`, `operations`), sowie `pdf-viewer`, `context7`, `terraform`, `github`, `mintlify`, `claude-md-management`, `zapier`.
