# References index

Every reference is listed here with how to reach it from any computer. Web links are in references/links.md.

| Key | Title | Access | Where |
|---|---|---|---|
| CSAPP3 | Computer Systems: A Programmer's Perspective, 3rd edition (Global Edition), Bryant and O'Hallaron | private | private library repo: books/CSAPP3.pdf (clone path below) |
| XV6BOOK | xv6: a simple, Unix-like teaching operating system, rev5 (2 Sep 2025), Cox, Kaashoek, Morris | link + private copy | https://pdos.csail.mit.edu/6.1810 ; source: https://github.com/mit-pdos/xv6-riscv ; text copy: private library books/XV6BOOK-rev5.txt |
| LITTLEOS | The little book about OS development, Helin and Renberg (2015-01-19) | shared | references/shared/little_OS_development.pdf ; original: https://github.com/littleosbook/littleosbook |
| KDOCS | Linux kernel documentation | link | https://www.kernel.org/doc/html/latest/ |
| OSDEV | OSDev wiki | link | http://wiki.osdev.org/Main_Page |

Access types:
- shared: the file is in this repo because its license allows it.
- link: open the URL.
- private: kept in the private library repo, never in this public repo.

## Private library repo
Books that must not be public live in a separate private GitHub repo: sc2liao/linux-kernel-library (private).
On every computer, clone it inside this repo's ignored folder:

```
git clone https://github.com/sc2liao/linux-kernel-library.git references/local/library
```

Then CSAPP3 is at references/local/library/books/CSAPP3.pdf. This public repo ignores references/local/ and all *.pdf files except references/shared/, so a book cannot be committed here by accident.
Never make the library repo public. A private copy is for your own use; check each book's terms.

## Adding a new book
1. Add the file to the library repo under books/, commit and push it there.
2. Add a row above with a short key (for example OSTEP) and its access type.
3. Add its chapters to references/map.md.
4. Cite it in notes as [KEY section], for example [CSAPP3 8.1.3].
5. If the license allows sharing, you may put it in references/shared/ with a license note instead.

## Adding a web link
Add a row to references/links.md (steps are at the bottom of that file).
