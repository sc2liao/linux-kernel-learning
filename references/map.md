# Topic to reference map

Web links per topic are in references/links.md.
Section numbers are from the books' own tables of contents.
Not yet checked against the books: CSAPP3 Ch.10-12 (taken from the standard 3rd edition layout).

| Topic | CSAPP3 | XV6BOOK | LITTLEOS |
|---|---|---|---|
| 01 Tooling and boot | Ch.1, Ch.7 | Ch.2 | Ch.2 First Steps, Ch.3 Getting to C |
| 02 System calls | 8.1, 8.1.3 (p.765), 8.3, 8.4 | Ch.1, Ch.4 (4.3, 4.4) | Ch.7, Ch.11, Ch.13 |
| 03 Processes and scheduling | 8.2, 8.4, 8.5 | Ch.8, Ch.9 | Ch.14 |
| 04 Memory | Ch.9, Ch.6 | Ch.3, Ch.5 | Ch.8, Ch.9, Ch.10 (and Ch.5) |
| 05 Concurrency | Ch.12, 8.5.6 | Ch.7, Ch.11 | Ch.14 (difficulties) |
| 06 Interrupts | 8.1 | Ch.4, Ch.6 | Ch.6, Ch.14 (timer) |
| 07 Drivers | Ch.10 | Ch.6 | Ch.4 |
| 08 Filesystems, networking, debugging | Ch.10, Ch.11 | Ch.10 | Ch.12 |

## xv6 source files per topic
01 Makefile, kernel/entry.S | 02 kernel/syscall.c | 03 kernel/proc.c | 04 kernel/vm.c, kernel/kalloc.c |
05 kernel/spinlock.c, kernel/sleeplock.c | 06 kernel/trap.c, kernel/plic.c | 07 kernel/uart.c, kernel/virtio_disk.c | 08 kernel/fs.c, kernel/log.c

## Notes on differences worth writing down
- Little OS is 32-bit x86 and passes C arguments on the stack (cdecl). CSAPP3 Ch.3 teaches x86-64, which passes arguments in registers.
- Little OS uses int 0x80 for system calls. Modern x86-64 Linux uses the syscall instruction (CSAPP3 8.1.3).
