Welcome to the TransProc wiki!

TransProc supports live migration of natively compiled Linux applications across CPUs of different architectures.

TransProc leverages [CRIU](https://github.com/checkpoint-restore/criu) to dump a running Linux process. Our extended [CRIT](https://criu.org/CRIT) tool can transform the CRIU-generated process image into a format that can run on another architecture. The transformed process image can then be restored on a CPU of a different architecture.

Currently, TransProc supports process migration across `x86-64` and `aarch64` CPUs. TransProc uses [LLVM's stack maps](https://llvm.org/docs/StackMaps.html) to generate stack and register metadata (e.g., live value locations at cross-architecture migration points). TransProc leverages the [Popcorn Linux compiler](http://popcornlinux.org/index.php/download/download-arm-x86) for generating this metadata. Using the metadata, TransProc implements a cross-architecture transformation logic on the CRIU-dumped images to transform the process's stack and register format from the source ABI format to the destination ABI format. Since the CRIU-dumped images are transformed externally, the images are devoid of any embedded transformation logic, which improves security (e.g., TransProc's images are almost identical to CRIU's images). 

TransProc consists of two parts:
- An extended CRIU
- TransProc compiler toolchain

This repository provides the CRIU wrapper. The compiler toolchain can be found on [this](https://github.com/ssrg-vt/popcorn-compiler/tree/stack_pop) branch of the Popcorn compiler repository.

## Getting Started
To get started with TransProc:

- Setup an x86-64 + aarch64 environment either using [virtual machines](https://github.com/ssrg-vt/TranProc/wiki/Emulated-Environment-Setup) (recommended) or on [bare-metal](https://github.com/ssrg-vt/TranProc/wiki/Bare-Metal-Setup) (a RaspberryPi + a x86-64 server)
- [Install TransProc within the setup](https://github.com/ssrg-vt/TranProc/wiki/Build-TransProc)
- [Install the TransProc compiler toolchain to generate tranform-able binaries](https://github.com/ssrg-vt/TranProc/wiki/Install-TransProc-Compiler-Toolchain) (optional)
- [Build the benchmarks](https://github.com/ssrg-vt/TranProc/wiki/Build-the-benchmarks) (optional)
- [Migrate a "Hello World" program](https://github.com/ssrg-vt/TransProc/wiki/Migrate-a-Simple-Program) (recommended)
- [Migrate processes across architectures](https://github.com/ssrg-vt/TransProc/wiki/Migrate-Processes-across-Different-Architectures) (advanced)
- [Stack shuffle process](https://github.com/ssrg-vt/TransProc/wiki/Stack-Shuffle)
  
Note: It is recommended to try the simple "Hello World" program migration on VMs provided by us before moving on to the advanced ones. Once this is done, the user will have a decent understanding on how the setup is supposed to be done and they can start migrating advanced tests on custom built kernels.

Note: You can skip the compiler toolchain and benchmark building steps. All the necessary benchmarks are provided within the `test` directory of this repository.

## Contacts
Please contact Abhishek Bapat (abapat28@vt.edu) or Xiaoguang Wang (xiaoguang@vt.edu) for any questions. 