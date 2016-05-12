## Getting started with MIPS Dartino

## What to do first?

1. Install depot tools (to get gclient, git cl, and ninja):
Confirm git is installed. git 2.2.1+ recommended.
Fetch depot tools:
`$ git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git`
Add depot_tools to your PATH:
`$ export PATH=`pwd`/depot_tools:"$PATH"`
2. Build qemu:
If you have already built the qemu skip this step.
Get the source:
`$ git clone git://git.qemu-project.org/qemu.git`
`$ cd qemu`
`$ ./congure`
`$ make -j8`
3. Get MIPS cross-compilation toolchain:
Suggest using Codescape SDK 2015.06-05.
`$ wget http://codescape-mips-sdk.imgtec.com/components/toolchain/2015.06-05/Codescape.GNU.Tools.Package.2015.06-05.for.MIPS.MTI.Linux.CentOS-5.x86\_64.tar.gz`
4. Install and setup binfmt misc to run MIPS little endian binaries:
Install the binfmt misc package on Ubuntu 14.04 with the following command:
`$ sudo apt-get install binfmt-support`
Write a script to run MIPS32 little endian binaries. Replace the base variable with your path to where you
installed Codescape SDK 2015.06-05 and replace the qemu variable with the path to the mips32-linux-user/qemu-
mips32 previously built QEMU binary.
`#!/bin/bash`
`qemu=/path/to/qemu/mipsel-linux-user/qemu-mipsel`
`exec $qemu $*`
The script should be able to take a MIPS32 little endian binary and all it's options and run it under QEMU.
A simple test is to cross compile "hello world" for MIPS32 little endian. Then, use your script to see that it
correctly prints out "hello, world".
Setup binfmt misc to run your script when the kernel detects it's trying to run a MIPS32 little endian binary.
Here is the command to setup binfmt for MIPS32 little endian using your MIPS32 little endian script:
`$ sudo update-binfmts --install mipsel-qemu /path/to/binfmts/mips32_qemu.sh --`
`magic '\x7fELF\x01\x01\x01\x00\x01\x00\x00\x00\x00\x00\x00\x00\x02\x00\x08'`
`--mask '\xff\xff\xff\xff\xff\xff\xff\x00\xff\xff\xff\xff\xff\xff\xff\xff\`
`xfe\xff\xff' --credentials yes --package qemu-user-static`
5. Getting the Sources:
`$ mkdir dartino`
`$ cd dartino`
`$ fetch dartino`
`$ cd sdk`
6. Updating your checkout:
`$ git checkout <id>`
7. Get MIPS related changes:
`$ git checkout -b mips`
`$ git remote add`
`$ git fetch progress prune alt username@drina:/proot/mips/dart/repo/dartino_new/sdk/`
`$ git branch set-upstream-to=alt/master mips`
`$ git pull`
8. Set up cross-compilation environment:
`$ export PATH=/path/to/Codescape/SDK/2015.06-05:$PATH`
`$ export`
`LDSO_PATH=/path/to/Codescape/SDK/2015.06-05/sysroot/mipsel-r2-hard/lib/ld.so.1`
`$ export LD_R_PATH=/path/to/Codescape/SDK/2015.06-05/sysroot/mipsel-r2-`
`hard/lib:/path/to/Codescape/SDK/2015.06-05/sysroot/mipsel-r2-`
`hard/usr/lib:/path/to/Codescape/SDK/2015.06-05/mips-mti-linux-gnu/lib/mipsel-r2-hard/lib`
9. Building Dartino for MIPS (cross-compiling for MIPS):
`$ ninja -t clean`
`$ ninja`
`$ ninja -C out/DebugXMIPS -t clean`
`$ ninja -C out/DebugXMIPS`
10. Testing Dartino for MIPS:
`$ tools/test.py build-before-testing=0 run-gclient-hooks=0 -axmips`

