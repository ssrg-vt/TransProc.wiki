Welcome to the TransProc wiki!

TransProc supports live migration of natively compiled Linux applications across servers with CPUs of different architectures. TransProc not only supports live-migration on VMs but also on bare-metal. 

TransProc builds on top of [criu](https://github.com/checkpoint-restore/criu) to dump a running binary and then transforms the criu generated artifacts to support restoration on servers of different architecture. Currently TransProc supports migration on x86-64 and aarch64 CPUs. TransProc uses LLVM's stack maps to generate stack and register metadata and implements a stack and register transformation logic leveraging the generated metadata. It does this on criu dumped images and hence does not involve injecting transformation runtime within the binary image improving security.

There are two main parts to TransProc:
- CRIU wrapper
- TransProc compiler toolchain

This repository provides the CRIU wrapper and the compiler toolchain can be found on [this](https://github.com/ssrg-vt/popcorn-compiler/tree/stack_pop) branch of the popcorn compiler repository.

## Getting Started
In order to get started with TransProc, we need to:

- Setup an x86-64 + Aarch64 environment (either [bare-metal](https://github.com/ssrg-vt/TranProc/wiki/Bare-Metal-Setup) or [emulated](https://github.com/ssrg-vt/TranProc/wiki/Emulated-Environment-Setup))
- [Install TransProc within the setup](https://github.com/ssrg-vt/TranProc/wiki/Build-TransProc)
- [Install the TransProc compiler toolchain to generate tranform-able binaries](https://github.com/ssrg-vt/TranProc/wiki/Install-TransProc-Compiler-Toolchain)
- [Build the benchmarks](https://github.com/ssrg-vt/TranProc/wiki/Build-the-benchmarks)
- [Migrate binaries](https://github.com/ssrg-vt/TranProc/wiki/Migrate-Binaries)

## Contacts
Please contact Abhishek Bapat (abapat28@vt.edu) or Xiaoguang Wang (xiaoguang@vt.edu) for queries and concerns. 