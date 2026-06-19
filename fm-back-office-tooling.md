# Skills & Plugins für die Back-Office-Digitalisierung eines FM-/Gebäudereinigungs-Betriebs

Tooling-Empfehlung für ein **Ops-/Doku-/Infra-/Business-Projekt** — nicht für klassische App-Entwicklung. Beispiel-Setup: Buchhaltung über **Lexoffice**, Dateiverwaltung über **self-hosted Nextcloud AIO** auf **Hetzner Cloud**, dazu Runbooks, Prozessdoku und Compliance (DSGVO/GoBD, E-Rechnung).

## Befund vorab

Das übliche Claude-Code-Standard-Set ist **dev-/web-lastig** (App-Entwicklung, Frontend-Design, Deployment). Ein FM-Back-Office ist dagegen **Ops + Doku + Infra + Business-Funktionen**. Das passende Werkzeug liegt oft schon im Marketplace `anthropics/knowledge-work-plugins` — aber meist ist nur `engineering` aktiviert.

## A) Größte ungenutzte Reserve: Business-Plugins aktivieren

Aus `knowledge-work-plugins` (oft schon als Marketplace registriert, nur nicht aktiviert):

| Plugin | Relevante Skills | Nutzen im FM-Back-Office |
|---|---|---|
| **`operations`** 🎯 | `runbook`, `process-doc`, `change-request`, `vendor-review`, `compliance-tracking`, `risk-assessment`, `status-report` | **Der Volltreffer.** Prozessdoku, Server-Migration als Change-Request, Lieferanten-Review (Hetzner/Lexware/CRM), DSGVO/E-Rechnung als Compliance-Tracking. |
| **`legal`** | `review-contract`, `triage-nda`, `compliance-check`, `vendor-check`, `signature-request`, `legal-risk-assessment` | AVV-Triage, DSGVO/GoBD-Vorprüfung. **Nicht** als Anwaltsersatz — als Prep *vor* dem juristischen Review. |
| **`finance`** | `reconciliation`, `journal-entry`, `close-management`, `financial-statements`, `variance-analysis` | Für die Buchhaltungs-Seite — Monatsabschluss, Abstimmung. Zahlt sich aus, sobald die Bücher laufen. |
| **`human-resources`** | `onboarding`, `policy-lookup`, `draft-offer`, `people-report` | Personal-Ops: Mitarbeiter-Onboarding, Richtlinien. |
| **`productivity`** | `task-management`, `memory-management` | Tagesplanung + Kalender/Mail/Chat-Sync für die Projektsteuerung. |

**Empfehlung:** `operations` + `legal` sofort; `finance` zum Buchhaltungs-Go-Live.

## B) Einzel-Plugins/MCP aus dem offiziellen Marketplace

- **`pdf-viewer`** — PDFs ansehen/annotieren/**signieren**, Verträge markieren, Formulare ausfüllen → AVV-Unterschrift + Präsentations-PDFs.
- **`terraform`** — IaC mit Hetzner-Provider; hebt einen `cloud-init`-Ansatz auf vollständigen Server-Lebenszyklus-als-Code.
- **`context7`** — Live-Doku-Lookup (Nextcloud/Hetzner/Lexoffice). Verhindert veraltete Annahmen über Plattform-Verhalten.
- **`github`** (MCP) — Repo-Management direkt im Workflow.
- **`mintlify`** — Runbooks → echte Doku-Site für die Übergabe.
- **`claude-md-management`** — Pflege mehrerer Projekt-CLAUDE.mds.
- **`zapier`** — 8.000+ Apps; Automatisierungs-Hub.

## C) Plattform-spezifische MCP-Server (Drittanbieter, außerhalb der Marketplaces)

Für die drei Kernplattformen existieren Community-MCPs — mächtig, aber mit Vorbehalt:

- **Nextcloud-MCP** — z.B. [cbcoutinho/nextcloud-mcp-server](https://pypi.org/project/nextcloud-mcp-server/) (90+ Tools über 8 Apps: Dateien, Kalender, Kontakte, Notizen) oder [AIquila](https://github.com/elgorro/aiquila) für self-hosted.
- **Lexoffice/Lexware-MCP** — [JannikWempe/mcp-lexware-office](https://github.com/JannikWempe/mcp-lexware-office) (65 Tools: Rechnungen, Kontakte, Belege; auch [Zapier-gehostet](https://zapier.com/mcp/lexware-office)). **Unofficial, nicht von Lexware/Haufe.**
- **Hetzner-Cloud-MCP** — [dkruyt/mcp-hetzner](https://github.com/dkruyt/mcp-hetzner) / [Xodus-CO/hcloud-mcp](https://github.com/Xodus-CO/hcloud-mcp) (bis 156 Tools: Server, Volumes, Firewalls, SSH-Keys → IaC).

### ⚠️ Sicherheits-Gate (zwingend)

Diese MCPs bekommen **API-Keys zu Echt-Daten** — Lexoffice = Finanzdaten, Hetzner = Infra-Kontrolle, Nextcloud = alle Dateien. Es sind **unofficial Community-Repos**. Vor dem Anschluss:

1. Quelle/Code prüfen.
2. **Read-only / minimal-scoped Token** zuerst.
3. Keys nur in Passwort-Manager / lokale env — **nie ins Repo**.
4. Empfohlene Reihenfolge: erst Hetzner-MCP (klar abgrenzbar, hoher IaC-Nutzen), Lexoffice/Nextcloud nur nach bewusster Trust-Entscheidung.

## D) Für dieses Projekt überspringen

LSP-Plugins (kein App-Code), DB-Plugins (neon/prisma/supabase — erst wenn ein eigenes Daten-Tool gebaut wird), Sales/Marketing/Ads, die meisten Code-Review-Plugins, deployment-Plugins für PaaS (self-hosted → irrelevant).

## Konkrete Empfehlung — Reihenfolge

1. **Aktivieren:** `operations` + `legal` (sofort produktiv, null Risiko, schon im Marketplace).
2. **Ergänzen:** `pdf-viewer`, `context7`, `github`.
3. **Vormerken mit Gate:** Hetzner-MCP (IaC), `terraform`; Lexoffice-/Nextcloud-MCP nur nach Trust-Entscheid; `finance` zum Go-Live.

---

### Quellen (MCP-Server)

- [Nextcloud MCP (PyPI)](https://pypi.org/project/nextcloud-mcp-server/) · [AIquila](https://github.com/elgorro/aiquila)
- [Lexware Office MCP](https://github.com/JannikWempe/mcp-lexware-office) · [Lexware MCP @ Zapier](https://zapier.com/mcp/lexware-office)
- [Hetzner MCP (dkruyt)](https://github.com/dkruyt/mcp-hetzner) · [hcloud-mcp](https://github.com/Xodus-CO/hcloud-mcp)
