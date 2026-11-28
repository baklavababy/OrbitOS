# Orbit OS 0.3

Orbit is an original x86 operating system written in NASM assembly. It boots a custom 16-bit real-mode kernel from a BIOS El Torito ISO; it does not contain Linux, GRUB, or an installer.

Orbit 0.3 adds its first network hardware support: a polled driver for VMware's emulated Intel E1000 adapter, Ethernet transmit/receive descriptor rings, and a small DHCPv4 client. On boot it asks the virtual network for an address. If successful, the System page shows the assigned IPv4 address and `NET` in the Terminal reports that DHCP worked.

The kernel also requests a 32-bit VBE framebuffer, preferring **1920×1080** and choosing the largest supported mode below that size if the exact mode is missing. It scales its own desktop to that mode and polls a standard PS/2 mouse for a software cursor and clickable cards.

## Configure VMware

1. Create a VM as **Other Linux (32-bit)** and choose **BIOS** firmware. UEFI is not supported.
2. Give it 1 CPU and 512 MB of memory. Orbit runs from the ISO and does not need a virtual hard disk.
3. Set its network connection to **NAT** and enable **Connect at power on**.
4. Set the virtual network adapter model to **Intel E1000**. Orbit 0.3 targets VMware's E1000 model, which emulates an Intel 82545EM adapter. If your VMware version does not show the model in its settings, power off the VM and set `ethernet0.virtualDev = "e1000"` in the VM's `.vmx` configuration file. Replace an existing `virtualDev` line rather than adding a duplicate.
5. Attach `OrbitOS_0.3_BIOS.iso` as the virtual CD/DVD and boot the VM.

No extra driver download is needed. VMware carries the guest's virtual Ethernet over the host's network connection, including the host's Wi-Fi connection. Orbit does not have a Wi-Fi radio driver; it sees the virtual Ethernet adapter.

## What works now

- Custom BIOS boot and 16-bit assembly kernel.
- VBE display mode selection, scaled desktop, BIOS keyboard, and PS/2 mouse cursor.
- VMware E1000 detection and initialization, with polled Ethernet frame transmit/receive rings.
- DHCPv4 Discover, Offer, Request, and Acknowledge flow. The client records the assigned IP, subnet mask, router, and DNS server and displays the IP.
- Notebook and Terminal apps. Terminal commands: `HELP`, `ABOUT`, `NET`, `CLEAR`, and `REBOOT`.

## What is still missing

DHCP is only the network setup step. Orbit 0.3 does not yet have general IPv4 routing, ARP, DNS queries, TCP, HTTP/HTTPS, or a browser, so it cannot open websites yet. Those layers need to be built above the E1000 driver in later stages. It also has no filesystem, persistent storage, installer, sound, USB support, multitasking, or UEFI.

## Build from source on Windows

Requirements: Windows 10/11, PowerShell 7, Python 3, and `curl.exe`. `build.ps1` downloads pinned NASM 3.02 and xorriso archives, checks their SHA-256 hashes, assembles the boot sector and kernel, then creates a BIOS ISO.

```powershell
pwsh -File .\build.ps1 -OutputIsoPath .\OrbitOS_0.3_BIOS.iso
```

Build intermediates go into `build-work` beside the script. The script checks the ISO's BIOS El Torito entry and boot image size; it does not start VMware or run the guest.

## References

- [Broadcom's VMware virtual NIC guide](https://knowledge.broadcom.com/external/article?legacyId=1001805) identifies VMware's E1000 adapter as an emulated Intel 82545EM NIC.
- [Intel 8254x Software Developer's Manual](https://www.intel.com/content/dam/doc/manual/pci-pci-x-family-gbe-controllers-software-dev-manual.pdf) documents the registers and descriptor rings used by the E1000 driver.
- [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131) defines DHCPv4.
- [VESA VBE 3.0 specification](https://www.sra.uni-hannover.de/Lehre/SS21/V_BSB/doc/vbe3.pdf) describes the video mode information and linear-framebuffer fields used by the graphics code.
- [NASM documentation](https://www.nasm.us/doc/) and the [xorriso xorrisofs manual](https://www.gnu.org/software/xorriso/man_1_xorrisofs.html) describe the build formats.
- [VMware virtual networking](https://knowledge.broadcom.com/external/article/309842) explains how NAT and bridged guests use host networking.
