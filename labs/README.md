# Labs

All projects, including these two, are registered in PROJECTS.md.

Two OS projects are developed alongside the Linux topics. Each is its own repo with its own history and toolchain.
They are linked from here instead of being copied in.

| Lab | Repo | Architecture / tools | Built from | Linked topics | Status |
|---|---|---|---|---|---|
| denny_xv6 | https://github.com/sc2liao/denny_xv6 | RISC-V, QEMU; builds on Windows with git-bash | MIT xv6-riscv (XV6BOOK) | 02-08 | Builds on Windows; one commit |
| denny_os | https://github.com/sc2liao/denny_os | x86 32-bit, Bochs, NASM, GRUB Legacy | The little book about OS development (LITTLEOS) | 01 (boot), then 02, 04, 06 | At Little OS Ch.3 "Getting to C" |

## How they connect to the topics
- In each topic's notes.md, the section "Other OS code I read" names the matching xv6 file or Little OS chapter.
- Suggested labs: topic 02, add a syscall to denny_xv6 before doing it in Linux. denny_os follows the Little OS chapters in step with topics 04 (paging) and 06 (interrupts).

## Log files for the lab repos
Copy the files in labs/templates/ into the root of each lab repo and fill in the placeholders:
AGENTS.md, STATUS.md, DEVLOG.md. This lets any AI model pick up where the last one stopped.
