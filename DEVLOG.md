# DEVLOG (append-only)

Entry format is in AGENTS.md. Never edit old entries.

## 2026-12-13  scaffold
- Agent: claude-sonnet-5-5 via the Claude app (project "learning linux lernal")
- Goal: create the learning repo structure.
- Changes: all files in this repo (initial scaffold; not yet committed to git).
- Evidence: files written to C:\Users\dliao\denny_project\linux-kernel-learning. No build or test run yet.
- Open issues: see STATUS.md "Open items".
- Next step: topic 01 setup.

## 2026-12-14  structure update
- Agent: claude-sonnet-5-5 via the Claude app (project "learning linux lernal")
- Goal: per-topic status and log files, project registry, links list, private library for book PDFs.
- Changes: added NN-topic/STATUS.md and DEVLOG.md, PROJECTS.md, projects/, templates/project/, references/links.md; rewrote AGENTS.md, README.md, STATUS.md, references/README.md; .gitignore now blocks PDFs outside references/shared/.
- Evidence: files written to the computer; no build or test run (none applies).
- Open issues: see STATUS.md "Open items".
- Next step: topic 01 setup.


## 2026-12-14  license and line endings
- Agent: claude-sonnet-5-5 via the Claude app (project "learning linux lernal")
- Goal: add the GPL-2.0 LICENSE file and .gitattributes (LF line endings, PDFs as binary) to both repos.
- Changes: LICENSE (GPL-2.0 text from /usr/share/common-licenses/GPL-2), .gitattributes in this repo and in linux-kernel-library, README.md license line, STATUS.md open items.
- Evidence: files written; head of LICENSE checked. git push was not possible from the assistant's shell (no GitHub access); the owner runs the first commit and push.
- Open issues: first commit and push of both repos.
- Next step: publish both repos, then topic 01.
