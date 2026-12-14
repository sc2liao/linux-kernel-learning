# STATUS (repo index)

Last updated: 2026-12-14 by claude-sonnet-5-5 (Claude app chat)
Each topic keeps its own STATUS.md and DEVLOG.md. Update a row here only when a topic changes state.

## Phase
Phase 0 (setup) not started. Repo scaffold created.

## Topics
| Topic | State | Status file | Next step |
|---|---|---|---|
| 01 Tooling, build and boot | not started | [01-tooling/STATUS.md](01-tooling/STATUS.md) | Set up the WSL2 Ubuntu build host, then fetch and build the kernel (see tools/README.md). |
| 02 System calls | not started | [02-syscalls/STATUS.md](02-syscalls/STATUS.md) | Start after topic 01 gives a bootable test kernel. First read CSAPP3 8.1.3 and XV6BOOK Ch.4. |
| 03 Processes and scheduling | not started | [03-process-scheduling/STATUS.md](03-process-scheduling/STATUS.md) | Start after topic 02. First read CSAPP3 8.2 and XV6BOOK Ch.8. |
| 04 Memory management | not started | [04-memory/STATUS.md](04-memory/STATUS.md) | Can run in parallel with topic 03. First read CSAPP3 Ch.9 and XV6BOOK Ch.3. |
| 05 Concurrency and synchronization | not started | [05-concurrency/STATUS.md](05-concurrency/STATUS.md) | Start together with topic 07. First read CSAPP3 Ch.12 and XV6BOOK Ch.7. |
| 06 Interrupts, timers and deferred work | not started | [06-interrupts/STATUS.md](06-interrupts/STATUS.md) | Start after topic 05. First read XV6BOOK Ch.6 and LITTLEOS Ch.6. |
| 07 Device driver model | not started | [07-drivers/STATUS.md](07-drivers/STATUS.md) | Start together with topic 05. First read LITTLEOS Ch.4 and XV6BOOK Ch.6. |
| 08 Filesystems, networking and debugging | not started | [08-fs-net-debug/STATUS.md](08-fs-net-debug/STATUS.md) | Start last. First read XV6BOOK Ch.10. |

## Projects
See PROJECTS.md. External labs: denny_xv6 (builds on Windows; one commit), denny_os (owner reports progress at Little OS Ch.3 "Getting to C").

## Decisions made
- Notes, code comments, commits and logs are in English.
- Repo is public. Copyrighted books live in a separate private repo (sc2liao/linux-kernel-library), cloned into references/local/library.
- Build host: WSL2 Ubuntu. QEMU target: x86_64.
- Kernel version: 6.18 LTS planned (confirm on kernel.org at setup).
- Little OS book is shared in references/shared/ (CC BY-NC-SA 3.0, per the book).

## Open items
- Create the private library repo on GitHub and push it (folder: ../linux-kernel-library).
- Clone it to references/local/library in this repo.
- Add AGENTS.md, STATUS.md and DEVLOG.md to denny_xv6 and denny_os using labs/templates/.
- git init, first commit, create the public GitHub repo and push.
