# Notes: Cross-Compiled C Application and Shared Library

## Development tools Used
- Toolchain: `aarch64--glibc--stable-2026.08-1` (Bootlin toolchain 2026.08-1)
- Cross-compiler: `aarch64-linux-gcc` 
- Compiler prefix: `aarch64-linux-`
- Host architecture: x86_64 Linux
- Target architecture: AArch64 (ARM64)
- C library: glibc

## Build Command
```bash
export CROSS_COMPILE=aarch64-linux- && make clean && make
```

#### Which compiler option produces position-independent code, and why is it used for shared-library objects?
Use the -fPIC flag (**Position-Independent Code**) when compiling shared-library object files, because shared libraries can be loaded at different memory addresses at runtime.

## Build Artifacts
- `hello` - ARM64 ELF executable (dynamically linked)
- `libmessage.so` - ARM64 ELF shared library
- `message.o` - ARM64 object file (position-independent code)

#### Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?
Cross-compilation builds binaries on a host for a different target architecture, and the resulting code only runs on matching target hardware.

## Runtime Loader Configuration
- **Choice: `$ORIGIN`-based RPATH**
- The executable has `RPATH: $ORIGIN` embedded in its dynamic section
- This tells the runtime dynamic loader to search for `libmessage.so` in the same directory as the executable
- No need for `LD_LIBRARY_PATH` environment variable, which requires users to remember to set it each time

## Verification Commands

### Architecture Check
```bash
file hello
# hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, not stripped

file libmessage.so
# libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, not stripped
```

### Dependency Inspection
#### Which `NEEDED` entry in `hello` records its dependency on your library?
The NEEDED entry is libmessage.so, added to hello's ELF dynamic section by the linker when building with -lmessage.
```bash
aarch64-linux-readelf -d hello | grep libmessage.so
# 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
```

#### Which library supplies the C output routine used by message.c?
The C output routine used by message.c (printf) is supplied by the C standard library (libc), specifically the shared library libc.so.6
```bash
aarch64-linux-readelf -d hello | grep libc.so
# 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

### Symbol Inspection
#### Where is print_message undefined, and where is it defined? 
`print_message` is undefined in `hello` and defined in `libmessage.so`, which `hello` references via its `NEEDED` ELF entry so the runtime loader can resolve it.
```bash
aarch64-linux-readelf --dyn-sym hello | grep print_message
#  6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message

aarch64-linux-readelf --dyn-sym libmessage.so | grep print_message
#  8: 00000000000005c4    32 FUNC    GLOBAL DEFAULT   11 print_message
```

### How will the runtime dynamic loader find libmessage.so after the two files are copied to another machine?
The dynamic loader can locate libmessage.so using an $ORIGIN-based search path or LD_LIBRARY_PATH. An $ORIGIN rpath is preferred because it is stored inside the binary and works automatically when the executable and library move together.
```bash
aarch64-linux-readelf -d hello | grep RPATH
#  0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
```
