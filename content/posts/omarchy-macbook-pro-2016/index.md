---
date: 2026-12-06
title: Omarchy on a 2016 MacBook Pro
description: Installing Omarchy next to macOS Tahoe on a 15" MacBook Pro 2016 (MacBookPro13,3, T1, Radeon Pro 450), and the fixes for 5 GHz Wi-Fi, sound, the Touch Bar, sleep, lid wake and palm rejection.
tags:
  - apple
  - linux
  - omarchy
  - arch-linux
  - macbook-pro
---

My 15" MacBook Pro from 2016 (`MacBookPro13,3`, with a Radeon Pro 450 and a T1 chip behind the Touch Bar) now boots three systems: macOS Tahoe through [OpenCore Legacy Patcher](https://dortania.github.io/OpenCore-Legacy-Patcher/) (OCLP), [Omarchy](https://omarchy.org/) (Arch Linux with Hyprland), and PureDarwin, which has [its own post](/puredarwin-macbook-pro-2016/). This one covers Omarchy: how it went on, and what the hardware needed afterwards.

Claude did most of the work with me over SSH, including the Touch Bar driver port for kernel 7.3.

## Disk layout

macOS came first, upgraded in place to Tahoe with OCLP 3.0.0-rc.5. Then I shrank the APFS container and made room for PureDarwin, leaving about 160 GB free for Omarchy:

```sh
sudo diskutil apfs resizeContainer disk0s2 80g
sudo diskutil addPartition disk0s2 MS-DOS PDEFI 128m
sudo diskutil addPartition disk0s3 MS-DOS PDROOT 10g
```

| Partition | Size | Content |
|---|---|---|
| Apple EFI | 315 MB | OpenCore, and the T1's firmware |
| macOS APFS | 80 GB | Tahoe |
| PureDarwin EFI and root | 128 MB + 10 GB | PureDarwin |
| Omarchy EFI | 2 GB | Limine, made by the installer |
| Omarchy root | 158 GB | encrypted, made by the installer |

**Never erase the Apple EFI partition.** On a T1 Mac it holds the T1's firmware, and [community reports](https://github.com/omacom/omarchy/discussions/2457) say Omarchy's full-disk install wipes it. Use the "Free space install".

## Installing

I checked the signature of `omarchy-4.5.0-x86.iso`, wrote it to a USB stick from macOS with `sudo dd if=omarchy-4.5.0-x86.iso of=/dev/rdiskN bs=4m`, and started it with Option, "EFI Boot". The installer's "Free space install (alongside existing data)" puts Omarchy and its own EFI partition in the unallocated space and leaves the rest alone. I kept disk encryption on. On first boot, Ethernet through a USB-C hub worked, so I enabled sshd (`sudo systemctl enable --now sshd`), opened port 22 to the LAN in `ufw`, and did the rest over SSH.

Omarchy 4.5.0 puts Limine at `EFI/BOOT/BOOTX64.EFI` on its EFI partition, so Apple's Option picker lists it as "EFI Boot". OCLP's OpenCore moves itself to the front of the boot order each time it starts, so once macOS has booted, a plain restart goes to macOS; Omarchy is Option, the last "EFI Boot", then the disk password. Don't start Omarchy from OpenCore's menu: OpenCore would apply its ACPI and SMBIOS changes to Linux too.

## What worked after the install

- The internal keyboard and trackpad, through the kernel's own `applespi` driver.
- Ethernet through the hub, and Wi-Fi, though on 2.4 GHz only.
- The FaceTime HD camera, which sits behind the T1 and shows up as a plain USB camera (`uvcvideo`).
- Bluetooth: a keyboard paired and typed.
- The keyboard backlight, though it sat at 0 with its keys on the Touch Bar: `sudo brightnessctl -d spi::kbd_backlight set 50%`.

The Touch Bar, the speakers, 5 GHz Wi-Fi and sleep needed work.

## Wi-Fi on 5 GHz

