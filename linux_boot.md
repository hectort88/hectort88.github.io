# The Linux Boot Process

## Introduction

Booting is the sequence that takes a computer from powered-off hardware to a usable operating system. Linux does not perform the entire sequence by itself: firmware, a boot manager or bootloader, the Linux kernel, an initial RAM filesystem, and a user-space init system cooperate to start the machine.

The exact sequence varies by architecture, firmware, and distribution. A modern x86 PC may use UEFI, GRUB, an initial RAM filesystem, and `systemd`; an embedded board may instead use vendor firmware, U-Boot, a device tree, and a custom init process.

## Boot Process Overview

```text
Power on or reset
       │
       ▼
CPU reset and firmware
       │
       ▼
Firmware discovers and starts a bootloader
       │
       ▼
Bootloader loads the kernel and initramfs
       │
       ▼
Kernel initializes hardware and mounts the initramfs
       │
       ▼
Initramfs prepares and mounts the real root filesystem
       │
       ▼
Kernel starts the user-space init process
       │
       ▼
Init starts services, mounts filesystems, and prepares the console
       │
       ▼
Login prompt, graphical session, or application
```

## 1. Reset and Firmware Initialization

### CPU Reset

When power is applied or the processor is reset, the CPU begins executing from an architecture-defined reset location. On an x86 processor, execution initially starts in firmware rather than in Linux.

At this stage, only a small amount of hardware functionality is guaranteed. The firmware must initialize enough of the platform to:

- initialize the CPU and chipset;
- detect and test memory;
- initialize storage, console, and input devices;
- discover bootable devices;
- select a boot target;
- transfer control to a bootloader or directly to an operating-system image.

### BIOS and UEFI

Traditional x86 **BIOS** firmware uses a 16-bit and 32-bit boot path inherited from older PCs. In a typical BIOS disk boot:

1. BIOS performs the Power-On Self-Test (POST).
2. It reads the boot code from the selected disk's first sector.
3. The Master Boot Record (MBR) boot code loads a larger bootloader stage.
4. The bootloader loads Linux.

Modern systems generally use **UEFI (Unified Extensible Firmware Interface)**. UEFI can:

- understand filesystems and partition tables;
- load executable boot applications from the EFI System Partition;
- read boot entries stored in NVRAM;
- provide a runtime interface to the operating system;
- support Secure Boot.

A UEFI system normally loads an EFI executable such as a Linux bootloader or a Linux EFI stub image.

### Secure Boot

With Secure Boot enabled, firmware verifies a digital signature before executing a boot component. A common chain is:

```text
Firmware
   │ verifies
   ▼
Signed bootloader
   │ verifies
   ▼
Signed kernel or intermediate boot component
   │ may verify
   ▼
Modules, kernel image, or user-space components
```

The exact trust chain depends on the distribution and configuration. Secure Boot protects the boot path from unauthorized code, but it does not necessarily verify every user-space file.

## 2. Bootloader or Boot Manager

The bootloader is responsible for loading the components needed to start Linux. Common bootloaders include GRUB, systemd-boot, rEFInd, syslinux, and U-Boot.

A typical bootloader:

1. reads its configuration;
2. presents a menu or selects a default entry;
3. may display a timeout;
4. allows the user to choose a kernel and edit kernel parameters;
5. loads the kernel image into memory;
6. loads the initial RAM filesystem, when used;
7. passes boot parameters to the kernel;
8. transfers control to the kernel.

### Kernel Image

The kernel image contains the Linux kernel and a small setup path that prepares the environment expected by the kernel. GRUB commonly loads a compressed kernel file such as:

```text
/boot/vmlinuz-<version>
```

The bootloader can provide additional state, including memory information, an initial RAM disk, framebuffer configuration, and kernel command-line parameters.

### Kernel Command Line

Boot parameters control kernel behavior. Examples include:

```text
root=/dev/mapper/system-root
ro
quiet
splash
rootflags=subvol=@
init=/sbin/init
```

Important uses of the command line include:

- selecting the root filesystem;
- requesting early kernel logging;
- configuring devices and drivers;
- controlling debugging and crash handling;
- disabling or enabling selected features;
- overriding the first user-space process.

The command line for the running system is available at `/proc/cmdline`.

### Why the Bootloader Is Not the Kernel

The bootloader provides a controlled way to enter the operating system, choose among installations or kernels, and supply early configuration. Once the kernel is running, it takes responsibility for the hardware and eventually starts user-space programs.

