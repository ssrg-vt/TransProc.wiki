vDSO pages are dumped by CRIU within the pages.img file. CRIU expects correct vDSO page to be in memory before a successful restore and checks for the magic value of vDSO pages embedded within pages.img file. If this does not match, restoration may fail.

It is recommended to use the versions of the kernel provided in this repository, however if a newer version of the kernel has to be tried we need to update the repository with vDSO pages.

The steps to do this are as follows:
1. Create an arbitrary process dump on both x86-64 and aarch64 hosts. Follow the steps here: https://criu.org/Simple_loop to create a process dump on both x86-64 and aarch64 hosts.
2. Run the command: `cd /path/to/Simple_loop/process/dump` to navigate to the dir where the process was dumped.
3. Run the command: `/path/to/TransProc/criu-3.15/crit/crit vdso_init .` while staying in the context of the directory.

This will replace the files `/path/to/TransProc/criu-3.15/lib/py/templates/x86_64_vdso.img.tmpl` and `/path/to/TransProc/criu-3.15/lib/py/templates/aarch64_vdso.img.tmpl`

There two files are the vDSO ELF templates for your x86-64 and aarch64 hosts. The repository which runs the `crit recode` command should be correctly initialized with these ELF templates for correct transformation and restore.

It is recommended that the kernel images provided by us are used as that obviates the need for re-initializing vDSO.