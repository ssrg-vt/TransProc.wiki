This page shows how to migrate a running process from `x86-64` to `aarch64` once the entire setup is in place. The steps demonstrated here are the same for both emulated as well as bare-metal environments.

## Directory Structure
To migrate a process, we need to make sure that the ELF images are present on both `x86-64` and `aarch64` machines in the exact same folder structure. For example if we want to spawn and migrate the `bt` benchmark from SNU_NPB the folder structure should look like this in both x86-64 and aarch64 side:
```
.
├── bin
│   ├── bt_aarch64
│   └── bt_x86-64
└── bt
```
The folder containing the binary bt should contain another directory called bin. This directory should contain both bt_x86-64 and bt_aarch64. The file bt in the outermost directory should be a copy of the x86-64 binary on x86-64 machine and aarch64 binary on aarch64 machine.

## Spawn and migrate
Once the folder structure is in place, we are now ready to spawn an application and migrate it to its destination.
We support two types of benchmarks, SNU-NPB benchmarks do not run within a loop and hence need to be manually held at a migration point. Redis runs within a loop and can be scheduled to be held at migration point on demand. 

There are 4 main steps binary migration:
- Suspend : Suspend a process at migration point
- Dump : Criu dump the process
- Recode : Transform the process images to be restored on destination
- Copy : Copy the criu artifacts to destination
- Restore : Criu restore the process on destination

### Suspend
To suspend any of the SNU-NPB benchmarks at migration points we need to run the following command:
```
~/TransProc/tools/debugger <bin> <addr>
```
Where bin is the name of the binary and addr is the address where we need to suspend the application to be able to transform it.
For eg if we want to transform bt:
```
~/TransProc/tools/debugger bt 0x501242
```

The following table lists migration point addresses for all SNU-NPB benchmarks:
|Benchmark|Address  |
|---------|---------|
|bt       |0x501242 |
|cg       |0x501052 |
|dc       |0x503d59 |
|ep       |0x501557 |
|ft       |0x5039ee |
|is       |0x501f0c |
|lu       |0x5036f3 |
|mg       |0x50155d |
|sp       |0x50a442 |
|ua       |0x5207ae |

For redis, simply run redis on x86-64:
```
./redis-server
```
Then check the pid of the spawned process:
```
pidof redis-server
```
Finally, to suspend Redis at the nearest migration point run:
```
~/TransProc/tools/tracer <pid>
```
Where <pid> is the pid of redis-server

### Dump
Once the process is suspended at a migration point use criu dump on it
```
~/TransProc/criu-3.15/criu/criu dump -vv -o dump.log -t <pid> --shell-job
```
<pid> is the pid of the process to be migrated.

### Recode
This is the step that transforms the criu binaries such that they can be restored on aarch64.
Run:
```
~/TransProc/criu-3.15/crit/crit recode . ./aarch64/ aarch64 <bin_name> ./bin/ y
```
Where <bin_name> is the name of the process to be migrated. For eg. run the following for bt:
```
~/TransProc/criu-3.15/crit/crit recode . ./aarch64/ aarch64 bt ./bin/ y
```
This will create a directory called `aarch64` which will contain the transformed images.

### Copy
This step involves copying over the transformed images to destination. Copy the images to the same directory in the destination.
For example if migrating bt the folder structure in source will look as follows:
```
.
├── aarch64
│   ├── core-1095.img
│   ├── fdinfo-2.img
│   ├── files.img
│   ├── fs-1095.img
│   ├── ids-1095.img
│   ├── inventory.img
│   ├── mm-1095.img
│   ├── pagemap-1095.img
│   ├── pages-1.img
│   ├── pstree.img
│   ├── seccomp.img
│   ├── timens-0.img
│   └── tty-info.img
├── bin
│   ├── bt_aarch64
│   └── bt_x86-64
├── bt
├── core-1095.img
├── dump.log
├── fdinfo-2.img
├── files.img
├── fs-1095.img
├── ids-1095.img
├── inventory.img
├── mm-1095.img
├── pagemap-1095.img
├── pages-1.img
├── pstree.img
├── seccomp.img
├── stats-dump
├── timens-0.img
└── tty-info.img
```
Copy all the files from the aarch64 directory into the outermost directory on destination.
For example, before copying the files the destination folder should look like:
```
.
├── bin
│   ├── bt_aarch64
│   └── bt_x86-64
└── bt
```
After copying the files it should look like:
```
.
├── bin
│   ├── bt_aarch64
│   └── bt_x86-64
|── bt
├── core-1095.img
├── fdinfo-2.img
├── files.img
├── fs-1095.img
├── ids-1095.img
├── inventory.img
├── mm-1095.img
├── pagemap-1095.img
├── pages-1.img
├── pstree.img
├── seccomp.img
├── timens-0.img
└── tty-info.img
```
How to copy depends on the environment, for a bare-metal environment with shared network simply scp the files. 
For an emulated setup, the files have to be first copied on the host from source VM and then to the destination from the host via scp.
As mentioned previously, the src and destination ssh ports are forwarded to 5555 and 5556 on the host.

### Restore
Once all the files are copied, stay on the destination side within the directory where the files were copied and run criu restore:
```
~/TransProc/criu-3.15/criu/criu restore -vv -o restore.log --shell-job
```
This will spawn the migrated process in a suspended state.
Note its pid with the `pidof` command.

Run the following to continue running the transformed application:
```
kill -SIGCONT <pid>
```
where <pid> is the pid of the restored process.