On embedded systems, firmware may directly load a kernel or use a specialized bootloader such as U-Boot. On UEFI systems, a Linux kernel with the EFI stub can also be loaded directly, without a separate conventional bootloader.

## 3. Linux Kernel Startup

After the handoff, the kernel begins architecture-specific initialization and then enters the common kernel startup path.

Early work includes:

1. establishing memory mappings;
2. preserving firmware- or bootloader-provided information;
3. decompressing the main kernel if needed;
4. initializing interrupts and exceptions;
5. starting virtual memory;
6. initializing kernel timers and the scheduler;
7. discovering processors;
8. initializing essential devices and drivers.

### Hardware Discovery

How the kernel discovers hardware depends on the platform:

- PCI and PCIe enumeration on PC systems;
- ACPI tables on many x86 and ARM systems;
- Device Tree data on many embedded boards;
- platform-specific buses and firmware tables.

Drivers for devices required before the root filesystem is available must either be built into the kernel or loaded from the initial RAM filesystem.

For a typical disk-based system, the kernel must be able to access:

- the storage controller;
- the block device;
- a partition or logical volume;
- a RAID array, encrypted mapping, or other storage layer;
- the root filesystem.

### Kernel Memory Model

During startup, the kernel establishes separate kernel and user virtual-address spaces. It creates:

- page tables;
- the kernel's own memory mappings;
- allocators for physical and virtual memory;
- per-CPU data areas;
- stack and task structures.

The kernel cannot start normal processes until enough of the memory, interrupt, and scheduler infrastructure is working.

## 4. initramfs or initrd

The **initial RAM filesystem (initramfs)** is a temporary filesystem loaded by the bootloader into memory. It exists because the kernel often cannot access the real root filesystem immediately.

For example, the root filesystem may require:

- a storage-driver module;
- a device mapper target;
- LVM;
- software RAID;
- filesystem-specific support;
- a network connection;
- an encryption password;
- USB or special bus initialization.

Placing these components in the initramfs lets user space run before the permanent root filesystem is mounted.

### What the initramfs Contains

An initramfs may contain:

```text
/init
/bin/
/sbin/
/lib/
/etc/
/proc and /sys mount preparation
kernel modules
device-management rules
storage utilities
filesystem utilities
encryption and network helpers
hooks supplied by distributions or packages
```

`/init` inside the initramfs is a user-space startup program. It may be a shell script or an executable. Its general responsibility is to assemble the environment required to locate and mount the real root filesystem.

### initramfs Sequence

A simplified initramfs boot is:

```text
Kernel extracts initramfs into memory
       │
       ▼
Kernel starts /init from the initramfs
       │
       ▼
Load required modules and apply device rules
       │
       ▼
Discover disk, logical volume, or encrypted device
       │
       ▼
Unlock or assemble storage when necessary
       │
       ▼
Mount the real root filesystem
       │
       ▼
Switch from initramfs root to the real root
       │
       ▼
Execute the operating system's init process
```

The transition from the temporary root to the permanent root is commonly performed with `switch_root`, `pivot_root`, or equivalent mechanisms. The old initramfs can then be released so that it does not remain in memory unnecessarily.

### initramfs Versus initrd

Historically, an **initrd** was an image mounted as a RAM-based block filesystem. A modern **initramfs** is an archive unpacked into the kernel's internal `tmpfs`-like root filesystem.

The term `initrd` is still commonly used in filenames, boot parameters, and distribution documentation, even when the actual mechanism is initramfs.

## 5. Root Filesystem

