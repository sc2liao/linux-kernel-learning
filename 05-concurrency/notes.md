# Topic 05: Concurrency and synchronization

Status: see STATUS.md in this folder

## What to learn
- Races and critical sections
- Spinlocks, mutexes, atomics, RCU
- Memory ordering
- Atomic context: what you must not do while holding a spinlock

## References
CSAPP3 Ch.12, 8.5.6 | XV6BOOK Ch.7, Ch.11 | LITTLEOS Ch.14 (difficulties with preemption)

(Keys are defined in references/README.md; section mapping is in references/map.md.)

## Concepts
Write the theory here in your own words. Do not copy passages from books.

## Other OS code I read
xv6: kernel/spinlock.c, kernel/sleeplock.c. Pair this topic with 07.

## Linux source I read
- (file paths and what you learned)

## Project
Char device with a deliberate race bug, then the fix with a mutex or spinlock

How to build and run: see code/README.md.

## What I learned
-

## Open questions
-
