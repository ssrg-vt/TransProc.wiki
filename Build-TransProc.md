This page shows how to install all the necessary dependencies and build all components of TransProc within the environment setup.

On **each node** (e.g., VMs), you need to install the required package first. You can refer to the criu project [page](https://criu.org/Installation) for detailed information. Here is an example of the packages needed for Ubuntu 20.04:
```
sudo apt install -y libprotobuf-dev libprotobuf-c-dev protobuf-c-compiler protobuf-compiler python-protobuf \
    pkg-config libnl-3-dev libnet-dev libcap-dev libbsd-dev
```
Build `criu-3.15` and tools for inserting a breakpoint (code migration point):
```
❯ pwd
/home/ubuntu/TransProc
❯ make -C criu-3.15/
❯ make -C tools/
```
After this step, you should have CRIU/CRIT binaries generated:
```
❯ find . -type f \( -name criu -o -name crit \)
./criu-3.15/crit/crit
./criu-3.15/criu/criu
❯ ls tools
attach_pid  debugger  tracer ...
```
The python code provided in this repository has the following dependencies:
`pyelftools, jsonpath-ng, pyro4, psutil ,scp, protobuf==3.20, capstone, keystone and keystone-engine`.
Install them as follows:
```
pip install pyelftools jsonpath-ng pyro4 psutil scp protobuf==3.20 capstone keystone keystone-engine
```
Do the above for both pip2 (python2) and pip3 (python3).
Although this code is tested for both python2 and python3, it is strongly recommended to use python3 and pip3. 