After early storage setup, the kernel or initramfs mounts the root filesystem. The root contains the operating system hierarchy:

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── proc
├── root
├── run
├── sbin
├── sys
├── tmp
├── usr
└── var
```

The root filesystem is often mounted read-only at first so that it can be checked or repaired. It is later remounted read-write.

### Examples of Root Devices

The root can come from:

- `/dev/sda2` or an NVMe partition;
- a UUID selected by the bootloader;
- an LVM logical volume;
- a `md` RAID array;
- an LUKS-decrypted device;
- a network filesystem;
- an immutable or layered filesystem in a container or embedded system.

Using a UUID or filesystem label is usually safer than relying on a device name such as `/dev/sda2`, because device naming can change as hardware is added.

### Filesystem Checks

Depending on the filesystem and distribution, early userspace or init may:

- inspect filesystem metadata;
- replay a journal;
- run a repair tool;
- recover interrupted writes;
- remount the filesystem with normal options.

Journaling filesystems normally replay their journals first rather than requiring a full scan after every shutdown.

## 6. The First User-Space Process

Once the root filesystem is available, the kernel starts the first normal user-space process. It is commonly called `init` and has process ID 1.

The executable may be:

- `/sbin/init`;
- `/lib/systemd/systemd`;
- a shell or custom application in an embedded system;
- an executable selected with the kernel command-line parameter `init=...`.

PID 1 has special responsibilities:

- continue system startup;
- create and supervise services;
- adopt and reap orphaned child processes;
- handle shutdown and reboot;
- respond appropriately to selected signals.

If PID 1 fails, a conventional Linux system cannot continue normal operation. The kernel may panic or leave the machine in an unusable state.

## 7. The Init System

The init system coordinates the rest of user-space startup. Different systems use different models.

### systemd

Most mainstream distributions use `systemd`. It reads unit files describing:

- services;
- mount points;
- devices;
- timers;
- sockets;
- targets;
- dependencies.

A service unit might look like:

```ini
[Unit]
Description=Example Service
After=network.target

[Service]
ExecStart=/usr/bin/example-service
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

`systemd` uses dependencies and parallel execution to start units in the required order. Starting `multi-user.target` typically produces a text-only server environment, while `graphical.target` adds the graphical environment on top.

Important `systemd` startup responsibilities include:

- creating pseudo-filesystems and runtime directories;
- starting device-management and logging services;
- mounting filesystems;
- configuring the network;
- starting authentication, security, and scheduled services;
- activating sockets and on-demand services;
- launching a display manager or terminal login service.

### SysV-style init

Older or alternative systems may use a SysV-style init. This model assigns a **runlevel** such as:

- `0`: halt;
- `1`: single-user maintenance mode;
- `3`: multi-user text mode;
- `5`: multi-user graphical mode;
- `6`: reboot.

Shell scripts stored in `/etc/init.d` are linked or registered for the selected runlevel. Those scripts start and stop services in a defined sequence.

### Other Init Systems

Other options include OpenRC, runit, s6, BusyBox init, and custom embedded startup programs. They differ in implementation, but all need to establish mounts, processes, devices, services, and eventual login or application execution.

## 8. Mounting Filesystems and Pseudo-Filesystems

For a normal Linux environment, init must make standard kernel interfaces available to user space:

```bash
mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -t devtmpfs dev /dev
mount -t tmpfs run /run
```

Their purposes are:

- `/proc`: process and kernel information;
- `/sys`: devices, drivers, buses, and kernel objects;
- `/dev`: device nodes and access to device interfaces;
- `/run`: volatile runtime state;
- `/tmp`: temporary files, often backed by disk or RAM depending on configuration.

Additional filesystems are mounted according to `/etc/fstab`, mount units, automount requests, or distribution-specific logic.

## 9. Device Management and udev

When hardware is detected, the kernel publishes events and exposes device information. A device-management service such as `systemd-udevd`:

- creates or adjusts entries under `/dev`;
- loads additional drivers or firmware;
- assigns stable names using serial numbers, paths, or identifiers;
- applies permissions and ownership;
- triggers dependent services or actions.

This is important because devices may not be discovered in the same order on every boot.

## 10. Services, Networking, and Login

After core services are available, the init system starts the environment expected by the machine:

### Server

A server may start:

- a network manager;
- SSH;
- firewall rules;
- logging and monitoring;
- databases;
- web services;
- container runtimes.

### Desktop

A desktop machine normally starts:

- networking and audio services;
- a display manager;
- a compositor or window manager;
- a desktop session;
- application and device-integration services.

### Text Console

A text system starts `getty` on one or more virtual consoles. `getty` displays a login prompt, and the login program authenticates the user and starts a shell or other session.

At this point, the boot process is complete: the kernel and user-space services are running, and the system is ready for its intended role.

## Complete Boot Sequence

The sequence for a common UEFI, GRUB, initramfs, and `systemd` installation is:

