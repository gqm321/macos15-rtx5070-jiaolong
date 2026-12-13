# macOS 15 on a MECHREVO JIAOLONG (Ryzen 9 7845HX + RTX 5070 Laptop)

A complete write-up of getting **macOS Sequoia 15.8.1** running on an AMD Ryzen 9 7845HX laptop
with an NVIDIA RTX 5070 Laptop GPU in **MUX (discrete-only) mode** — first inside QEMU/KVM with
GPU passthrough, then **migrated to a bare-metal partition** driven by a self-built OpenCore. The
bare-metal install was later updated in place to **15.8.2 (24H232)** and then **15.8.3 (24H241)**.

> **TL;DR** — bare metal is usable: desktop, Metal 3, brightness keys/slider, internal keyboard,
> Wi-Fi, **internal Bluetooth**, the I2C touchpad and **internal audio** all work. Audio needs the
> community SN6140 AppleALC (layout 15) — upstream AppleALC has no entry for this codec. Internal
> Bluetooth (MT7922) uses `YYavicWiFi` 0.7.2+'s USB ID masking + NVRAM setup together with
> `BlueToolFixup.kext` and `/etc/bluetool/BT_RAM_CODE_MT7922_1_1_hdr.bin`. macOS 15.8.2 fixed the S5
> shutdown reset; the OpenCore "Shutdown" item is kept as a fallback.

---

## Hardware

| Part | Model | Notes |
|---|---|---|
| CPU | AMD Ryzen 9 7845HX, 12C/24T (Zen 4, Raphael/Hawk Point) | kernel patch `cpuid_cores_per_package = 12` |
| dGPU | NVIDIA RTX 5070 Laptop (GB206M, 8 GB) | `01:00.0`, internal panel wired to it (MUX) |
| iGPU | AMD Raphael `1002:164e` | must be **disabled** in macOS (`disable-gpu`) |
| Panel | NE160QDM-NZL, 2560×1600 **300 Hz** | macOS runs 2048×1280 @ 300 Hz scaled mode |
| Wi-Fi / BT | MediaTek MT7922 (`14C3:7922`) | Wi-Fi works via YYavicWiFi; BT half (`13D3:3585`, masked to `0489:E0D8` by YYavicWiFi) works with BlueToolFixup + `/etc/bluetool/` firmware |
| Ethernet | Realtek RTL8125 | no macOS driver available |
| Audio | **Conexant SN6140** (`14F1:1F87`, subsystem `1D05:3010`) | works with the community layout 15 AppleALC build; upstream AppleALC has no entry |
| Input | internal keyboard is **PS/2 (i8042)**; touchpad is I2C HID (`093A:0255`) | keyboard needs VoodooPS2; touchpad needs VoodooI2C |
| Storage | ZHITAI TiPlus7100 1 TB (Linux + macOS); YMTC PC41Q (Windows) | ⚠️ NVMe numbering **swaps between boots** — always use `/dev/disk/by-id/` |

Software: **macOS 15.8.3 (24H241; installed as 15.8.1, updated in place via 15.8.2)**, **NullMoth 1401 /
NVIDIA driver 2.6.5** (the 1401 app updates the driver independently), OpenCore with a config
derived from the community EFI described in [`docs/04-reference-notes.md`](docs/04-reference-notes.md),
SMBIOS **MacPro7,1** (`UpdateSMBIOSMode = Custom`).

