This section shows how to build and install the TransProc compiler toolchain used to build migrate-able benchmarks.

Clone popcorn compiler and checkout the stack_pop [branch](https://github.com/ssrg-vt/popcorn-compiler/tree/stack_pop) locally. 

Install all the popcorn compiler prerequisites and run
```
python3 install_compiler.py --install-all
```
This will take a while and will build and install the TransProc compiler toolchain required to build binaries that can be migrated on the TransProc environment. The toolchain will be installed under `/usr/local/stack_pop/`.

Create a softlink of the stack_pop directory and call it popcorn.
```
sudo ln -s /usr/local/stack_pop/ /usr/local/popcorn
```
This is necessary as we have configured the compiler name as popcorn, in the benchmark makefile recipes.