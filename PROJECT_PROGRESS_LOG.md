# Project Progress Log

Template per entry:

- Date:
- Project:
- Branch:
- Commit:
- Summary:
- Files touched:
- Validation:
- Rollback note:

---

## 2026-11-17: Claude Code setup (sessie 11 t/m 17 nov)

- Date: 2026-11-17
- Project: managed-sitebase-V2 (template), werkkopie `managed-sitebase-V2 - Claude`
- Branch: `claude` → gemerged naar `main` via PR #1
- Commit: `093904b` (merge op `main`); branch-commits `c371814`, `70cd94a`, `0352219`
- Summary:
  - Openstaande Codex-wijzigingen (agent-docs, playbooks, scripts, `workerApi.ts`, shop-tweaks) ongewijzigd gecommit.
  - Claude Code ingericht: `CLAUDE.md` (importeert `AGENTS.md`), `.claude/settings.json` (vragen vóór push/wrangler/secrets, geen toegang tot lokale secretbestanden), `npm run preflight` toegevoegd.
  - Werkkopie werkt voortaan op branch `claude`; wijzigingen gaan via een PR naar `main`.
  - Na de merge heeft de workflow alleen het Pages-project van de template bijgewerkt (demo-site). Gedeelde Worker en klantprojecten zijn niet geraakt.
- Files touched: `CLAUDE.md`, `.claude/settings.json`, `package.json`, plus de eerder ongecommitte Codex-bestanden (zie `c371814`).
- Validation: `npm run build` ok, `npm test` ok (1/1), `npm run lint` 18 errors en 11 warnings (al aanwezig vóór deze sessie), https://managed-sitebase-v2.pages.dev → 200.
- Rollback note: laatst bekende goede commit vóór de sessie is `4e53abe`. Alleen de Claude-setup terugdraaien: `git revert 70cd94a 0352219`. Alles terugdraaien: `git revert -m 1 093904b` (deployt daarna de vorige demo-versie).

### Open voor de volgende sessie

1. Originele map `..\managed-sitebase-V2`: dezelfde wijzigingen staan daar nog ongecommit op `main`. Controleer of ze identiek zijn aan `main`, gooi ze daarna weg en `git pull`.
2. Fouten in de docs oplossen (lijst in `CLAUDE.md`, sectie "Bekende inconsistenties").
3. Template-repo staat op public, terwijl het secrets-playbook "privé" voorschrijft. Beslissing van de eigenaar nodig.
4. Workflownaam "Sitedesk Build and Deploy" hernoemen (cosmetisch).
5. Bestaande lintfouten (18) opruimen.
