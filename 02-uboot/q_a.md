# Raspberry Pi 4 U-Boot Build & SD Card Boot — Q&A

## Part 1 — Build the Binaries

**Task 1.1: What is the trade-off between a full clone and a shallow, single-branch clone? When would each matter?**

A: A shallow clone (`--depth=1`) is faster and smaller for building a single release, but drops commit history. A full clone is larger and slower, but needed auditing history or active development.

**Task 1.3: Which cross-compiler toolchain does Raspberry Pi 4 need?**

A: The ARM64 cross-compiler toolchain (`aarch64-linux-gnu-`).

**Task 1.6: Which two build outputs must be collected, what is the DTB naming pattern, and what would the file be called for a Raspberry Pi 2 Model B?**

A: Collect `build/u-boot.bin` and `build/arch/arm/dts/bcm2711-rpi-4-b.dtb`. The pattern is `<SOC>-rpi-<NUM>-<LETTER>.dtb`; for RPi 2B it is `bcm2837-rpi-2-b.dtb`.

## Part 2 — Prepare Binaries and Flash the SD Card

**Task 2.2: Which firmware files does the RPi 4 need, which does it skip, and why is the `start*.elf` filename different across models?**

A: Needs `start4.elf`, `fixup4.dat`, and `overlays/disable-bt.dtbo` (frees the UART from Bluetooth). Skips `bootcode.bin`. `start*.elf` differs because each SoC generation requires matching GPU firmware and memory setup.
