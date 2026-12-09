# SteamOS on a SATA drive: appendix and checklist

Contributor rules and the command list: [CONTRIBUTING.md](CONTRIBUTING.md).

<p align="center"><strong><a href="https://www.linkedin.com/feed/update/urn:li:activity:7534403265720115200/">Read the full story on LinkedIn</a></strong></p>

Companion files for the [LinkedIn article](https://www.linkedin.com/feed/update/urn:li:activity:7534403265720115200/). This repo holds the printable checklist, the full commands and scripts, and the references. The article carries the story and its figures; the GIFs are not published here.

## Contents

- [Checklist](#checklist)
- [Scripts](#scripts)
- [1. Verify UEFI boot mode](#1-verify-uefi-boot-mode)
- [2. Identify the target disk](#2-identify-the-target-disk)
- [3. Edit the installer for SATA](#3-edit-the-installer-for-sata)
- [4. Rerun the installer](#4-rerun-the-installer)
- [5. Restore networking on first boot](#5-restore-networking-on-first-boot)
- [6. Format the games drive](#6-format-the-games-drive)
- [7. Boot SteamOS once from Ubuntu](#7-boot-steamos-once-from-ubuntu)
- [8. Repair a half-finished install](#8-repair-a-half-finished-install)
- [References](#references)
- [The article](#the-article)

## Checklist

<p align="center">
  <a href="https://chasko-labs-nfl-bdb2027-webp.s3.us-east-2.amazonaws.com/webp/steamos-sata/linkedin/checklist/steamos-sata-checklist-letter.pdf"><img src="assets/checklist-thumbnail.png" alt="One-page SteamOS on a SATA drive checklist: Buddy at a workbench under a lamp in the header, with six numbered sections for install, first boot, dual boot, BIOS and games." width="420"></a>
</p>

<p align="center">
  <a href="https://chasko-labs-nfl-bdb2027-webp.s3.us-east-2.amazonaws.com/webp/steamos-sata/linkedin/checklist/steamos-sata-checklist-letter.pdf">PDF, US Letter</a> &middot;
  <a href="https://chasko-labs-nfl-bdb2027-webp.s3.us-east-2.amazonaws.com/webp/steamos-sata/linkedin/checklist/steamos-sata-checklist-letter.png">PNG, 300 dpi</a>
</p>

**Before you install**

- [ ] Unplug all drives except SATA target + installer stick
- [ ] Boot `UEFI: SanDisk, Partition 1`, not legacy USB
- [ ] Run `lsblk` · write down target letter

**Installer**

- [ ] Edit `repair_device.sh` · `DISK=/dev/sdX` · `DISK_SUFFIX=` empty · comment both `sanitize_all` calls
- [ ] Before reruns · `sudo umount "${DISK}"*`

**First boot**

- [ ] No networks found · `Ctrl+Alt+F4` → log in as `deck` → `systemctl start NetworkManager` → `Ctrl+Alt+F1`
- [ ] Games drive · `Settings > Storage` → select drive → press `F4`

**Dual boot with Ubuntu**

- [ ] Ubuntu → SteamOS, one boot · `steamos-boot` · `BootNext` via PARTUUID · `BootOrder` untouched · set `ESP_PARTUUID` first
- [ ] Manual fallback · read SteamOS number in `efibootmgr` · `sudo efibootmgr -n XXXX && sudo reboot` · do not copy `0001`
- [ ] SteamOS → Ubuntu · `Steam Menu > Power > Restart` · Ubuntu stays default · no command

**BIOS**

- [ ] Fast Boot Ultra Fast · chosen · cost: UEFI Setup needs CMOS clear · power off · unplug power · press `CLRCBTN1` · redo boot order

**Games**

- [ ] Windows games → Proton · DXVK → DirectX 9/10/11 · VKD3D-Proton → DirectX 12 · Mesa RADV + ACO → Vulkan driver + shader compiler · AMD

> [!WARNING]
> These commands erase disks. Unplug every drive you are not working on, identify the target by size, and check the drive letter again before each run. Boot entry numbers are per machine: read your own with `efibootmgr` instead of copying `0001`.

## Scripts

| Script                                           | Purpose                                                                                     | Writes to disk      |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------- | ------------------- |
| [`steamos-boot`](scripts/steamos-boot)           | One-time boot from Ubuntu into SteamOS through `BootNext`; creates the UEFI entry if absent | UEFI variables only |
| [`steamos-esp-check`](scripts/steamos-esp-check) | Mount a SteamOS drive read-only, check its bootloader files and list UEFI entries           | Nothing             |

Both scripts re-run themselves with `sudo` when needed. `steamos-boot` refuses to run until you set your own `ESP_PARTUUID`.

## 1. Verify UEFI boot mode

Boot the recovery stick from its UEFI entry, then check that EFI variables are available. The output must not be empty.

```bash
ls /sys/firmware/efi/efivars | head
```

Use the UEFI entry for the stick. The legacy entry can stop at "Reboot and Select proper Boot device."

## 2. Identify the target disk

```bash
lsblk
```

Identify the SATA target by size and write down its letter. Drive letters move when disks are added or removed.

## 3. Edit the installer for SATA

The stock `~/tools/repair_device.sh` targets the Steam Deck's NVMe device. Change the disk and partition suffix:

```diff
- DISK=/dev/nvme0n1
- DISK_SUFFIX=p          # partitions are nvme0n1p1 to p8
+ DISK=/dev/sdX          # your target from lsblk
+ DISK_SUFFIX=           # empty: partitions are sdX1 to sdX8
```

Find the two `sanitize_all` calls and comment them out. Keep the function definition.

```bash
grep -n sanitize_all ~/tools/repair_device.sh
```

`sanitize_all` issues an NVMe secure-erase. It has no useful SATA equivalent and stops this install.

Verify the edit before running anything:

```bash
grep -n '^DISK' ~/tools/repair_device.sh
```

The output must show your `lsblk` target and an empty `DISK_SUFFIX=`.

## 4. Rerun the installer

Run the installer from Konsole (`Ctrl+Alt+T`) so the output stays visible. The desktop shortcut closes as soon as the script exits.

```bash
DISK=/dev/sdX                                  # your target from lsblk
sudo lsblk -o NAME,SIZE,PARTLABEL "$DISK"      # last look before the wipe
sudo umount "${DISK}"*                         # release auto-mounted partitions
grep -n '^DISK' ~/tools/repair_device.sh       # stop unless this shows the same disk
sudo bash /home/deck/tools/repair_device.sh all
```

If the installer reports this error:

```text
Checking that no-one is using this disk right now ... FAILED
This disk is currently in use - repartitioning is probably a bad idea.
```

run the `umount` line above and start the installer again from Konsole. When **Reimaging complete** appears, remove the installer stick and choose **Proceed**.

## 5. Restore networking on first boot

For "No networks found" on a wired-only machine:

1. Press `Ctrl+Alt+F4`.
2. At `steamdeck login:`, enter `deck`. There is no password.
3. Start NetworkManager:

   ```bash
   systemctl start NetworkManager
   ```

4. Press `Ctrl+Alt+F1` to return to setup.

## 6. Format the games drive

In **Steam Menu > Settings > Storage**, select the games drive, check its model, and press `F4` to format it. Set it as the default install location afterward. This erases the second drive in the install.

## 7. Boot SteamOS once from Ubuntu

`steamos-boot` finds the SteamOS EFI partition by PARTUUID, creates a `SteamOS-disk` UEFI entry if needed, sets `BootNext`, and reboots. It restores `BootOrder` after creating the entry, so Ubuntu remains the default for the following boot.

### Install

Find the SteamOS EFI partition PARTUUID:

```bash
lsblk -o NAME,PARTLABEL,PARTUUID | grep esp
```

Install the script and put that PARTUUID in `ESP_PARTUUID`:

```bash
git clone https://github.com/BryanChasko/steamos-on-sata.git
cd steamos-on-sata
install -D -m 755 scripts/steamos-boot ~/bin/steamos-boot
$EDITOR ~/bin/steamos-boot
```

### Use

```bash
steamos-boot              # set BootNext to SteamOS, then reboot
steamos-boot --no-reboot  # set BootNext only, reboot when ready
```

### Manual fallback

```bash
efibootmgr                              # read your SteamOS number from this listing
sudo efibootmgr -n XXXX && sudo reboot  # replace XXXX with that number
```

To return to Ubuntu from SteamOS, use **Steam Menu > Power > Restart**. Ubuntu remains the default boot entry, so no command is needed.

### Fast Boot and CMOS

Fast Boot Ultra Fast is a deliberate choice after the install. The cost is that UEFI Setup then takes a CMOS clear:

1. Power off and unplug the power supply.
2. Press the Clear CMOS button. On the ASRock X399 Phantom Gaming 6 it is labelled `CLRCBTN1`; other boards use a different button or jumper.
3. Redo the boot order, and Fast Boot if desired.

## 8. Repair a half-finished install

Use this when the installer left SteamOS partitions without a working bootloader, or when `efibootmgr -v` has no SteamOS entry.

### Inspect the disk read-only

```bash
sudo ./scripts/steamos-esp-check /dev/sdX
```

The script mounts partitions 1 to 3 read-only and checks for:

| Partition | Expected files                                    |
| --------- | ------------------------------------------------- |
| 1 `esp`   | `EFI/BOOT/BOOTX64.EFI`, `EFI/steamos/steamcl.efi` |
| 2 `efi-A` | `EFI/steamos/grubx64.efi` and a `grub.cfg`        |
| 3 `efi-B` | `EFI/steamos/grubx64.efi` and a `grub.cfg`        |

The equivalent manual inspection is:

```bash
DISK=/dev/sdX  # your target from lsblk
sudo lsblk -o NAME,SIZE,FSTYPE,LABEL,PARTLABEL,PARTUUID "$DISK"
sudo mkdir -p /mnt/esp /mnt/efia /mnt/efib
sudo mount -o ro "${DISK}1" /mnt/esp
sudo mount -o ro "${DISK}2" /mnt/efia
sudo mount -o ro "${DISK}3" /mnt/efib
sudo find /mnt/esp /mnt/efia /mnt/efib -type f | sort
sudo efibootmgr -v
sudo umount /mnt/esp /mnt/efia /mnt/efib
```

### Create a missing UEFI entry

If the files are present but `efibootmgr -v` shows no SteamOS entry:

```bash
sudo efibootmgr -c -d "$DISK" -p 1 -L "SteamOS" -l '\EFI\steamos\steamcl.efi'
sudo efibootmgr -v
```

`-d` is the whole disk and `-p 1` is the EFI partition. A new entry lands first in `BootOrder`; check the `BootOrder` line and put Ubuntu back first if it moved.

### Rerun the finalize step

If the bootloader files are missing:

```bash
sudo steamos-chroot --disk "$DISK" --partset A --no-overlay -- steamos-finalize-install
```

Keep the error output. This command was assembled from documented parts rather than supplied as a Valve recipe.

## References

- [The LinkedIn article](https://www.linkedin.com/feed/update/urn:li:activity:7534403265720115200/), the story this repo accompanies
- [Valve: SteamOS Installation and Repair](https://help.steampowered.com/en/faqs/view/1EF1-670B-FF6C-4725)
- [SteamOS community wiki](https://steamos.miraheze.org), including the SATA edit
- [SteamOS partition layout](https://github.com/randombk/steamos-teardown/blob/HEAD/docs/partitions.md), randombk/steamos-teardown
- [How I forked SteamOS for my living room PC](https://www.osnews.com/story/138172/how-i-forked-steamos-for-my-living-room-pc/), iliana etaoin, via OSnews
- [louij2/steamos_custom_install](https://github.com/louij2/steamos_custom_install), an alternative installer with `--dry-run`
- [DXVK](https://github.com/doitsujin/dxvk)
- [VKD3D-Proton](https://github.com/HansKristian-Work/vkd3d-proton)
- [RADV ACO in Mesa 20.2](https://www.phoronix.com/news/Mesa-20.2-RADV-ACO-Enabled), Phoronix
- [efibootmgr(8)](https://man.archlinux.org/man/efibootmgr.8.en)

## The article

The story behind these steps, with its figures, is on [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7534403265720115200/). Comments and questions are welcome there.

## License

The scripts are [MIT](LICENSE). The checklist design is &copy; 2026 Bryan Chasko, all rights reserved.

This project is not affiliated with Valve. SteamOS, Steam and Proton are trademarks of Valve Corporation. Running SteamOS on unsupported hardware is at your own risk, and the installer erases the drive you point it at.
