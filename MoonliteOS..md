# MoonliteOS

MoonliteOS is an experimental x86_64 hobby operating-system prototype written in C with an x86_64 assembly entry point. It boots through Limine as a hybrid BIOS/UEFI ISO and opens a software-rendered desktop inspired by contemporary macOS conventions (menu bar, translucent panels, rounded windows, traffic-light controls, and a dock). It is original branding and artwork, not Apple software.

## Boot selector

The ISO menu offers **Start MoonliteOS Live CD**, **Install MoonliteOS to Disk (preview only)**, **Format Disk (safe preview; no writes)**, **Performance Mode**, **Safe Mode**, and **Hardware Information**. The kernel now checks legacy IDE/ATA disks with the read-only IDENTIFY command and reports the first disk’s model and capacity. It does not read or write disk sectors and still has no block read/write layer or filesystem. Install and format remain non-destructive preview screens. Press Escape from a preview screen to enter the desktop. Do not use this project to modify real disks.

## Desktop and input

The desktop has draggable, closable windows; a dock with 17 built-in app panels; pointer hover feedback; timer-driven animations; and a high-contrast cursor clamped fully onscreen. Double-click a dock icon to open or focus its app. Windows use a simple genie-style expand from the dock and fold back when closed. Rendering uses a backbuffer, direct scanline gradient writes, and a calmer refresh cadence to avoid drawing partial frames directly to the display. Mouse input prefers VMware/QEMU VMMouse absolute coordinates when the VMware backdoor is present, and falls back to relative PS/2 packets if the absolute device is quiet. QEMU's `vmport` can be enabled with `-machine pc,vmport=on`. Rendering remains CPU/software based; there is no GPU acceleration, compositor, or guaranteed v-sync.

The apps are Browser, Finder, Terminal, Notes, Calculator, Settings, Calendar, Clock, Activity Monitor, Network, About, Music, Photos, Mail, Help, Display Settings, and Driver Installer. The monitor has CPU, RAM, ROM/firmware, GPU/framebuffer, and network tabs. CPU use is a rough kernel busy/idle estimate; RAM is Limine usable memory plus kernel allocations; firmware flash size and GPU utilization are not available. Display Settings changes the logical desktop render size (Native, Balanced 85%, Compact 70%); the monitor's actual output mode remains the boot-selected framebuffer mode. Driver Installer is a safe status/rescan page for built-in drivers, not an external package loader. Apps are in-kernel UI panels, not separate processes. Browser displays a local welcome/demo page; it does not make HTTP requests, run JavaScript, or interpret HTML. Terminal is a visual mock, not a shell.

## Drivers and kernel status

Included code covers x86 port I/O, a mapped VGA text-memory diagnostic path, Limine framebuffer output, IDT/PIC/PIT setup, PS/2 keyboard/mouse input, VMware/QEMU VMMouse absolute-pointer reports, legacy IDE/ATA IDENTIFY probing, PCI configuration-space enumeration, and an RTL8139 receive ring. ATA probing identifies attached disks without accessing their sectors; no block storage or filesystem is implemented. The small network path consumes received Ethernet frames and validates/counts ARP, IPv4, and basic TCP/UDP headers. It is receive-only: there is no IP address configuration, DHCP, DNS, transmit path, sockets, TCP connections, or browser networking. A VM can expose a test NIC with `-device rtl8139`. There is no scheduler, user mode, virtual-memory manager/page-table manager, persistent filesystem, dynamic driver-package installer, USB, audio, or security model. This is a learning kernel, not a daily-use OS.

## Build

On a Linux host with `x86_64-linux-gnu-gcc`, `xorriso`, and a C compiler installed:

```sh
make
make iso
```

The checked-in Limine BIOS/UEFI boot assets and license are in `boot/limine/`. The output is `build/MoonliteOS.iso`. To boot in QEMU with a network-controller device and serial output:

```sh
make run
```

`make run` uses QEMU with 512 MiB RAM, a 64 MiB blank IDE test disk in `build/`, `vmport=on`, and an RTL8139 attached to QEMU's user-mode network. The ATA probe should report the test disk in Driver Installer. Test in an emulator first. Installing, formatting, or reading/writing drive sectors is not supported.

### Limbo PC Emulator

Use an **x86_64** PC machine (i440fx/standard PC), `qemu64` CPU, at least 512 MiB RAM, and BIOS boot. Mount `build/MoonliteOS.iso` as the CD-ROM, and attach a blank disk image as **IDE / primary master** (not VirtIO). Boot **Start MoonliteOS Live CD** and check **Driver Installer**; the IDE disk model and capacity should appear. Limbo menu wording can vary by version. This is detection only; it does not make the installer or filesystem work.

## License

Kernel and UI code in this project are provided under the MIT License in `LICENSE`. Limine boot files retain their upstream license in `boot/limine/LICENSE`.
