# Orbit OS 0.2

Orbit is a tiny original x86 operating system written in NASM assembly. It boots a custom 16-bit real-mode kernel directly from a BIOS El Torito image; the ISO contains no Linux, GRUB, or installer.

Version 0.2 replaces VGA Mode 13h with a VBE linear framebuffer. It asks the video BIOS for a 32-bit graphics mode, preferring **1920×1080**. If that mode is unavailable, it picks the largest suitable mode no larger than 1920×1080 and scales the desktop to fit. The System page displays the mode that was selected. A missing supported VBE mode produces a text error instead of a desktop.

The kernel draws its own pixel-art desktop and polls a standard PS/2 mouse for a software pointer and clickable Notebook and Terminal cards. A 5×7 font is scaled with the interface. The keyboard uses BIOS services.

## Create a VMware virtual machine

1. Create a new VM and select **Other Linux (32-bit)** (or **Other** if that option is unavailable).
2. Use **BIOS** firmware. UEFI is not supported.
3. Assign 1 CPU and 512 MB of RAM. The live ISO does not need a virtual hard disk.
4. Attach `OrbitOS_0.2_BIOS.iso` as the virtual CD/DVD and boot it.
5. If the display does not use 1920×1080, open the System page after boot to see which VBE mode the VM provided.

VMware presents a virtual Ethernet card to a guest, even when the host connects over Wi-Fi. Orbit 0.2 does not yet include an Ethernet driver or network stack, so it has no Internet access. The mouse support here is for a standard PS/2 mouse; if the VM is set to USB tablet-only mode, change the virtual pointing device to include PS/2 mouse compatibility.

## Use Orbit

- Click the Notebook or Terminal card, or press `1` or `2`.
- Press `3` to open System information.
- Press `Esc` to return home. On an app page, click near the bottom to return home.
- Notebook text exists only in RAM until shutdown.
- The Terminal accepts `HELP`, `ABOUT`, `CLEAR`, and `REBOOT`.

## What is implemented and what is not

**Implemented:** BIOS boot, custom assembly kernel, VBE mode selection and linear-framebuffer drawing, scaled desktop, BIOS keyboard input, PS/2 mouse packet polling, software cursor, clickable app cards, RAM-only notebook, built-in command loop, and system information.

**Not implemented yet:** browser, Wi-Fi or Ethernet driver, TCP/IP, Internet access, filesystem, persistent storage, installer, sound, USB support, multitasking, or UEFI. VMware's host network connection is not directly usable by this kernel until Orbit has its own network driver and protocol stack.

## Build from source on Windows

Requirements: Windows 10/11, PowerShell 7, Python 3, and `curl.exe`. The build script downloads pinned NASM 3.02 and xorriso archives, checks their SHA-256 hashes, assembles the boot sector and kernel, then creates a BIOS ISO.

```powershell
pwsh -File .\build.ps1 -OutputIsoPath .\OrbitOS_0.2_BIOS.iso
```

Build intermediates go into `build-work` beside the script. The script checks the ISO's BIOS El Torito boot entry and boot-image size. It does not start VMware or run the guest.

## References

- [VESA VBE 3.0 specification](https://www.sra.uni-hannover.de/Lehre/SS21/V_BSB/doc/vbe3.pdf) describes the BIOS video mode information and linear-framebuffer fields used by the kernel.
- [NASM documentation](https://www.nasm.us/doc/) describes the flat binary output used for the boot image.
- [xorriso xorrisofs manual](https://www.gnu.org/software/xorriso/man_1_xorrisofs.html) describes BIOS El Torito images.
- [VMware virtual networking](https://knowledge.broadcom.com/external/article/309842) explains guest NAT and bridged virtual networking.
- [VMware bridged networking with Wi-Fi](https://knowledge.broadcom.com/external/article/324982) describes how a guest can use the host's Wi-Fi connection through virtual networking.