`brcmfmac` saw only 2.4 GHz channels, and the card reported the placeholder MAC address every BCM43602 gets under Linux. Linux doesn't read the card's board data on the Mac, so the firmware runs on its defaults ([kernel bug 193121](https://bugzilla.kernel.org/show_bug.cgi?id=193121), open since 2017).

The fix is an NVRAM file for the firmware. I took the `MacBookPro13,3` one from [saqibmahmood's `04-wifi-5ghz`](https://github.com/saqibmahmood/macbookpro13-3-arch-linux-fixes/tree/main/04-wifi-5ghz), which also has a `swctrlmap_2g` correction without which 2.4 GHz joins fail, set its `macaddr=` to the Mac's Wi-Fi address, saved it as `/usr/lib/firmware/brcm/brcmfmac43602-pcie.txt`, and reloaded the driver:

```sh
sudo modprobe -r brcmfmac_wcc
sudo modprobe -r brcmfmac
sudo modprobe brcmfmac
```

NetworkManager rejoined on 5 GHz, channel 52, at −39 dBm instead of −78 dBm on 2.4 GHz, with a 450 Mbit/s link. No package owns the file, so updates leave it alone.

## Sound

PipeWire and ALSA ran, but the speakers stayed silent. According to [saqibmahmood's notes](https://github.com/saqibmahmood/macbookpro13-3-arch-linux-fixes/tree/main/01-sound), the kernel's `snd_hda_codec_cs8409` drives the Cirrus codec of the T2 Macs and leaves this Mac's speaker amplifiers off.

The fix is [davidjo's snd_hda_macbookpro](https://github.com/davidjo/snd_hda_macbookpro), from the AUR as [`snd-hda-macbookpro-dkms-git`](https://aur.archlinux.org/packages/snd-hda-macbookpro-dkms-git), built with `makepkg -si`. DKMS rebuilds it for each new kernel, downloading the matching mainline kernel source (about 150 MB) to patch its `sound/hda`. After a reboot, `modinfo -n snd_hda_codec_cs8409` points into `updates/dkms/` and `lsmod` shows about 200 KB, not 49 KB. The mixer is no test: play the driver's `tests/StereoTest32_reduced_m24dB.wav` with `pw-play` above about 50 % volume.

Then Omarchy 4.6.0 brought kernel 7.3.6, which turned the codec's jack table into a linked list and broke the DKMS build (`‘codec->jacktbl’ is a pointer`, [issue #241](https://github.com/davidjo/snd_hda_macbookpro/issues/241)). [PR #238](https://github.com/davidjo/snd_hda_macbookpro/pull/238) fixes it but isn't merged, so I saved its diff as `pr238.diff` next to the PKGBUILD, bumped `pkgrel`, applied it in `prepare()`, and rebuilt with `makepkg -siC`:

```sh
source=('git+https://github.com/davidjo/snd_hda_macbookpro.git'
        'pr238.diff')
sha256sums=('SKIP'
            'c87208a058568197279ada9ec11178d85f5873a639a8e24992c56b9c154fdf11')

prepare() {
    cd "${srcdir}/snd_hda_macbookpro"
    git apply "${srcdir}/pr238.diff"
}
```

## Touch Bar

The Touch Bar was dark: no Esc, no function keys. The kernel's Touch Bar drivers only match the T2's iBridge, so this T1 iBridge (`05ac:8600`) ended up with `hid-generic` and `hid-sensor-hub`, and the out-of-tree `macbook12-spi-driver-dkms` that Omarchy registers doesn't build on kernel 7.

The fix is the `apple-ibridge` and `apple-ib-tb` modules from [saqibmahmood's `02-touchbar`](https://github.com/saqibmahmood/macbookpro13-3-arch-linux-fixes/tree/main/02-touchbar), a patched fork of roadrunner2's `macbook12-spi-driver`. I build them per kernel, outside DKMS, and a boot service loads them (`tb_mode_param=keyboard fnmode=1 idle_timeout=-1 dim_timeout=-1`) and moves the iBridge's second HID interface from `hid-sensor-hub` to `apple-ibridge-hid`. A pacman hook on `usr/lib/modules/*/build/Makefile` rebuilds them when kernel headers are installed or upgraded. Never `dkms install` Omarchy's `macbook12-spi-driver-dkms`: its `APP7777` alias would load it during boot.

I also put Esc on Caps Lock with `kb_options = "caps:escape_shifted_capslock"` in `~/.config/hypr/input.lua` (Hyprland's config is Lua in this Omarchy).

Kernel 7.3 removed `struct acpi_driver`, which `apple-ibridge` registers, and the build failed with `storage size of ‘appleib_driver’ isn’t known`. The kernel already creates a platform device for the iBridge (`APP7777:00`), so we ported the driver to a `platform_driver` that matches it. Most of the change swaps `struct acpi_device` for `struct device`; the core is:

```c
static struct platform_driver appleib_driver = {
	.probe		= appleib_probe,
	.remove		= appleib_remove,
	.driver		= {
		.name			= "apple-ibridge",
		.acpi_match_table	= appleib_acpi_match,
		.pm			= &appleib_pm,
	},
};

module_platform_driver(appleib_driver);
```

It's upstream as [PR #3](https://github.com/saqibmahmood/macbookpro13-3-arch-linux-fixes/pull/3).

## Sleep

Deep sleep (S3) broke things. After a 45 s sleep the Mac took about 105 s to wake, with the USB-C ports dead until a reboot and the Radeon failing to resume (`SMU load firmware failed`), then a GPU reset, a crashed Hyprland and a black screen. Apple's firmware cuts power to both Thunderbolt controllers during sleep, and amdgpu can't bring the Radeon Pro 450 back from S3; the [13,3](https://github.com/aachojnacki/macbookpro13-3-linux) and [14,3](https://github.com/mihneadevries/mbp14-3-linux-sleep-fix) have the same trouble.

The fix is s2idle, adapted from [mihneadevries's 14,3 sleep fix](https://github.com/mihneadevries/mbp14-3-linux-sleep-fix), with hibernation off as it hits the same amdgpu failure. In `/etc/systemd/sleep.conf.d/90-mbp-sleep.conf`:

```ini
[Sleep]
MemorySleepMode=s2idle
AllowHibernation=no
AllowSuspendThenHibernate=no
AllowHybridSleep=no
```

The hook `/usr/lib/systemd/system-sleep/90-mbp-sleep` removes both Thunderbolt upstream ports before sleep and rescans their root ports after, so the kernel doesn't wait on dead bridges. It also unloads `brcmfmac` around sleep and turns off the T1's USB wakeup (see below). I left out the original's `acpi_call` `SOCW` calls, which `apple-ibridge` already makes.

<details>
<summary>The sleep hook, without its logging</summary>

```bash
#!/bin/bash
S=/run/mbp-sleep-hook
case $1 in
  pre)
    mkdir -p $S; : >$S/rootports
    for nhi in /sys/bus/pci/drivers/thunderbolt/0000:*; do
      [[ -e $nhi ]] || continue
      n=$(readlink -f "$nhi"); up=$(dirname "$(dirname "$n")"); root=$(dirname "$up")
      basename "$root" >>$S/rootports
      echo disabled >"$root/power/wakeup" 2>/dev/null
      echo 1 >"$up/remove"
    done
    wifi=$(readlink -f /sys/bus/pci/drivers/brcmfmac/0000:* 2>/dev/null | head -1)
    if [[ -n $wifi ]]; then
      echo 0 >"$wifi/d3cold_allowed"
      echo disabled >"$(dirname "$wifi")/power/wakeup" 2>/dev/null
      timeout 15 modprobe -r brcmfmac_wcc brcmfmac
      : >$S/wifi
    fi
    for u in /sys/bus/usb/devices/*; do
      [[ $(cat "$u/idVendor" 2>/dev/null):$(cat "$u/idProduct" 2>/dev/null) == 05ac:8600 ]] || continue
      echo disabled >"$u/power/wakeup" 2>/dev/null
    done
    ;;
  post)
    for r in $(sort -u $S/rootports 2>/dev/null); do
      echo 1 >"/sys/bus/pci/devices/$r/rescan"
    done
    if [[ -e $S/wifi ]]; then modprobe brcmfmac; rm -f $S/wifi; fi
    ;;
esac
exit 0
```

</details>

Omarchy's `omarchy-nvme-suspend-fix.service` keeps `0000:01:00.0` out of D3cold, but on the 15" models that's the Radeon, not the SSD ([omacom/omarchy#18669](https://github.com/omacom/omarchy/issues/18669)). So `/etc/udev/rules.d/90-mbp-nvme-no-d3cold.rules` matches NVMe controllers by PCI class:

```
ACTION=="add|bind", SUBSYSTEM=="pci", ATTR{class}=="0x010802", ATTR{d3cold_allowed}="0"
```

And, as in the 14,3 fix, devices suspend and resume one at a time, with `/etc/tmpfiles.d/90-mbp-pm.conf`:

```
w /sys/power/pm_async - - - - 0
```

Now 60 s sleeps resume in 0.3 s with USB-C, the hub's Ethernet, Wi-Fi, the GPU and Hyprland intact.

Omarchy 4.6.0 ignores the lid on external power; I want it to sleep, so `/etc/systemd/logind.conf.d/40-lid-external-power-suspend.conf` sets `HandleLidSwitchExternalPower=suspend`.

## Touch Bar dark after sleep

After s2idle the Touch Bar stayed dark. `apple-ib-tb` turns it off on suspend but on again only in `.reset_resume`, which runs after a USB reset, and s2idle resumes without one. The 14,3 repo patches another copy of the driver the same way:

```diff
 	.suspend = appletb_suspend,
+	.resume = appletb_reset_resume,
 	.reset_resume = appletb_reset_resume,
```

## The T1 wakes the Mac as the lid closes

Closing the lid started s2idle, which ended 1.7 s later with the lid still closed. The wakeup came through GPE `0x6D` and the xHCI, from the T1's iBridge, the only USB device with wakeup enabled. The hook's last loop disables its wakeup before each sleep, and a 43 s lid close then stayed asleep.

## Opening the lid doesn't wake it

Now the Mac also slept through the lid opening; only a key press woke it. On this Mac the lid's state arrives as an embedded controller query (`_Q20`) on the EC's GPE `0x07`, and the lid's own GPE never fires in s2idle. Linux arms the EC's GPE for s2idle wakeups only on machines with an LPS0 device (it calls `acpi_ec_mark_gpe_for_wake()` from `lps0_device_attach()`), and this Mac has none. So a module that makes that one call at boot fixes it:

```c
#include <linux/acpi.h>
#include <linux/module.h>

static int __init mbp_ec_wake_init(void)
{
	acpi_ec_mark_gpe_for_wake();
	return 0;
}

static void __exit mbp_ec_wake_exit(void)
{
}

module_init(mbp_ec_wake_init);
module_exit(mbp_ec_wake_exit);
MODULE_DESCRIPTION("Let EC events such as lid open wake Macs without LPS0 from s2idle");
MODULE_LICENSE("GPL");
```

Its `Makefile` is `obj-m := mbp_ec_wake.o`; DKMS rebuilds it for new kernels (`AUTOINSTALL="yes"`), and `/etc/modules-load.d/mbp-ec-wake.conf` loads it at boot. Other EC events can now wake the CPU briefly during sleep; the kernel handles them and goes back to idle without resuming. Some 14,3s have the same problem, and I reported it as [mihneadevries/mbp14-3-linux-sleep-fix#1](https://github.com/mihneadevries/mbp14-3-linux-sleep-fix/issues/1).

## Palm rejection

Disable-while-typing never kicked in. The internal keyboard reports vendor `0000`, while libinput's own quirk for it matches vendor `0x05AC`, so libinput never paired the keyboard with the touchpad. `/etc/libinput/local-overrides.quirks` marks it as internal, as in [saqibmahmood's `06-trackpad`](https://github.com/saqibmahmood/macbookpro13-3-arch-linux-fixes/tree/main/06-trackpad), and applies from the next login:

```ini
[Apple SPI Keyboard Module]
MatchName=Apple SPI Keyboard
MatchUdevType=keyboard
AttrKeyboardIntegration=internal
```

## What's left

- Touch ID: not set up.
- Sleep on battery: a long sleep on battery isn't tested yet.
- Upkeep. Update with `omarchy update` (Omarchy stops a plain `pacman -Syu`). A new kernel can break the Touch Bar and sound modules again, as 7.3 did. After rebuilding the Touch Bar modules for the running kernel, run `sudo rmmod apple_ib_tb apple_ibridge` before `sudo systemctl restart apple-touchbar.service`, which only loads them when none are loaded. An AUR update of the sound package drops my PKGBUILD patch, which can go once davidjo merges a 7.3 fix. And `omarchy-refresh-limine` resets `/boot/limine.conf`, dropping the PureDarwin entry.

## Links

- Omarchy: [Mac support](https://omarchy.org/manual/mac-support/), [dual boot install](https://omarchy.org/manual/dual-boot-install/)
- [OpenCore Legacy Patcher](https://dortania.github.io/OpenCore-Legacy-Patcher/)
- [saqibmahmood/macbookpro13-3-arch-linux-fixes](https://github.com/saqibmahmood/macbookpro13-3-arch-linux-fixes), and its [kernel 7.3 Touch Bar port](https://github.com/saqibmahmood/macbookpro13-3-arch-linux-fixes/pull/3)
- [davidjo/snd_hda_macbookpro](https://github.com/davidjo/snd_hda_macbookpro), and its [kernel 7.3.6 fix](https://github.com/davidjo/snd_hda_macbookpro/pull/238)
- [mihneadevries/mbp14-3-linux-sleep-fix](https://github.com/mihneadevries/mbp14-3-linux-sleep-fix), and the [lid wake report](https://github.com/mihneadevries/mbp14-3-linux-sleep-fix/issues/1)
- [aachojnacki/macbookpro13-3-linux](https://github.com/aachojnacki/macbookpro13-3-linux)
- [Kernel bug 193121](https://bugzilla.kernel.org/show_bug.cgi?id=193121)
- [omacom/omarchy#18669](https://github.com/omacom/omarchy/issues/18669)
- [Arch wiki: MacBookPro13,3](https://wiki.archlinux.org/title/MacBookPro13,3)
