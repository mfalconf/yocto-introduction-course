# Booting a Custom ARM64 Kernel in QEMU (`virt` + BusyBox)

## Introduction

To boot a custom ARM64 Linux kernel in QEMU without physical hardware or disk partitions, the kernel still needs a user-space entry point (`PID 1`)—otherwise it halts with a `Kernel panic - not syncing: VFS: Unable to mount root fs`. A minimal root filesystem supplies just enough tooling to mount virtual filesystems (`proc`, `sys`, `dev`), open a shell, and verify the checkpoint (`uname -a`, `/proc/version`, `/proc/cmdline`).

* **BusyBox + `initramfs` (cpio archive):** Packs a single multi-call binary and a tiny `/init` script into RAM.

## Steps

To test my custom ARM64 kernel in QEMU without physical hardware or a full disk image, I followed these steps:

## 1. Install `cpio` and Grab BusyBox

First, I needed `cpio` to package the minimal root filesystem, so I installed it and downloaded and extracted the BusyBox source code.

```bash
sudo apt update && sudo apt install -y cpio
curl -LO https://busybox.net/downloads/busybox-1.36.1.tar.bz2
tar -xf busybox-1.36.1.tar.bz2 && cd busybox-1.36.1
```

## 2. Configure BusyBox as a Static ARM64 Build

Next, I generated the default ARM64 config and enabled `CONFIG_STATIC=y` so BusyBox wouldn't depend on any external shared libraries inside the `initramfs`.

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux- defconfig
sed -i 's/# CONFIG_STATIC is not set/CONFIG_STATIC=y/' .config
grep '^CONFIG_STATIC=' .config
```

> **Note:** When I originally tried to enable this option interactively with `menuconfig`, `lxdialog` failed claiming that the `ncurses` libraries/headers were missing even though I already had them installed. To work around that issue cleanly, I generated the default `.config` with `defconfig` and toggled `CONFIG_STATIC=y` directly using `sed`.

## 3. Cross-Compile and Install BusyBox

Then, I built BusyBox for `aarch64`, checked with `file` that it was statically linked, and ran `make install` to populate the `_install` folder with the binary and all the basic shell command symlinks.

```bash
make -j"$(nproc)" ARCH=arm64 CROSS_COMPILE=aarch64-linux-
file ./busybox
make ARCH=arm64 CROSS_COMPILE=aarch64-linux- install
```

## 4. Create and Package `initramfs.cpio.gz`

After installing BusyBox, I assembled the minimal root filesystem tree, copied the `_install/` files into it, wrote an executable `/init` script to mount `proc`, `sys`, and `dev` before launching `/bin/sh`, and packed everything into a compressed `newc` cpio archive.

```bash
BUSYBOX_DIR=/home/mfalconf/workspace/embedded/linux/busybox/busybox-1.36.1
INITRAMFS_DIR=/tmp/initramfs

mkdir -p "$INITRAMFS_DIR"/{bin,sbin,etc,proc,sys,dev,mnt,tmp}
cp -a "$BUSYBOX_DIR/_install/"* "$INITRAMFS_DIR/"

cat <<'EOF' > "$INITRAMFS_DIR/init"
#!/bin/sh
mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -t devtmpfs devtmpfs /dev
exec /bin/sh
EOF

chmod +x "$INITRAMFS_DIR/init"

(
  cd "$INITRAMFS_DIR"
  find . -print0 | cpio --null -ov --format=newc | gzip -9 > /tmp/initramfs.cpio.gz
)
```

## 5. Boot in QEMU (`virt`)

Finally, I launched the kernel `Image` on QEMU's `virt` machine—because it supports an interactive serial console—passing the packaged `initramfs` in memory and setting `console=ttyAMA0 rdinit=/init` so I could drop into a shell and verify `uname -a`, `/proc/version`, and `/proc/cmdline`.

```bash
qemu-system-aarch64 \
  -nographic \
  -M virt \
  -cpu cortex-a72 \
  -m 2G \
  -kernel arch/arm64/boot/Image \
  -initrd /tmp/initramfs.cpio.gz \
  -append "console=ttyAMA0 rdinit=/init panic=0"
```
