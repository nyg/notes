---
date: 2026-12-06T16:34:00+01:00
title: PureDarwin on a 2016 MacBook Pro
description: Installing PureDarwin's developer preview on the internal SSD of a MacBook Pro 15" 2016, next to macOS and Omarchy, working around its 4K sectors, and what works on it.
tags:
  - apple
  - puredarwin
  - macbook-pro
---

My MacBook Pro 15" from 2016 (`MacBookPro13,3`, with the Touch Bar, the T1 chip and a Radeon Pro 450) boots three systems: macOS Tahoe through OpenCore Legacy Patcher, Omarchy, and PureDarwin. The [Omarchy post](/omarchy-macbook-pro-2016/) covers the disk layout and the boot menus. This one is about PureDarwin. As with the rest of the setup, Claude did most of the work over SSH, and I sat at the Mac for the steps that needed hands.

<aside class="info">

**[nyg/puredarwin-drivers](https://github.com/nyg/puredarwin-drivers)**: the out-of-tree drivers and patches that make PureDarwin usable on this MacBook Pro, for the built-in keyboard and trackpad, the keyboard backlight, wired Ethernet through an AX88179A adapter, and a readable desktop on the Retina display. A Nix flake builds PureDarwin's kernel collection with them included. Getting amdgpu running on the Radeon Pro 450 is in [an open pull request](https://github.com/nyg/puredarwin-drivers/pull/4).

</aside>

## What PureDarwin is

[PureDarwin](https://puredarwin.org/) builds an operating system from Darwin, the open-source core of macOS, with its own drivers and a small Wayland desktop in place of Apple's closed parts. It is a developer preview, built with Nix, and it has no installer: you download a disk image and write it to a disk. I used the Wayland desktop image, Hydra build 834 (`26.5.20261202.1956.4edd63a`), whose `uname -a` reports Darwin 25.5.0 on `xnu-12377.121.6`.

## A test from USB first

The image is a raw GPT disk with two partitions: a small EFI system partition holding PureDarwin's loader, `xnu-loader`, with the `kernel` and a `boot-args.txt`, and an ext4 root. I wrote it to a USB stick, held Option at the chime and picked "EFI Boot": a text console for a while, then the desktop. It needed a USB keyboard, but it saw the internal NVMe SSD, which was the main unknown.

## Installing it next to macOS and Omarchy

Before installing Omarchy, I shrank the macOS container with `diskutil` and added two placeholder partitions: 128 MB for PureDarwin's EFI partition and 10 GB for its 6 GiB root. From Omarchy, I then copied the image's ext4 partition onto the 10 GB one with `dd`, set both partition types with `sfdisk --part-type`, and added a Limine entry with `protocol: efi` and `path: guid(<ESP PARTUUID>):/EFI/BOOT/BOOTX64.EFI`. The EFI partition couldn't be copied that way.

## 4096-byte sectors

The internal SSD has 4096-byte sectors, while the image and the USB stick have 512. `xnu-loader` finds the ext4 root by reading the GPT through the firmware, and `read_ext4_uuid_from_blockio` skips any disk whose block size isn't 512. The loader then falls back to the GUID of its own EFI partition, which is no ext4 root, so the kernel would wait for a root device forever. The image's FAT also uses 512-byte sectors, which the firmware might not read on a 4K disk.

Claude spotted this in the loader's source before the first boot, so we never saw it fail. The fix: a fresh FAT made with `mkfs.fat` on the EFI partition, with the loader, kernel and `boot-args.txt` copied in, and the root partition's GPT GUID at the end of `boot-args.txt`:

```
root-uuid=<GPT GUID of the root partition>
```

The loader then matches that partition directly, and PureDarwin booted from the internal SSD, both from Apple's picker and from Limine. I reported it as [PureDarwin/xnu-loader#5](https://github.com/PureDarwin/xnu-loader/issues/5).

## What works

Build 834 as it comes gives little on this Mac: no network, a tiny desktop, and USB input only. The rest comes from drivers and patches in [puredarwin-drivers](https://github.com/nyg/puredarwin-drivers), a flake that builds PureDarwin's kernel collection with them included. The code is AI-assisted, written with Claude, in a controlled way: only from BSD and MIT code, PureDarwin's own source, the Mac's ACPI tables and what the hardware shows, never from GPL code or Apple's drivers. Each driver's `PROVENANCE.md` lists what was read, and every step was tested on the Mac.

**Display.** Apple's firmware gives PureDarwin a single video mode on the Radeon, 3360×2100, which the GPU scales down to the 2880×1800 panel, and the compositor has no HiDPI scaling, so everything was tiny. A patch to PureDarwin's framebuffer driver adds a 1680×1050 mode, drawn in RAM and doubled onto the screen, and maps video memory write-combined instead of uncached. With this line in `/etc/neuswc.env`, the desktop is readable:

```
NEUSWC_ENV="SWC_DISPLAY_MODE=1680x1050"
```

Getting amdgpu to run took three fixes. PureDarwin's glue turned Polaris GPUs away, because it looks for a PSP, which Polaris doesn't have. amdgpu then couldn't find the VBIOS in the firmware's ACPI `VFCT` table, because its shared library was built unable to read ACPI tables. Then the Mac died as soon as the panel's modes were checked. The panic log, which PureDarwin keeps in an EFI variable, showed a kernel stack overflow: PureDarwin builds without optimisation, and Display Core's bandwidth check took 17,760 bytes of a 24 KB kernel stack. Compiling that one file with `-O2` fixed it. amdgpu now drives the Radeon and the compositor flips its buffers at vblank, but still composites on the CPU, so moving windows is maybe a tad smoother, but still laggy.

**Ethernet.** I went wired, through the ASIX AX88179A in my USB-C hub. The Thunderbolt 3 USB controllers didn't attach, because the firmware leaves their BAR0 unassigned; PureDarwin's xHCI driver now places it in the parent bridge's window. That driver also put every device in its first configuration, which on this adapter is vendor-specific, and switching away from it left the adapter in a vendor-only mode until the hub lost power; it now leaves such devices to their own driver, and the CDC-NCM driver picks the NCM configuration itself. Last, downloads died after about a megabyte with "Connection reset by peer": with no output queue, a packet dropped while every transmit buffer was busy reached the socket as `EPERM`. With a queue, and datagrams placed where the adapter wants them, `en0` gets an address by DHCP, links at 1000 Mb/s, and 32 MiB transfers arrive intact.

**SSH.** The image ships `sshd`, but root, the only account (the desktop runs as root too), has no password and no keys. From Omarchy, I added my public key to `/var/root/.ssh/authorized_keys` and made the server key-only. `scp` fails because `sftp-server` crashes, so files go over with `ssh … 'cat > file'`.

**Keyboard and trackpad.** The built-in ones sit on SPI, behind the chipset's LPSS controller, and PureDarwin had nothing on that path: no SPI family, no controller driver, nothing that speaks Apple's topcase protocol. Four new drivers cover it, with FreeBSD's `atopcase` as the reference for the topcase protocol. One twist: PureDarwin answers ACPI's `_OSI` as Windows, not Darwin, so the firmware wires the topcase's interrupt the Windows way, and the driver acknowledges each one through an ACPI method. Typing, the pointer, two-finger scroll, tap to click, right click and the caps lock LED work, and so does the keyboard backlight, which starts at 50 % at each boot:

```
sysctl -w machdep.keyboard_backlight=30
```

## What doesn't

The Touch Bar does nothing under PureDarwin, so there is no Esc and no function keys. The known drivers for it are GPL, so one would have to be written from scratch. The Fn key does nothing either. There is no Wi-Fi: as far as I know, nothing in PureDarwin drives the BCM43602. I haven't tried sound, the camera or sleep.

## Verdict

PureDarwin works on this Mac, and with the drivers above it is a desktop I can type on, scroll and reach over SSH. It isn't ready for daily use: the desktop lags, there is no Wi-Fi and no Esc key, and a new build means copying the root partition, the loader and the kernel again, and keeping the `root-uuid`. I've kept it installed anyway.

## Links

- [PureDarwin](https://puredarwin.org/) and its [images](https://puredarwin.org/handbook/images.html)
- [PureDarwin/xnu-loader#5](https://github.com/PureDarwin/xnu-loader/issues/5), the 4K-sector issue
- [nyg/puredarwin-drivers](https://github.com/nyg/puredarwin-drivers), the drivers and patches, and [nyg/puredarwin-drivers#4](https://github.com/nyg/puredarwin-drivers/pull/4) for amdgpu
- [Omarchy on the same MacBook Pro](/omarchy-macbook-pro-2016/)
