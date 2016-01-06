### How kernel load, parse and execute ELF executable file

If you type program name in Bash like this

    $ ls

Linux will do following steps to run your program

- Invoke system call `fork()` to create a new process
- Pass parameters `ls` to system call `exec()` to load and run program. Inside kernel, `exec()` is implemented by `do_execve_common()`.

<pre>

    Breakpoint 2, do_execveat_common (fd=-100, filename=0xffff880017885000, flags=0, argv=..., envp=...) at fs/exec.c:1478
    1478    static int do_execveat_common(int fd, struct filename *filename,
    $2 = {name = 0xffff88001788501c "/bin/ls", uptr = 0xe02a80 "/bin/ls", aname = 0x0, refcnt = 1,
      iname = 0xffff88001788501c "/bin/ls"}
    #0  do_execveat_common (fd=-100, filename=0xffff880017885000, flags=0, argv=..., envp=...) at fs/exec.c:1478
    #1  0xffffffff81161497 in do_execve (filename=<optimized out>, __argv=<optimized out>, __envp=<optimized out>) at fs/exec.c:1628
    #2  0xffffffff811616e9 in SYSC_execve (envp=<optimized out>, argv=<optimized out>, filename=<optimized out>) at fs/exec.c:1709
    #3  SyS_execve (filename=<optimized out>, argv=14690888, envp=14690904) at fs/exec.c:1707
    #4  0xffffffff81826e95 in ?? () at arch/x86/entry/entry_64.S:425
    #5  0xffffffff81826b97 in ?? () at arch/x86/entry/entry_64.S:186
    #6  0x0000000000000001 in ?? ()

</pre>

`do_execve_common()` will do following steps:

- Initialize page table

<pre>

    Breakpoint 4, pgd_alloc (mm=0xffff88000001c380) at arch/x86/mm/pgtable.c:355
    355 {
    #0  pgd_alloc (mm=0xffff88000001c380) at arch/x86/mm/pgtable.c:355
    #1  0xffffffff8104c48f in mm_alloc_pgd (mm=<optimized out>) at kernel/fork.c:528 <-- this function is last level which is arch-independent.
    #2  mm_init (mm=0xffff88000001c380, p=0xffff88001624c500) at kernel/fork.c:618
    #3  0xffffffff8104ca2d in mm_alloc () at kernel/fork.c:669
    #4  0xffffffff81161082 in bprm_mm_init (bprm=<optimized out>) at fs/exec.c:367
    #5  do_execveat_common (fd=-100, filename=<optimized out>, flags=0, argv=..., envp=...) at fs/exec.c:1555
    #6  0xffffffff81161497 in do_execve (filename=<optimized out>, __argv=<optimized out>, __envp=<optimized out>) at fs/exec.c:1628
    #7  0xffffffff811616e9 in SYSC_execve (envp=<optimized out>, argv=<optimized out>, filename=<optimized out>) at fs/exec.c:1709
    #8  SyS_execve (filename=<optimized out>, argv=14690888, envp=14690904) at fs/exec.c:1707
    #9  0xffffffff81826e95 in ?? () at arch/x86/entry/entry_64.S:425
    #10 0xffffffff81826b97 in ?? () at arch/x86/entry/entry_64.S:186
    #11 0x0000000000000001 in ?? ()

</pre>

- Check the type of program. If the type of program is ELF, kernel will use function `load_elf_binary()` to load and parse ELF file.

<pre>
    Breakpoint 3, load_elf_binary (bprm=0xffff88001620f300) at fs/binfmt_elf.c:665
    665 {
    #0  load_elf_binary (bprm=0xffff88001620f300) at fs/binfmt_elf.c:665
    #1  0xffffffff8115f46c in search_binary_handler (bprm=0xffff88001620f300) at fs/exec.c:1422
    #2  0xffffffff811612c3 in exec_binprm (bprm=<optimized out>) at fs/exec.c:1464
    #3  do_execveat_common (fd=<optimized out>, filename=<optimized out>, flags=0, argv=..., envp=...) at fs/exec.c:1584
    #4  0xffffffff81161497 in do_execve (filename=<optimized out>, __argv=<optimized out>, __envp=<optimized out>) at fs/exec.c:1628
    #5  0xffffffff811616e9 in SYSC_execve (envp=<optimized out>, argv=<optimized out>, filename=<optimized out>) at fs/exec.c:1709
    #6  SyS_execve (filename=<optimized out>, argv=14690888, envp=14690904) at fs/exec.c:1707
    #7  0xffffffff81826e95 in ?? () at arch/x86/entry/entry_64.S:425
    #8  0xffffffff81826b97 in ?? () at arch/x86/entry/entry_64.S:186
    #9  0x0000000000000001 in ?? ()
</pre>

- Function `load_elf_binary()` will parse the ELF header, and get information of every segment. According information from ELF header, `load_elf_binary()` invokes `elf_map()` to map *segments* to virtual address space in loop.

- If all segments are loaded successfully, kernel change PC to entry point of ELF, then start run program.

### How to support Iso-X in kernel

- During initializing page table of process, we need to create new *Compartment* page table (CPT).
- During parsing ELF header in `load_elf_binary()`, we need to know which segment is compartment.
- During using `elf_map()` to put segment to memory, we need use instruction `comp_init` to create a virtual memory area.
- If a page fault occurs and memory access request is inside compartment, we should use `page_map` to allocate a free physical page and map it to CPT.
