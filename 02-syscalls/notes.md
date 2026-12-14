# Topic 02: System calls

Status: see STATUS.md in this folder

## What to learn
- Exceptions and traps: how a user program enters the kernel
- The x86-64 syscall path (the syscall instruction) versus the legacy int 0x80
- The syscall table and how arguments are passed
- Add your own syscall and call it from C
- Trace it with strace

## References
CSAPP3 8.1, 8.1.3 (p.765), 8.3, 8.4 | XV6BOOK Ch.1, Ch.4 (4.3-4.4) | LITTLEOS Ch.7, 11, 13

(Keys are defined in references/README.md; section mapping is in references/map.md.)

## Concepts
Write the theory here in your own words. Do not copy passages from books.

## Other OS code I read
xv6: kernel/syscall.c. Good lab: add a syscall to denny_xv6 first, then to Linux.

## Linux source I read
- (file paths and what you learned)

## Project
Add a custom syscall to the test kernel, a user-space test program, and an strace capture

How to build and run: see code/README.md.

## What I learned
-

## Open questions
-
