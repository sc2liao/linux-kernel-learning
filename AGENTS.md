# Rules for AI models working in this repo

Any AI model or tool (Claude, Codex, Copilot, etc.) must follow these rules.
The goal of this repo is learning the Linux kernel with notes and small code projects.

## Language
English for notes, code comments, commit messages, and logs.

## Where state lives
| Scope | Status file | Log file |
|---|---|---|
| Whole repo | STATUS.md (index of topics and decisions) | DEVLOG.md (repo-level events only) |
| One topic | NN-topic/STATUS.md | NN-topic/DEVLOG.md |
| Extra project | projects/<name>/STATUS.md | projects/<name>/DEVLOG.md |
| External lab repo | STATUS.md in that repo | DEVLOG.md in that repo |

PROJECTS.md lists every project and where its status file is.

## Working in parallel (several chats or models)
- Work on one topic or project per chat. Edit only that folder, plus its row in the root STATUS.md.
- Pull before you start and push when you finish, so nothing is lost between computers.
- Per-folder logs exist to avoid merge conflicts between chats working on different topics.

## At the start of a session
1. git pull.
2. Read the root STATUS.md, then the STATUS.md of your topic or project, then the last entries of its DEVLOG.md.
3. Read that topic's notes.md and references/map.md.

## At the end of a session
1. Rewrite that folder's STATUS.md so it matches reality.
2. Append one entry to that folder's DEVLOG.md (never edit or delete old entries).
3. If a topic changed state, update its row in the root STATUS.md.
4. Commit with a message that starts with the topic, for example: 02-syscalls: add syscall test program.
5. Push.

## DEVLOG entry format
```
## YYYY-MM-DD HH:MM  <topic or area>
- Agent: <model name and tool, for example claude-sonnet-5-5 via VS Code>
- Goal:
- Changes: (files and commit hashes)
- Evidence: (exact command and result; write "not run" if you did not run it)
- Open issues:
- Next step:
```

## Adding things
- New book or document: follow "Adding a new book" in references/README.md. Update references/map.md.
- New web link: add a row to references/links.md.
- New project: follow "Adding a project" in PROJECTS.md. Every project needs a STATUS.md and a DEVLOG.md.
- New topic: copy an existing topic folder, number it next, and add it to README.md, STATUS.md, PROJECTS.md and references/map.md.

## Rules
- Record facts. Mark anything you did not verify as "unverified".
- Write theory notes in your own words; do not paste passages from books. Cite sections like [CSAPP3 8.1.3] and links like [W07].
- Never commit book PDFs here. Private books live in the private library repo (see references/README.md). Only references/shared/ may hold a PDF.
- Do not commit the kernel source tree, build outputs, .ko files, or disk images.
- Keep the kernel source outside this repo. Commit only patches (git format-patch) and module code.
- Kernel modules must declare MODULE_LICENSE("GPL").
- Test kernel code in QEMU, not on the host.
- If a command needs the network and fails, say so in the log; do not guess results.

## Related repos
See PROJECTS.md and labs/README.md for denny_xv6 and denny_os. Each has its own AGENTS.md, STATUS.md and DEVLOG.md.
