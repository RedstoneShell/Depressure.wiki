If you need to customize system, you need to know how to work with logging of system.

Kernel log everything by COM (UART) port, here how to use that:

# Boot Phase
Here's logs at start of booting process.
## UEFI Logging
At start of computer, or if accuracy QEMU, UEFI start booting phase, and after PXE and DXE, he start to scan every storage devices at PC.

Heres example log:
```text
BdsDxe: failed to load Boot0001 "UEFI QEMU DVD-ROM QM00003 " from PciRoot(0x0)/Pci(0x1,0x1)/Ata(Secondary,Master,0x0): Not Found
BdsDxe: loading Boot0002 "UEFI QEMU HARDDISK QM00001 " from PciRoot(0x0)/Pci(0x1,0x1)/Ata(Primary,Master,0x0)
BdsDxe: starting Boot0002 "UEFI QEMU HARDDISK QM00001 " from PciRoot(0x0)/Pci(0x1,0x1)/Ata(Primary,Master,0x0)
```

We see that at start, UEFI try to read CD-ROM, because QEMU register it for disks, UEFI scan it and don't found `/EFI/BOOT/BOOTX64.EFI` file, and throw error.

After UEFI scan HDD that mounted by QEMU as FAT32 filesystem, where is Depressure.

UEFI scan it and find Depressure BOOTX64.EFI, and jump to he.

## Booting of kernel

After UEFI jump at `BOOTX64.EFI`, booter sent debug info at screen of UEFI is a:
```text
[] enter
[] BS ptr: 0x000000007FE83BA0
[] BS sig: 0x56524553544F4F42
[] GOP call
[] GOP status: 0x0000000000000000
[] GOP ptr: 0x000000007EC2DBB8
[] Mode ptr: 0x000000007EC2DA18
[] Mode dump:
 
0x000000020000001E
 
0x000000007EC2DA98
 
0x0000000000000024
 
0x0000000080000000
 
0x00000000001D5000
 
0xAFAFAFAF6C617470
 
0x0000000000000050
 
0xAFAFAFAFAFAFAFAF
[] fb_width: 0x0000000000000320
[] fb_height: 0x0000000000000258
[] fb_format: 0x0000000000000001
[] fb_base: 0x0000000080000000
[] calling LP
[] ALL DONE
[] Stall 2s
[] JUMPING TO KERNEL
```

After `enter`, booter dump BS (BootServices), and he successfully found BS pointer at `0x000000007FE83BA0`, and signatre `0x56524553544F4F42 (ASCII: BOOTSERV)`.

After BS, booter dump data about GOP (Graphics Output Protocol), GOP Status = 0 is EFI_SUCCESS, after he get pointer to GOP `0x000000007EC2DBB8`, and GOP Mode pointer `0x000000007EC2DBB8`. Mode is a structure of GOP Writing to screen mode, first `0x000000020000001E` is a GOP Mode (1E Videomode), second `0x000000007EC2DA98` is a pointer at `EFI_GRAPHICS_OUTPUT_MODE_INFORMATION` of this mode, third `0x0000000000000024` is a size of info structure in bytes (36 bytes in decimal), fourth `0x0000000080000000` is a FrameBufferBase address where writes data to display at screen, fivth `0x00000000001D5000` is a FrameBufferSize for 800x600 screen with 32bit depth is a 1,92MB, sixth `0xAFAFAFAF6C617470` and eighth `0xAFAFAFAFAFAFAFAF` is a memory padding or magic values `6C 61 74 70` in ASCII is a `ptal` or `lptp`, seventh `0x0000000000000050` is a Pixel Per Line.

After GOP, booter dump data about `Framebuffer`. For 800x600 screen is `fb_w:0x0000000000000320` and `fb_h:0x0000000000000258`, `fb_format:0x0000000000000001` is a GOP Mode, 0 - RGB (In real screens), 1 - BGR (Most popular in QEMU and Emulators), 2 - BitMask (Hard type). After he jump to kernel.

## Starting of kernel and init drivers.
After `BOOTX64` receive control to Depressure, he log by UART data:
```text
[kmain] === Depressure OS ===
[kmain] early log ready
[kmain] GDT/IDT installed
```
After he start first driver initialization.
### ACPI
After kernel start driver init, ACPI loading first and log everything:
```text
[acpi] driver entry
[acpi] locating UEFI RSDP
[acpi] RSDP lookup status=0x0000000000000000 pointer=0x000000007FB7E014
[acpi] RSDP valid revision=0x0000000000000002
[acpi] XSDT address=0x000000007FB7D0E8
[acpi] scan XSDT @ 0x000000007FB7D0E8
[acpi] root entries=0x0000000000000005
[acpi] validate table @0x000000007FB7D0E8
[acpi] table XSDT length=0x000000000000004C
[acpi] validate table @0x000000007FB79000
[acpi] table FACP length=0x0000000000000074
[acpi] FADT PM1a control=0x000000000000B004 PM1b control=0x0000000000000000 SCI_EN=0x0000000000000001 S5=0x0000000000000001 typeA=0x0000000000000000 typeB=0x0000000000000000 status=0x0000000000000000
[acpi] validate table @0x000000007FB78000
[acpi] table APIC length=0x00000000000000A0
[acpi] validate table @0x000000007FB77000
[acpi] table HPET length=0x0000000000000038
[acpi] validate table @0x000000007FB76000
[acpi] table WAET length=0x0000000000000028
[acpi] validate table @0x000000007FB75000
[acpi] table BGRT length=0x0000000000000038
[acpi] validate table @0x000000007FB7A000
[acpi] table DSDT length=0x0000000000002348
[acpi] refreshing PIIX4 PCI state
[acpi] PIIX4 found=0x0000000000000000 BDF=0x0000000000000000:0x0000000000000000.0x0000000000000000 PMBASE=0x0000000000000000
[acpi] driver registration result=0x0000000000000000
[acpi] initialization complete status=0x0000000000000000 tables=0x0000000000000007
```