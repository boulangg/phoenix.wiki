# Install patched GDB

Requires libcurses5-dev, checkinstall, texinfo packages

* Download the lastest version of GDB (7.9.1).
* Extract it in the /opt folder.
* Apply the patch: https://sourceware.org/bugzilla/attachment.cgi?id=8512&action=diff (depending on the GDB version the line numbers might not correspond). This patch allows GDB to be able to swith architecture (from x86 to x64) at runtime.

```
cd /opt/gdb-7.9.1
mkdir build
cd build
../configure
make -j
sudo checkinstall
```

In the check install process, choose the following options:
* Description: GDB 7.9.1 patched to allow runtime switch between x86 and x64.
* 2 - Name: gdb-patched
* 3 - Version: 7.9.1.1

To uninstall it later, just run:
```
sudo dpkg -R gdb-patched
```