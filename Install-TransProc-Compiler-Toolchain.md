This section shows how to build and install the TransProc compiler toolchain used to build migrate-able benchmarks.

Clone popcorn compiler and checkout the stack_pop [branch](https://github.com/ssrg-vt/popcorn-compiler/tree/stack_pop) locally. 

Install all the popcorn compiler prerequisites and run
```
python3 install_compiler.py --install-all
```
This will take a while and will build and install the TransProc compiler toolchain required to build binaries that can be migrated on the TransProc environment.
