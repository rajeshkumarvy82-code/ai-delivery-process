# AI Delivery Process

This repository holds the requirements, change units and shared rules for our PR-driven delivery process. Application code stays in its own repositories.

**Status:** first structure, for the pilot. The automation is not built yet, so every step below is done by hand for now.

## Where things go

| Folder | What it holds |
|---|---|
| `requirements/inbox/` | Original files, sorted by type, or links to large files |
| `requirements/extracted/` | Transcripts and draft requirements |
| `requirements/approved/` | Approved requirements, in Markdown |
| `decision-records/` | Decisions and approved waivers |
| `releases/` | One record for each release |
| `config/` | Application dependencies and approval rules |
| `.github/` | Forms, PR template, code owners and workflows |

Change units and feedback are **GitHub Issues**, not files. Use **Issues > New issue** and choose a form.

## How a change moves

1. **Collect:** add the file to `requirements/inbox/`.
2. **Extract:** write the draft in `requirements/extracted/`, using `requirements/TEMPLATE.md`.
3. **Approve:** open a PR that moves the draft to `requirements/approved/`. The Product Owner approves it.
4. **Change unit:** create an issue with the **Change unit** form. Issue 12 is CU-012.
5. **Develop:** raise a PR in the application repository and link the change unit.
6. **Check:** run the tests and the AI review.
7. **Review:** the roles in `config/approval-rules.yml` approve.
8. **Release:** merge, accept the result, add a record in `releases/`, then close the change unit.

## Rules to remember

- **Do not upload** passwords, keys, or personal or patient data.
- **Large files:** GitHub blocks files over 100 MiB, and browser uploads over 25 MiB. Keep recordings in cloud storage and add a small text file here with the link.
- **Linking a PR:** write the reference only, for example `OWNER/ai-delivery-process#12`. Do not write "Closes" or "Fixes" before it, because GitHub would close the change unit before it is accepted.

## Setup after the first upload

- [ ] Create these labels: `change-unit`, `feedback`, `urgent`. The forms cannot add a label that does not exist.
- [ ] Replace the example names in `.github/CODEOWNERS` and remove the `#` signs.
- [ ] Protect the `main` branch: require a PR, an approval and a code owner review.
- [ ] Create the project board with these statuses: New, Ready, In progress, In review, Merged, Closed, On hold, Rejected.
- [ ] Replace the example applications in `config/dependencies.yml`.
- [ ] Copy `.github/PULL_REQUEST_TEMPLATE.md` to the pilot application repository.

Two GitHub limits to know:

- **Branch protection and code owners** in a private repository need a paid plan (Pro for a personal account; Team or Enterprise for an organisation).
- **Required form fields** are enforced only in public repositories. In a private one, people can leave them empty until we add an automatic check.
