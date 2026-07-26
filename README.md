# FogOS

![FogOS](docs/fogos.gif)

A 64-bit RISC-V operating system, built on top of [MIT's xv6](https://pdos.csail.mit.edu/6.1810/).

xv6 provides the base: a multiprocessor kernel, virtual memory, a crash-safe logging filesystem, and a small set of Unix utilities. Everything documented below is what I built on top of it — nine new system calls, a priority scheduler, physical page reference counting, anonymous memory mapping, a build-time syscall tracer, a shell written from scratch, and a rewritten heap allocator.

It runs on bare metal under QEMU. No host OS underneath, no libc.

---

## Quick start

Requires a `riscv64` GNU toolchain and `qemu-system-riscv64`.

```sh
make qemu          # build and boot FogOS in QEMU
                   # (exit with Ctrl-A then X)
```

Once booted:

```sh
$ shell                      # my shell
$ strace ls                  # trace every syscall a program makes
$ benchmark wc README.md     # time a command, count its syscalls
$ freemem                    # free memory, in KB
$ mt90                       # allocator stress test + heap map
$ compress_test              # RLE round-trip test suite
```

---

## Kernel

### Auto-generated syscall tracing

`strace_on()` sets a per-process flag; every subsequent syscall prints its name, decoded arguments, and return value.

The decoder isn't hand-written. `generate-traces.sh` parses `user/usys.pl` and `user/user.h` at build time and emits `kernel/strace.h`, deriving argument names and printf format specifiers directly from the C prototypes. A `/*str*/` comment annotation marks pointers that should render as strings rather than addresses:

```c
int mkdir(const char* /*str*/ path);   →   [3|sh] mkdir(path = "a/b") = 0
```

Add a syscall to `usys.pl` and it becomes traceable with no extra work. The Makefile wires this in as a real build dependency, so the tracer can't drift out of sync with the syscall table.

### Priority scheduler

Stock xv6 round-robins flatly over the process table. My scheduler finds the highest priority among `RUNNABLE` processes, then descends through priority levels, giving higher-priority processes proportionally more turns. Priority is exposed through a `nice` syscall (`0`–`3`, `0` highest, stored as `priority = 3 - nice`) and inherited across `fork`. Run `spinner` under different `nice` values to watch it take effect.

### Physical page reference counting

`kalloc.c` keeps a refcount per physical page, indexed by `(pa - KERNBASE) / PGSIZE`. `kalloc` sets it to 1 inside the freelist lock; `kfree` decrements and only returns a page to the freelist when the last reference drops, panicking on underflow. This is the substrate copy-on-write fork needs, and it's what makes shared mappings across `fork` safe from double-frees. `kfreepages()` walks the freelist to report what's left.

### Anonymous mmap

Each process gets a region growing *downward* from below the user stack (`TRAPFRAME - USERSTACK * PGSIZE`), tracked by `p->mmap` and `p->mmap_pages`. Each `mmap()` call allocates a page, zeroes it, and maps it `PTE_R | PTE_W | PTE_U` at the next address down.

`fork` re-maps the child's mapped pages onto the same physical frames and bumps their refcounts, so the region is shared between parent and child rather than copied. `freeproc` unmaps it on exit. Exercised by `mmap` and `mmaptest`.

### getcwd

xv6 has no notion of an absolute path for the working directory — the kernel holds only an inode pointer. Mine walks *up* the tree from the cwd inode via `..`, scanning each parent's directory entries to recover the name of the child it came from, building the path backwards from the end of the buffer and then sliding it into place. `diriname()` does the per-directory reverse lookup.

### Shebang execution

`kexec` peeks at the first two bytes of the target; on `#!` it reads the interpreter path, rewrites `argv` to put the interpreter first and the script second, releases its inode and ends its log transaction, then re-enters `kexec`. So `#!/crash` at the top of a script works the way it does on Unix.

### wait2

Extends `wait` to also copy out the exiting child's cumulative syscall count, tracked per-process in `syscall()`. This is the primitive `benchmark` is built on.

### Wall-clock time and power control

`clock()` reads the goldfish-RTC MMIO registers for nanosecond-resolution time. `shutdown()` and `reboot()` write magic values to QEMU's `virt` test device to actually halt or reset the machine. `freemem()` reports free memory in KB.

---

## User space

### shell

Written from scratch, alongside the xv6 `sh`:

- prompt showing exit status, command number, and absolute working directory: `[0]-[12]-[/a/b/c]$`
- 100-entry ring-buffer history; `history` and `history -t` (per-command wall-clock duration in ms, measured with `clock()`)
- history expansion: `!!` for the last command, `!5` by number, `!prefix` for the most recent match
- comment stripping, blank-line handling, `cd` and `exit` builtins
- script mode — `shell foo.sh` runs non-interactively with prompts suppressed
- a hand-written tokenizer (`strspn`/`strcspn`/`next_token`), since there's no libc to lean on

`1.sh` through `4.sh` are the conformance scripts it's tested against, covering the edge cases: bad commands still enter history, empty lines don't, comments are stripped before execution.

I also extended the original `sh` with script-file arguments, `#` comment handling, and a `/`-prefix fallback so bare command names resolve.

### Heap allocator

`user/umalloc.c`, a ~500-line rewrite. Doubly-linked block list over page-granular `sbrk` regions:

- three selectable free-space-management policies — first fit, best fit, worst fit, via `malloc_setfsm`
- the free bit packed into the low bit of the size field, which is free real estate because every size is 16-byte aligned
- block splitting with a minimum-split threshold, and coalescing on free
- `calloc`, `realloc`, plus named allocations (`malloc_name`) and `malloc_print` to dump an annotated map of the heap

`mt70`, `mt80`, and `mt90` stress it and visualize the resulting layout.

### Compression

`compress -c` / `-d` implements run-length encoding over file *and* stream modes, so it composes with pipes and redirection under `sh`. Format is a stream of `[count][value]` pairs with runs split at 255. See [docs/compress.md](docs/compress.md). `compress_test` round-trips empty files, long runs, and full 0x00–0xFF binary data.

### Utilities

`about` · `benchmark` (times a command and counts its syscalls) · `catlines` · `clear` · `clock` · `fnr` (stream find-and-replace) · `freemem` · `leetify` · `mmap` · `nice` · `opt_cat` (buffered `cat`, a direct throughput comparison against the naive one) · `pwd` · `reboot` · `shutdown` · `spinner` · `strace` · `tolower`

Plus `getline` and `fgets` added to the user library.

### C debugging exercises

`broken.c` is a set of deliberately buggy C functions — read-only string literals, dangling pointers, uninitialized reads, format overflows, off-by-ones — each fixed with a written explanation of the underlying fault.

---

## Layout

```
kernel/       kernel source; strace.h is generated at build time
user/         user programs and the user-space C library
mkfs/         builds the initial filesystem image
docs/         per-feature documentation
*.sh          shell conformance scripts, baked into fs.img
test-xv6.py   scripted QEMU test driver
```

Scripted testing, without typing at the console:

```sh
./test-xv6.py usertests      # full user-space test suite
./test-xv6.py -q usertests   # quick pass
./test-xv6.py crash          # crash-recovery tests
```

## System calls added

`shutdown` · `reboot` · `clock` · `strace_on` · `wait2` · `nice` · `getcwd` · `freemem` · `mmap`

---

## License

MIT — see [LICENSE](LICENSE). Built on xv6-riscv, © 2006–2022 Frans Kaashoek, Robert Morris, and Russ Cox; see [xv6-LICENSE](xv6-LICENSE) and [xv6-README](xv6-README).
