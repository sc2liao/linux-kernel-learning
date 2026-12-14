# Linux Kernel Learning

Learning the Linux kernel with theory notes plus a small runnable code project for every topic.
Two OS labs (denny_xv6, denny_os) and three books support the learning.

Start here: STATUS.md (where we are), PROJECTS.md (every project), AGENTS.md (rules for any AI model), DEVLOG.md (repo history).

## Topics

| # | Topic | Small project | Status |
|---|---|---|---|
| 01 | [Tooling, build and boot](01-tooling/notes.md) | Custom kernel booting in QEMU | [status](01-tooling/STATUS.md) |
| 02 | [System calls](02-syscalls/notes.md) | Your own syscall, called from C and traced with strace | [status](02-syscalls/STATUS.md) |
| 03 | [Processes and scheduling](03-process-scheduling/notes.md) | Module that walks the task list | [status](03-process-scheduling/STATUS.md) |
| 04 | [Memory management](04-memory/notes.md) | kmalloc / vmalloc demo | [status](04-memory/STATUS.md) |
| 05 | [Concurrency and synchronization](05-concurrency/notes.md) | Char device race bug, then the fix | [status](05-concurrency/STATUS.md) |
| 06 | [Interrupts, timers, deferred work](06-interrupts/notes.md) | Timer and workqueue demo | [status](06-interrupts/STATUS.md) |
| 07 | [Device driver model](07-drivers/notes.md) | Char device driver, then a platform driver | [status](07-drivers/STATUS.md) |
| 08 | [Filesystems, networking, debugging](08-fs-net-debug/notes.md) | procfs/sysfs entries, then tracing | [status](08-fs-net-debug/STATUS.md) |

Suggested pairing: 01+02, then 03+04, then 05+07 followed by 06, then 08.

## Learning loop (per topic)
1. Read the concept (CSAPP).
2. Read how xv6 or denny_os does it.
3. Read the same thing in the Linux source.
4. Write the small project and run it in QEMU.
5. Write the notes in your own words.
6. Update the topic's STATUS.md and DEVLOG.md, commit, tag topic-NN-done.

## Layout
- NN-topic/: notes.md (theory), code/ (the project), STATUS.md and DEVLOG.md (state and history for that topic).
- PROJECTS.md: registry of all projects. projects/: extra projects. templates/project/: templates for new projects.
- references/: books index, topic-to-section map (map.md), web links (links.md), shared/ (freely licensed files).
- labs/: the two external OS repos and templates for their log files.
- tools/: setup and run scripts (written during topic 01).

## Adding books, links and projects
See references/README.md (books), references/links.md (web links) and PROJECTS.md (projects).

## Environment (planned)
WSL2 Ubuntu as the build host, QEMU for x86_64, a busybox initramfs, gdb.
The kernel source tree is kept outside this repo; only patches and modules are committed.
Kernel version: 6.18 LTS planned. Confirm on kernel.org when setting up.

## References policy
Copyrighted books are never committed here. They live in a separate private repo that is cloned into references/local/library (see references/README.md).
Freely licensed material may live in references/shared/ with its license note.

## License
Code: GPL-2.0-only (see LICENSE). Notes license: to be decided.
