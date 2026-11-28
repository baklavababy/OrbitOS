# Orbit OS 1.0

Orbit is an original x86 operating system written in NASM assembly. It boots from a BIOS El Torito ISO into its own 16-bit real-mode kernel. It does not contain Linux, GRUB, or an installer.

## What Orbit is

Orbit is its own very early operating system. VMware provides virtual hardware and a BIOS; Orbit's boot code starts Orbit's custom x86 kernel directly. It does not run on top of Windows, macOS, or Linux, and it does not use their desktop environments. The kernel and desktop are written for this project in assembly. It is a small experiment, not yet a general-purpose replacement for Windows or KDE.

Version 1.0 gives Orbit a desktop shell rather than a full-screen launcher: a blue-gradient wallpaper, desktop shortcuts with simple icons, a Start-style app menu, a compact bottom taskbar with named app buttons, and framed app windows with title bars and close/minimize controls. Labels now support lowercase. Click a shortcut or taskbar button to open or switch apps; press Escape or use a window button to return to the desktop. Only one app window is shown at a time, and windows cannot be moved or resized. Fallback resolutions are limited to 1280×800 so the desktop fits a typical VMware window.

Orbit includes **Orbit Browser**, a small browser built into the custom kernel. It uses the VMware E1000 virtual network card, DHCPv4, ARP, DNS A records, TCP, and plain HTTP. Type a hostname or an `http://` URL and press Enter. It fetches the root page and displays a few lines of text after removing HTML tags.

Orbit Browser is an early text browser, not Firefox. It has no TLS/HTTPS, JavaScript, CSS layout, images, cookies, page links, downloads, or filesystem. Many current sites require HTTPS and will not load. The address field holds up to 30 characters total; it always requests `/` on port 80 and ignores a path after the hostname.

## VMware setup and boot

1. Create a virtual machine as **Other Linux 2.6.x kernel (32-bit)** and select **BIOS** firmware. This is only VMware's closest machine profile; Orbit itself is not Linux. UEFI is not supported.
2. Set 1 virtual CPU and 512 MB of RAM. Orbit is a live ISO and does not use a virtual hard disk; if the wizard requires one, make a small 1 GB disk and leave Orbit running from the ISO.
3. Set networking to **NAT**, with **Connect at power on** enabled.
4. Choose **Intel E1000** as the network adapter. Orbit targets VMware's emulated Intel 82545EM. If the model is not listed, power off the VM and set `ethernet0.virtualDev = "e1000"` in its `.vmx` file, replacing any existing `virtualDev` line.
5. Attach `OrbitOS_1.0_Desktop_BIOS.iso` as the virtual CD/DVD and boot from it.
6. Click a desktop shortcut, choose an app from the bottom-left Start button, or press **1–4**. The taskbar buttons open or switch apps. Escape or a window button returns to the desktop.

The guest sees virtual Ethernet carried over the host's network connection. That can use the host's Wi-Fi, but Orbit does not include a Wi-Fi radio driver. No extra driver download is needed for VMware E1000.

## What is implemented

- Custom 16-bit x86 BIOS kernel and live boot image.
- VBE linear framebuffer, preferring 1920×1080 and using a supported mode up to 1280×800 otherwise.
- Correct per-row framebuffer addressing for clean drawing at scaled VBE resolutions.
- Correct left-to-right font rendering for the built-in text glyphs.
- Blue-gradient desktop, desktop shortcuts with simple icons, Start menu, named taskbar buttons, and framed app windows.
- Mixed-case text using Orbit's own compact bitmap font.
- BIOS keyboard input, PS/2 mouse cursor, Notebook, Terminal, System page, and Orbit Browser.
- Polled Intel E1000 frame driver for VMware's 82545EM/82540EM emulation.
- DHCPv4 address setup, ARP lookup for the gateway, DNS A query, a basic TCP client, HTTP/1.0 `GET /`, and basic HTML-tag removal for text display.

## Limits and build status

This is experimental kernel networking and has not been run in a VMware guest as part of this build. The ISO builder checks that the image contains a BIOS El Torito entry and the required 32 KiB boot image; it does not launch a VM. Network interoperability and the desktop appearance still need your hands-on check in VMware.

The shell currently shows one fixed-size app window at a time; windows cannot be moved or resized. Orbit also has no persistent storage, filesystem, installer, multitasking, sound, USB support, or UEFI. Network traffic is unencrypted because HTTPS/TLS is not implemented. Only use plain HTTP pages that you are comfortable viewing without encryption.

## Build on Windows

Requirements: Windows 10/11, PowerShell 7, Python 3, and `curl.exe`. The build script downloads pinned NASM 3.02 and xorriso archives and checks their SHA-256 hashes before building.

From this folder:

```powershell
pwsh -File .\build.ps1 -OutputIsoPath .\OrbitOS_1.0_Desktop_BIOS.iso
```

Change the output path to any new filename you want. Build intermediates go under `build-work`. The script checks the ISO structure, then prints its size and SHA-256. It does not start VMware.

## Source notes

- `boot.asm` jumps from the BIOS boot image to the kernel.
- `kernel.asm` contains Orbit's kernel, desktop, display, mouse, and E1000/DHCP support.
- `browser.asm` contains Orbit Browser's ARP, DNS, TCP, HTTP, and text rendering code.
- `make_boot_image.py` creates the fixed 32 KiB BIOS boot image.
- `build.ps1` assembles and packages the ISO.

## Protocol and tool references

- [RFC 826: ARP](https://www.rfc-editor.org/rfc/rfc826)
- [RFC 1035: DNS](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 791: IPv4](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 9293: TCP](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 1945: HTTP/1.0](https://www.rfc-editor.org/rfc/rfc1945)
- [Intel 8254x Software Developer's Manual](https://www.intel.com/content/dam/doc/manual/pci-pci-x-family-gbe-controllers-software-dev-manual.pdf)
- [NASM documentation](https://www.nasm.us/doc/)
- [xorriso xorrisofs manual](https://www.gnu.org/software/xorriso/man_1_xorrisofs.html)
