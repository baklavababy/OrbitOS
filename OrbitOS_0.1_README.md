# Orbit OS 0.1

Orbit is a tiny original x86 operating system, written as a boot sector and a 16-bit real-mode kernel in NASM assembly. Its small graphical desktop uses VGA Mode 13h at 320×200, an original 5×7 pixel font, keyboard navigation, a RAM notebook, a command terminal, and a system information page.

This is not a Linux distribution. The ISO contains no Linux kernel, GNU/Linux userland, GRUB, or installer. It uses BIOS keyboard input, VGA mode switching, and a BIOS reboot call. The kernel draws the desktop directly into VGA memory.

## Run it yourself in VMware

1. Create a new virtual machine with **Other Linux (32-bit)** or **Other** as the guest type.
2. Set its firmware to **BIOS**. This image does not support UEFI.
3. Give it 1 CPU and 512 MB RAM. A virtual hard disk is not needed.
4. Attach `OrbitOS_0.1_BIOS_Final.iso` as the virtual CD/DVD and power on.
5. If VMware does not boot from the CD automatically, set the virtual CD/DVD first in the VM boot order.

Use the VM console keyboard after it boots:

- `1` opens the Notebook. It accepts a short line of text and keeps it in RAM until shutdown.
- `2` opens the Terminal. Type `HELP`, `ABOUT`, `CLEAR`, or `REBOOT`, then press Enter.
- `3` opens the System page.
- `Esc` returns to the home screen.

## What this prototype does not do

Orbit has no filesystem, installer, persistent storage, networking, sound, USB support, multitasking, or UEFI boot. Notebook text is lost when the VM powers off. It is intentionally a small live experiment, not a replacement for a daily-use operating system.

The ISO was structurally checked for its BIOS El Torito boot entry and 32 KiB load image. It was not launched in VMware; you will be the first person to run it.

Prebuilt ISO SHA-256 is recorded in the delivered build notes.

## Build from source on Windows

Requirements: Windows 10/11, PowerShell 7, Python 3, and `curl.exe`. `build.ps1` downloads pinned NASM 3.02 and xorriso Windows archives, verifies their SHA-256 checksums, assembles the boot sector and kernel, then creates the BIOS ISO.

```powershell
pwsh -File .\build.ps1 -OutputIsoPath .\OrbitOS_0.1_BIOS_Final.iso
```

Build intermediates stay in `build-work` beside the script.

## Tool references

- NASM's official documentation describes flat binary output, which this project uses for its BIOS-loaded image: <https://www.nasm.us/doc/>
- xorriso's `xorrisofs` manual describes El Torito BIOS boot images and the `-boot-load-size` option: <https://www.gnu.org/software/xorriso/man_1_xorrisofs.html>
- NASM 3.02 Windows executable archive: <https://www.nasm.us/pub/nasm/releasebuilds/3.02/win64/nasm-3.02-win64.zip>
- Pinned xorriso-for-Windows build: <https://github.com/PeyTy/xorriso-exe-for-windows/tree/9236798071b26ab7032cd82b4a5635fcf7c1409c>
