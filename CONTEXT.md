# Routing: Programme Management Portfolio

Public, curated portfolio. Everything here is anonymised and written in English. The landing page for readers is `README.md`; this file tells an assistant where each kind of work goes.

## Where things live

| Folder | What it holds |
|---|---|
| `case-studies/NN-name/` | One case study per folder: `README.md` write-up (context, challenge, approach, result), `project/` with the working artefacts, `assets/` with images |
| `reference/` | Method playbooks (Minto Pyramid, PwC eight steps, weekly-report standard, Model Workspace Protocol paper), index in `reference/README.md` |
| `reference/team-operating-model/` | Onboarding, source control for non-developers, project creation, AI assistant rules, workflow governance |
| `_tools/anonymize/` | Scripts used to anonymise material before it is published |
| `assets/` | Shared images for the landing page |

## Where a task goes

| Task | Read first | Work in | Output |
|---|---|---|---|
| New case study | `README.md` (case study table), an existing case study as a pattern | new `case-studies/NN-name/` | folder with `README.md`, new row in the table in `README.md` |
| Edit a case study | that folder's `README.md` and `project/` | that folder | updated files; links checked |
| New or changed method playbook | `reference/README.md` | `reference/` | file plus row in `reference/README.md`, method credited to its author |
| Anonymise new material | the source material, `_tools/anonymize/` | outside the repo first; only the anonymised result comes in | anonymised files, checked before commit |

## Boundaries
- Public repository: no employer, client or partner data, no real names of people, no names of private repositories, no secrets.
- Work on a branch only. A merge to `main` is a publication: only on the owner's explicit request, after showing the changes and a confidentiality check (`CLAUDE.md`).
- Files in `.gitignore` (local drafts, `*.private.*`, one method kept local) stay out of the repo.
