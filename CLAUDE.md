# Glenn Design System

Dette repoet er koblet til Claude Design og brukes for handoff til Claude Code.

## Struktur

```
design-system/
├── CLAUDE.md                  ← denne filen
├── design-system/             ← globale tokens og brand-guidelines
│   ├── tokens.css
│   └── brand.md
├── gainpoint/                 ← Gainpoint web-prosjekter
│   ├── handoff/
│   ├── specs/
│   └── assets/
└── gainpoint-logo-rd/         ← Gainpoint logo R&D
    ├── handoff/
        ├── specs/
            └── assets/
            ```

            ## Handoff-workflow

            1. Design ferdigstilles i Claude Design (claude.ai/design)
            2. Eksporter bundle til riktig prosjektmappe under `handoff/`
            3. Claude Code leser `handoff/` og implementerer mot eksisterende komponenter
            4. Aldri lag nye komponenter hvis eksisterende kan brukes

            ## Prosjekter

            - `gainpoint/` — Gainpoint landingsside og web
            - `gainpoint-logo-rd/` — Logo research and development
