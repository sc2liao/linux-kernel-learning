# Projects registry

Every project we develop is listed here, with where it lives and where its status file is.
Kinds: topic (inside this repo, one per topic), extra (inside projects/), external (its own GitHub repo).

| ID | Project | Kind | Where | Status file | Topics |
|---|---|---|---|---|---|
| T01 | Custom kernel booting in QEMU | topic | 01-tooling/code/ | 01-tooling/STATUS.md | 01 |
| T02 | Own syscall + user test + strace capture | topic | 02-syscalls/code/ | 02-syscalls/STATUS.md | 02 |
| T03 | Task-list walker module | topic | 03-process-scheduling/code/ | 03-process-scheduling/STATUS.md | 03 |
| T04 | kmalloc / vmalloc demo | topic | 04-memory/code/ | 04-memory/STATUS.md | 04 |
| T05 | Char device race bug and fix | topic | 05-concurrency/code/ | 05-concurrency/STATUS.md | 05 |
| T06 | Timer and workqueue demo | topic | 06-interrupts/code/ | 06-interrupts/STATUS.md | 06 |
| T07 | Char device driver, then platform driver | topic | 07-drivers/code/ | 07-drivers/STATUS.md | 07 |
| T08 | procfs/sysfs entries and tracing | topic | 08-fs-net-debug/code/ | 08-fs-net-debug/STATUS.md | 08 |
| L01 | denny_xv6 (xv6-riscv fork, builds on Windows) | external | https://github.com/sc2liao/denny_xv6 | STATUS.md in that repo (add from labs/templates/) | 02-08 |
| L02 | denny_os (x86 kernel following the Little OS book) | external | https://github.com/sc2liao/denny_os | STATUS.md in that repo (add from labs/templates/) | 01, then 02, 04, 06 |

## Adding a project
1. Pick the kind:
   - Belongs to one topic: put it in that topic's code/ folder (or a subfolder) and update the topic's STATUS.md.
   - Not tied to one topic: create projects/<name>/ and copy the three files from templates/project/ into it.
   - Its own GitHub repo: copy the three files from labs/templates/ into that repo.
2. Add a row above with the next free ID (T = topic, E = extra, L = external).
3. Fill in the project's STATUS.md (build command, run command, current state, next step).
4. Add one entry to the project's DEVLOG.md.
5. Link it from the notes.md of every topic it relates to.