```text
1. Power-on reset
2. UEFI firmware initializes the platform
3. UEFI discovers a boot entry in NVRAM
4. Firmware loads a bootloader from the EFI System Partition
5. GRUB presents or selects a menu entry
6. GRUB loads the Linux kernel
7. GRUB loads initramfs
8. GRUB transfers control to Linux
9. Linux initializes memory, interrupts, CPUs, and drivers
10. Linux extracts and enters the initramfs
11. /init loads modules and prepares storage
12. The real root filesystem is unlocked or assembled
13. The root filesystem is mounted
14. The initramfs switches root to the permanent filesystem
15. systemd starts as PID 1
16. systemd mounts filesystems and starts devices and logging
17. The default target activates required services
18. A login prompt, display manager, or application appears
```

## Boot Targets and Special Modes

### Normal Multi-User Boot

A multi-user boot starts the normal system services and login environment. On a `systemd` system, this usually corresponds to `multi-user.target`.

### Graphical Boot

The graphical target depends on the normal multi-user foundation and starts a display manager. The display manager is responsible for graphical authentication and starting a user's desktop session.

### Recovery or Rescue Mode

Recovery modes start fewer services. They are useful when:

- the graphical interface fails;
- networking or storage blocks normal startup;
- a service repeatedly prevents the default target from completing;
- administrative repair is required.

Typical rescue startup still mounts enough filesystems and provides a maintenance shell.

### Emergency Mode

Emergency mode is more minimal than rescue mode. It may start before the root filesystem is fully available and often provides access to low-level repair commands.

### Kernel Panic

A **kernel panic** occurs when the kernel encounters an unrecoverable internal error. It may occur because of:

- memory corruption;
- a hardware problem;
- an incompatible or faulty driver;
- a serious kernel bug;
- failure to find or mount the root filesystem in the expected setup.

Failure to mount the root can sometimes be recovered in initramfs, but it is conceptually different from a panic caused inside the kernel.

## Shutdown and Reboot

Shutdown reverses much of the startup process in a controlled way:

1. init tells user sessions to terminate;
2. services stop in dependency order;
3. applications flush their data;
4. processes are terminated;
5. filesystems are synced;
6. filesystems are unmounted or remounted read-only;
7. the kernel requests power-off or reboot through firmware interfaces.

A clean sequence is important because it allows storage, applications, and filesystems to preserve consistent state.

## Inspecting the Boot Process

Useful observation tools include:

```bash
# Kernel's view of the current boot parameters
cat /proc/cmdline

# Current boot logs on a systemd machine
journalctl -b

# Previous boot
journalctl -b -1

# Kernel ring-buffer messages
dmesg

# Startup time and the slowest units
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain

# Kernel, init system, and loaded modules
uname -a
ls -l /sbin/init
lsmod
```

Bootloader logs may not be stored in the Linux journal because the bootloader runs before the kernel. Firmware, UEFI, serial-console, or vendor-specific logs may be needed to investigate failures at that stage.

## Common Failure Points

| Failure stage | Common symptoms | Typical causes |
| :--- | :--- | :--- |
| Firmware | No boot option or no output | Disk, firmware entry, hardware, or video initialization |
| Bootloader | Boot menu error or “file not found” | Missing kernel, broken configuration, wrong partition |
| Kernel | Panic or frozen screen | Corrupt image, incompatible kernel, driver, or root parameter |
| initramfs | Dropped into an emergency shell | Missing driver, encryption, UUID, or logical-volume issue |
| Root filesystem | Read-only or failed mount | Corruption, invalid mount options, or unavailable device |
| Init | Services do not start | Unit dependencies, permissions, scripts, or disk-full condition |
| Graphical login | Black screen or text console only | Display driver, display manager, or X/Wayland failure |

## A Mental Model

Each stage depends on the next and hands off control with less and less assistance:

```text
Firmware understands the platform.
Bootloader understands boot entries and kernel images.
Kernel understands hardware, memory, tasks, and filesystems.
initramfs understands how to assemble the real storage environment.
Init understands system services and dependency order.
Services understand the machine's intended workload.
```

This division lets Linux support many different platforms. Firmware and bootloader mechanics can change while the kernel and init system retain their core responsibilities.

## Summary

The Linux boot process begins with CPU reset and firmware initialization. Firmware loads a bootloader, which loads the Linux kernel and often an initramfs. The kernel initializes essential hardware, starts its memory and scheduling subsystems, and executes `/init` from the temporary filesystem.

Early user space then discovers or unlocks storage and mounts the permanent root filesystem. The kernel switches to that root and starts the system's first normal process, usually an init system such as `systemd`. Init mounts the remaining filesystems, manages devices and services, and activates the default target. The final result may be a login shell, a graphical desktop, or an automatically started application.