> **15.8.3 note (2026-11-19).** The 15.8.2 → 15.8.3 update installed normally and every component listed
> below behaved as on 15.8.2, with no EFI change. The OpenCore/kext set is unchanged except YYavicWiFi,
> which went 0.7.2 → 0.7.3 (see troubleshooting #7).

---

## Two routes

### A. VM route (worked, now retired)

QEMU/KVM with **vfio passthrough of the 5070**, plus a GRUB entry and a systemd unit so that the
machine "boots into macOS" and powering the guest off powers the host off — close enough to a real Mac.
See [`docs/01-vm-route.md`](docs/01-vm-route.md).

- Hard requirement: **BAR1 must be shrunk to 4 GiB** first; with 8 GiB the guest firmware hangs at
  `PCI configuration`.
- Traps: systemd ordering cycle, APM-partitioned installer ISO, host loses its display once vfio grabs the GPU.

### B. Bare-metal route (current)

Install macOS inside the VM → **transplant only the APFS container** onto a real partition → boot it
with a self-built OpenCore. See [`docs/02-baremetal-route.md`](docs/02-baremetal-route.md).

- Partitions: `p4` 512 MiB ESP (OpenCore) + `p5` 237.9 GiB APFS (macOS).
- Transplant: `qemu-img dd ... bs=4096 skip=51205 count=60241910`.
- Bootloader: `tools/baremetal/build-efi-ref.py` builds a 512 MiB FAT32 image, `dd` it to `p4`.

---

## Status

| Item | State | Notes |
|---|---|---|
| Desktop / WindowServer | ✅ | MacPro7,1, Metal 3 |
| GPU | ✅ | NVRM / NVRMFB / NVAccel / NVRMAGDC all loaded; OpenCore shrinks BAR1 to 64 MiB at boot (`ResizeAppleGpuBars = 0`), the driver re-expands it to 8 GiB |
| Brightness (keys + slider) | ✅ | needs `nvrmacpibl=1` boot-arg — see troubleshooting #6 |
| Internal keyboard | ✅ | VoodooPS2Controller + plugins |
| Wi-Fi | ✅ | YYavicWiFi 0.7.3 + `-yyavicnoverify` on 15.8.2 / 15.8.3; captive-portal login works; usable ~30 s after the kernel starts (~51 s with 0.7.2) |
| External mouse / USB | ✅ | |
| Touchpad | ✅ | `093A:0255` I2C HID; VoodooI2C 2.9.1 + VoodooI2CHID + `-vi2c-force-polling` |
| Internal audio | ✅ | community SN6140 AppleALC (layout 15) + `alcid=15`; speakers, wired-headphone output, mic input and headphone hot-plug verified 2026-11-07, Bilibili playback in sync. Sleep/wake and cold-boot stability not yet recorded |
| Internal Bluetooth | ✅ | YYavicWiFi 0.7.3 (masks `13D3:3585` → `0489:E0D8`, sets NVRAM keys) + BlueToolFixup 2.7.2 + `/etc/bluetool/BT_RAM_CODE_MT7922_1_1_hdr.bin`; `Chipset: SRS_7922`, Bluetooth headset audio verified 2026-12-13 |
| Battery | ❌ | the real EC is shadowed by a fake one; enabling it hangs boot |
| Shut down | ✅ | fixed by macOS 15.8.2; the OpenCore "Shutdown" item is kept as a fallback |
| Resolution / HiDPI | 🟡 | 1280×800 is the only crisp mode; the driver rejects custom HiDPI framebuffers |

### Internal audio (SN6140, community AppleALC)

The codec is not in upstream AppleALC's table, so no `layout-id` works with the official kext. On
2026-11-07 the build from
[chenhggu6475/Senary-SN6140-AppleALC-Hackintosh](https://github.com/chenhggu6475/Senary-SN6140-AppleALC-Hackintosh)
(`SN6140-Test-v1`, runtime tag `DBG-199-2026-10-26`, x86_64) was installed into the live ESP:

- `EFI/OC/Kexts/AppleALC.kext` replaced; the previous kext and `config.plist` are in
  `EFI/OC/backups/sn6140-audio-<timestamp>/`
- boot-args gained `alcid=15 alcdelay=1000` (`alcid=` has the highest priority inside AppleALC, it
  overrides any `layout-id` property)
- the HDA device's `layout-id` is now **data** 15; the old `<integer>12</integer>` was never read by
  AppleALC, which expects an `OSData`

**Result on this unit (2026-11-07): internal speakers, wired-headphone output and mic input all work;
Bilibili playback is audio/video in sync, and inserting/removing the headphone switches the output
correctly.** That also matches the topology check done from Linux: the codec is `14f11f87` rev `0x100100`
subsystem `1d053010`, and every node referenced by `Platforms15.xml` — 0x10/0x11 outputs, 0x13/0x14
inputs, 0x17 speaker, 0x19/0x1a mic, 0x16 headphone — exists on it. Still unrecorded: sleep/wake,
switching back from Windows, and cold-boot repeatability.

After booting macOS:

```sh
ioreg -r -n AppleALC -l -w0 | grep VersionInfo   # DBG-199-2026-10-26 == the custom build is loaded
system_profiler SPAudioDataType                  # Built-in Speaker / Headphones / Microphone
```

Turn the volume down before the first playback test and mute immediately on squealing. Restore with
`sh EFI/OC/backups/sn6140-audio-<timestamp>/restore.sh /Volumes/EFI`, or flash a known-good image.
Rebuilding the ESP has a matching flag: `build-efi-ref.py --sn6140-audio`.

---

## Repository layout

```
docs/01-vm-route.md         VM + autostart (GRUB entry + systemd), history and traps
docs/02-baremetal-route.md  bare-metal transplant: partitions, APFS copy, ESP build, first boot
docs/03-troubleshooting.md  ★ every symptom → root cause → fix, including dead ends
docs/04-reference-notes.md  where the reference EFI came from, upstream NullMoth issues, caveats
docs/05-hidpi.md            HiDPI "looks like" sizes on the 2560x1600 panel (nvfbhidpi + display override)
configs/                    sanitized OpenCore config, ESP build recipes, SSDTs
tools/baremetal/            ESP builder, installer, OpenCore log reader, macOS-side helpers
tools/vm/                   vfio / BAR1 / launcher / GRUB+systemd install / cleanup
tools/misc/                 QMP, in-place FAT32 patcher, GPT conversion
attic/                      retired GRUB entry and systemd unit, kept verbatim
```

---

## Quick start (bare metal)

```bash
# 0) deps: python3 + pyfatfs (builds the FAT32 image entirely in user space, no root needed)
python3 -m pip install --target .pylib pyfatfs

# 1) build the ESP image (brightness arg, Wi-Fi + 15.8.2/15.8.3 gate bypass, BlueToolFixup for MT7922 BT,
#    PS/2 keyboard, I2C touchpad, RestrictEvents for update visibility, Shutdown menu item kept as a fallback)
python3 tools/baremetal/build-efi-ref.py --cores 12 --wifi --wifi-noverify --bt \
        --voodoo-i2c --restrictevents --acpibl --shutdown-tool --sn6140-audio --out esp-baremetal.img

# 2) flash it to p4 (⚠️ by-id only — nvme0n1/nvme1n1 swap on this machine)
sudo dd if=esp-baremetal.img \
     of=/dev/disk/by-id/nvme-ZHITAI_TiPlus7100_1TB_ZTA71T0AB252817B43-part4 bs=4M conv=fsync
```

`build-efi-ref.py` expects `reference-efi/` (the OpenCore + kext tree) and `kexts/` (YYavicWiFi,
BlueToolFixup, VoodooPS2, VoodooI2C/VoodooI2CHID, SN6140 AppleALC, VoodooHDA) next to the repo root.
Those third-party binaries are **not** included here; see [`docs/04-reference-notes.md`](docs/04-reference-notes.md)
for how to obtain them (and for the one-time `/etc/bluetool/BT_RAM_CODE_MT7922_1_1_hdr.bin` firmware copy).

---

## Four lessons that cost us the most time

1. **Do not extrapolate a working VM config to bare metal.** The VM config carried
   `Booter>Quirks>DisableVariableWrite = True`, which silently blocks NVRAM writes — so NullMoth's
   "start once without the driver" flag never persisted and *every* "driver disabled" test was
   actually running with the driver. Wasted days.
2. **A known-good EFI from the same platform class is worth more than any amount of tweaking.**
   What finally worked was a community EFI from an *R9 8945HX + RTX 5060 laptop*: it already had
   `disable-gpu` for the iGPU, `Kernel>Block` of `IONDRVSupport`, five SSDTs, 27 kernel patches and
   MacPro7,1. We changed one value (core count) and reached the desktop.
3. **Know which layer you are resizing BARs in.** `Booter>ResizeAppleGpuBars` runs *after* boot.efi
   and is an enable/limit quirk: `0` enables it (reduce GPU BARs to the smallest the device supports),
   `-1` disables it. The reference config uses `0`, so OpenCore hands macOS a 64 MiB BAR1 here; the
   NVIDIA driver later calls `placeLargeBar1()` and re-expands it to 8 GiB. `UEFI>ResizeGpuBars` runs
   *before* boot.efi and takes `n` = 2^n MB. Writing `12` into `ResizeAppleGpuBars` means **4 KiB**,
   not 4 GiB — it kills the boot. We made exactly that mistake and then misread `0` as "off".
4. **A point update can silently disable a kext that pins the OS build.** YYavicWiFi 0.7.x checks
   `Darwin == 24.6` and `OS Build Version == 24H32`; 15.8.2 is `24H232` and 15.8.3 is `24H241`, so the
   kext disables its native Wi-Fi layer instead of panicking. `-yyavicnoverify` is upstream's tester
   switch; the real fix is a kext built for the new build. The switch has worked unchanged on 15.8.2
   and 15.8.3.

---

## License

Scripts and text in this repository (`tools/`, `docs/`, `configs/`) are MIT.
Third-party binaries (OpenCore, kexts, the NullMoth driver) are **not** redistributed here and carry
their own licenses — several forbid commercial use. Check each project's LICENSE before shipping anything.
