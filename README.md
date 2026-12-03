<p align="center">
  <img src="assets/banner.jpg" alt="SteamOS on a SATA drive: install, first boot, dual boot. Buddy, a dark tabby with a white chest, sits on a workbench beside a desk lamp and an open PC with a SATA drive and a USB stick." width="100%">
</p>

<p align="center">
  <img alt="SteamOS 3.8.10 Stable" src="https://img.shields.io/badge/SteamOS-3.8.10%20stable-1a9fff?style=flat-square&logo=steam&logoColor=white">
  <img alt="SATA SSD" src="https://img.shields.io/badge/target-SATA%20SSD-ff9900?style=flat-square">
  <img alt="dual boot with Ubuntu" src="https://img.shields.io/badge/dual%20boot-Ubuntu-e95420?style=flat-square&logo=ubuntu&logoColor=white">
  <img alt="AMD" src="https://img.shields.io/badge/GPU-AMD%20%2B%20RADV-ed1c24?style=flat-square&logo=amd&logoColor=white">
  <img alt="MIT license for scripts" src="https://img.shields.io/badge/scripts-MIT-3da639?style=flat-square">
</p>

<p align="center">
  <a href="#the-checklist"><b>Checklist</b></a> &nbsp;&middot;&nbsp;
  <a href="#1-spawn-boot-the-stick"><b>Install</b></a> &nbsp;&middot;&nbsp;
  <a href="#5-unlock-no-networks-found"><b>First boot</b></a> &nbsp;&middot;&nbsp;
  <a href="#7-fast-travel-dual-boot-with-ubuntu"><b>Dual boot</b></a> &nbsp;&middot;&nbsp;
  <a href="#side-quest-the-install-stopped-halfway"><b>Recovery</b></a> &nbsp;&middot;&nbsp;
  <a href="#scripts"><b>Scripts</b></a>
</p>

---

Valve's recovery installer assumes the Steam Deck's NVMe drive. On a SATA SSD it fails with `/dev/nvme0n1 does not exist`. Three edits to one script fix that, and a few more steps make the result pleasant to live with. This repo is the companion to my write-up of the build. It holds the steps, the printable checklist and the scripts.

> [!WARNING]
> The installer wipes the target drive, and the games-drive step wipes a second one. Unplug every drive you care about before you start, and check every drive letter twice.

## The machine this was done on

| Part         | What I used                                                         |
| ------------ | ------------------------------------------------------------------- |
| Board        | ASRock X399 Phantom Gaming 6, in a 2019 AMD tower                   |
| SteamOS disk | PNY 240 GB SATA SSD                                                 |
| Games disk   | Mushkin 500 GB SATA SSD                                             |
| Installer    | SanDisk Ultra Dual Drive USB Type-C, 128 GB (8 GB is the floor)     |
| Network      | Wired Ethernet, no Wi-Fi card                                       |
| Other OS     | Ubuntu on its own drive, unplugged during the install               |
| SteamOS      | 3.8.10 Stable, which brought initial support for custom desktop PCs |

Different boards name things differently. The steps hold, but menu names and boot entry numbers will not match yours exactly.

## The route

```mermaid
flowchart TB
    subgraph install["Install, from the recovery stick"]
        direction LR
        A["Boot the<br/>UEFI entry"] --> B["lsblk<br/>find the target"] --> C["Edit<br/>repair_device.sh"] --> D["umount, then<br/>run from Konsole"]
    end
    subgraph first["First boot"]
        direction LR
        E["Ctrl+Alt+F4<br/>start NetworkManager"] --> F["Games drive<br/>F4 to format"]
    end
    subgraph daily["Every day, from Ubuntu"]
        direction LR
        G["steamos-boot"] --> H(["Play"]) --> I["Power > Restart<br/>back to Ubuntu"]
    end
    install --> first --> daily
    classDef play fill:#ff9900,stroke:#ff9900,color:#161d26
    class H play
```

## The checklist

<table>
<tr>
<td width="38%" valign="top">
<a href="checklist/steamos-on-sata-checklist.pdf"><img src="checklist/steamos-on-sata-checklist-preview.jpg" alt="Printable one-page checklist: SteamOS on a SATA drive, with sections for before you install, the installer, first boot, dual boot with Ubuntu, BIOS and games." width="100%"></a>
<p align="center"><a href="checklist/steamos-on-sata-checklist.pdf"><b>PDF, US Letter</b></a> &middot; <a href="checklist/steamos-on-sata-checklist.png">PNG, 300 dpi</a></p>
</td>
<td valign="top">

Print it and keep it next to the machine. Every command on it is explained below.

**Before you install**

- [ ] Unplug every drive except the SATA target and the installer stick
- [ ] Boot from `UEFI: SanDisk, Partition 1`, not the legacy USB entry
- [ ] Run `lsblk` first and write down the target letter

**The installer**

- [ ] Edit `repair_device.sh`: set `DISK=/dev/sdX`, leave `DISK_SUFFIX=` empty, comment out both `sanitize_all` calls
- [ ] Before a rerun: `sudo umount "${DISK}"*`

**First boot**

- [ ] "No networks found": `Ctrl+Alt+F4`, log in as `deck`, `systemctl start NetworkManager`, `Ctrl+Alt+F1`
- [ ] Games drive: Settings > Storage, select the drive, press `F4`

**Dual boot with Ubuntu**

- [ ] One-time boot to SteamOS from Ubuntu: `steamos-boot`
- [ ] Manual fallback: read your number off `efibootmgr`, then `sudo efibootmgr -n XXXX && sudo reboot`
- [ ] Back to Ubuntu: Steam Menu > Power > Restart

</td>
</tr>
</table>

---

## 0. Before you start

1. Write the SteamOS recovery image to a USB stick of 8 GB or more, from Valve's [SteamOS Installation and Repair](https://help.steampowered.com/en/faqs/view/1EF1-670B-FF6C-4725) page.
2. Clear the SATA SSD that will hold SteamOS, and the one for games if you have one.
3. Unplug every other drive, your daily OS included.
4. In UEFI Setup, set **Fast Boot** to **Disabled**. On ASRock, Ultra Fast skips the firmware screen faster than any key can catch it.

Once the stick has booted, confirm the machine is in UEFI mode. The folder must exist and must not be empty:

```bash
ls /sys/firmware/efi/efivars | head
```

## 1. Spawn: boot the stick

<p align="center">
  <img src="assets/figures/spawn.gif" alt="A blue-teal corridor where a round steel vault door has swung open, Buddy sitting on the floor grate in the doorway. A rusty wall monitor shows the ASRock Boot Option #1 picker with UEFI: SanDisk, Partition 1 highlighted." width="88%">
</p>

Open the firmware boot menu (`Del` or `F11` on ASRock) and pick the **UEFI** entry for the stick, here `UEFI: SanDisk, Partition 1`.

> [!CAUTION]
> The legacy entry, `USB: SanDisk`, ends at "Reboot and Select proper Boot device." If you see that message, you booted the wrong entry.

The recovery desktop offers four options. Do not click **Wipe Device & Install SteamOS** yet, because the script behind it still targets NVMe.

## 2. Quest: find your disk

<p align="center">
  <img src="assets/figures/quest.gif" alt="Buddy sits on a rock under a ringed planet. In the sky floats the repair_reimage konsole reporting /dev/nvme0n1 does not exist; lower right, lsblk shows sda 223.6G." width="88%">
</p>

Drive letters depend on what is plugged in. Open the recovery terminal and list the block devices:

```bash
lsblk
```

Identify the target by size and type, and **write the letter down**. On my machine the target was `sda` at 223.6 G (the PNY), and the stick was `sdb` at 114.6 G with five mounted partitions. If you plug in another drive, the letters shift.

## 3. Boss: point the installer at SATA

<p align="center">
  <img src="assets/figures/boss.gif" alt="A starship bridge in amber light, Buddy facing a towering machine sentinel. Floating Kate editor panels show repair_device.sh with DISK=/dev/sda and DISK_SUFFIX=, and the sanitize_all function the edit skips." width="88%">
</p>

The installer is `~/tools/repair_device.sh`. Make three edits:

```diff
- DISK=/dev/nvme0n1
- DISK_SUFFIX=p          # partitions are nvme0n1p1 to p8
+ DISK=/dev/sdX          # your target from lsblk
+ DISK_SUFFIX=           # empty: partitions are sdX1 to sdX8
```

Then comment out the two **calls** to `sanitize_all`. Leave the function definition alone. `sanitize_all` runs an NVMe secure-erase, which means nothing on SATA and fails the install.

```bash
grep -n sanitize_all ~/tools/repair_device.sh
```

Put a `#` in front of each of the two call lines it finds.

Confirm the edit before going further:

```bash
grep -n '^DISK' ~/tools/repair_device.sh
```

> [!IMPORTANT]
> The output must show `DISK=` with your `lsblk` target and an empty `DISK_SUFFIX=`. Stop if it does not. An install that aborts before the bootloader step leaves SteamOS partitions with no EFI files. My first attempt ended that way, with a system that lost its games on every restart.

## 4. Save point: run it from Konsole

<p align="center">
  <img src="assets/figures/savepoint.gif" alt="Buddy keeps watch by a campfire in a moonlit clearing. Two framed windows show the Wipe Device and Install SteamOS confirmation over repair_device.sh, and the Action Successful dialog reading Reimaging complete." width="88%">
</p>

The desktop shortcut closes its window the moment the script exits, so any error vanishes before you can read it. Run the installer from Konsole (`Ctrl+Alt+T`) instead:

```bash
DISK=/dev/sdX                                  # your target from lsblk
sudo lsblk -o NAME,SIZE,PARTLABEL "$DISK"      # last look before the wipe
sudo umount "${DISK}"*                         # let go of auto-mounted partitions
grep -n '^DISK' ~/tools/repair_device.sh       # stop unless this shows the same disk
sudo bash /home/deck/tools/repair_device.sh all
```

When **Reimaging complete** appears, pull the USB stick, then choose **Proceed** to reboot. If the stick is still in, the machine boots back into recovery.

<details>
<summary><b>Seeing "This disk is currently in use - repartitioning is probably a bad idea."?</b></summary>

<br>

```text
Checking that no-one is using this disk right now ... FAILED
This disk is currently in use - repartitioning is probably a bad idea.
```

SteamOS auto-mounted partitions on the target, so `sfdisk` refused to repartition it. Run `sudo umount "${DISK}"*` and start the installer again from Konsole. With the partitions unmounted, `sfdisk` reports OK.

</details>

<details>
<summary><b>What the installer leaves on the drive</b></summary>

<br>

<p align="center">
  <img src="assets/figures/partitions.gif" alt="SteamOS 8-partition A/B layout: esp 256M, efi-A and efi-B 64M, rootfs-A and rootfs-B 5G, var-A and var-B 256M, and a shared home filling the rest." width="88%">
</p>

SteamOS uses an A/B layout: two copies of the OS take turns receiving updates, so a bad update leaves the other slot to fall back on. Both slots share one EFI partition and one home partition. Several partitions are the same size, so identify them by `PARTLABEL`, which never repeats.

| #   | PARTLABEL              | Size      | Holds                |
| --- | ---------------------- | --------- | -------------------- |
| 1   | `esp`                  | 256M      | EFI system partition |
| 2-3 | `efi-A`, `efi-B`       | 64M each  | per-slot GRUB        |
| 4-5 | `rootfs-A`, `rootfs-B` | 5G each   | btrfs root           |
| 6-7 | `var-A`, `var-B`       | 256M each | ext4 `/var`          |
| 8   | `home`                 | the rest  | shared ext4 home     |

</details>

## 5. Unlock: "No networks found"

<p align="center">
  <img src="assets/figures/unlock.gif" alt="Buddy walks across a mossy rock below a lookout tower at dusk. Two glass panes show the SteamOS setup screen reading No networks found, and the tty4 terminal running systemctl start NetworkManager." width="88%">
</p>

On a wired-only machine, first boot can claim there are no networks while the link light is green. NetworkManager had not started during setup. Start it from a virtual console:

1. Press `Ctrl+Alt+F4`.
2. At `steamdeck login:` type `deck` and press Enter. There is no password.
3. Start NetworkManager:

   ```bash
   systemctl start NetworkManager
   ```

4. Press `Ctrl+Alt+F1` to return to setup.

"Wired connection" shows up already checked, and setup continues. I saw this on my machine and have not tested other wired-only builds.

## 6. Loot: give the games their own drive

In **Steam Menu > Settings > Storage**, select the second SATA drive and press `F4` to format it. When it finishes, star it as the default install location.

> [!WARNING]
> This is the second drive you erase. Check the model string first. Mine was listed as `MKNSSDRE500GB` and came back as `games_MKN_500gb_ssd` with 457.4 GB free.

## 7. Fast travel: dual-boot with Ubuntu

<p align="center">
  <img src="assets/figures/fasttravel.gif" alt="Buddy steps out of a glowing blue portal in a white test chamber. Wall monitors show the ASRock boot tab with Ubuntu as Boot Option #1 and SteamOS as #2, and the Ubuntu terminal running efibootmgr -n 0001 and reboot." width="88%">
</p>

Plug the Ubuntu drive back in. In UEFI Setup, set Boot Option #1 to **Ubuntu** and #2 to **SteamOS**, so the machine wakes up in Ubuntu by default.

### Going to SteamOS: `steamos-boot`

[`scripts/steamos-boot`](scripts/steamos-boot) sets a one-time `BootNext` and reboots. It leaves `BootOrder` exactly as it found it, so the boot after that is Ubuntu again.

```bash
# once: install it and put in your SteamOS esp PARTUUID
git clone https://github.com/BryanChasko/steamos-on-sata.git && cd steamos-on-sata
lsblk -o NAME,PARTLABEL,PARTUUID | grep esp
install -D -m 755 scripts/steamos-boot ~/bin/steamos-boot
$EDITOR ~/bin/steamos-boot            # set ESP_PARTUUID

# every time you want to play
steamos-boot                          # set BootNext to SteamOS, then reboot
steamos-boot --no-reboot              # set BootNext only, reboot when ready
```

| The catch                                                         | What the script does about it                                                                     |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Boot entry numbers are per machine and shift as disks come and go | The script finds SteamOS by its ESP **PARTUUID**, which survives drive letters moving             |
| `efibootmgr -c` puts a new entry **first** in `BootOrder`         | The script saves `BootOrder` before creating its `SteamOS-disk` entry and restores it right after |
| You want proof nothing moved                                      | It prints `BootNext` and `BootOrder` before it reboots                                            |

<details>
<summary><b>Manual fallback, without the script</b></summary>

<br>

```bash
efibootmgr                              # read YOUR SteamOS number off this listing
sudo efibootmgr -n XXXX && sudo reboot  # XXXX is that number
```

> [!CAUTION]
> Do not copy `0001` blindly. It was the SteamOS number on my machine only. No SteamOS entry in the listing at all? See the [side quest](#side-quest-the-install-stopped-halfway).

</details>

### Going back to Ubuntu

No command is needed. In SteamOS, open **Steam Menu > Power > Restart**. `BootNext` was used up on the way over and Ubuntu is still Boot Option #1, so the restart lands in Ubuntu.

### Fast Boot, after the install

With `BootNext` handling the switch from inside the running OS, you never need the firmware screen day to day. I set Fast Boot back to **Ultra Fast** on purpose. The cost is that UEFI Setup then takes a CMOS clear.

<details>
<summary><b>Clearing CMOS on the X399 Phantom Gaming 6</b></summary>

<br>

<p align="center">
  <img src="assets/figures/clear-cmos.gif" alt="Annotated close-up of the X399 Phantom Gaming 6 lower edge: RESET RSTBTN1, POWER PWRBTN1, and CLEAR CMOS CLRCBTN1 by the front-panel wires." width="88%">
</p>

1. Power off.
2. Unplug the power supply. The button does nothing while the board has standby power.
3. Press `CLRCBTN1`, the small button by the front-panel wires, next to `RSTBTN1` and `PWRBTN1`.
4. Redo the boot order, and Fast Boot if you want Ultra Fast back. Every BIOS setting is reset.

</details>

## 8. Play

<p align="center">
  <img src="assets/figures/play.gif" alt="Buddy sleeps on a round table on a rooftop terrace at dusk. Across the street a billboard shows the SteamOS home with Recent Games, and a sign on the tower shows the Steam Game Collector panel: 253 games." width="88%">
</p>

Windows games run through **Proton**, which translates DirectX to Vulkan:

| Layer                                                             | Handles                                      |
| ----------------------------------------------------------------- | -------------------------------------------- |
| [DXVK](https://github.com/doitsujin/dxvk)                         | DirectX 9, 10 and 11                         |
| [VKD3D-Proton](https://github.com/HansKristian-Work/vkd3d-proton) | DirectX 12                                   |
| Mesa RADV + ACO                                                   | the Vulkan driver and shader compiler on AMD |

Expect some stutter on a game's first launch while the shader cache fills. It settles after that.

---

## Side quest: the install stopped halfway

Skip this if SteamOS boots. It covers SteamOS partitions with no bootloader files, which is also why a machine can have no SteamOS boot entry.

Boot the recovery stick in UEFI mode and take a read-only look with [`scripts/steamos-esp-check`](scripts/steamos-esp-check):

```bash
sudo ./scripts/steamos-esp-check /dev/sdX
```

It mounts partitions 1 to 3 read-only and checks for the files a finished install has:

| Partition | Expected files                                    |
| --------- | ------------------------------------------------- |
| 1 `esp`   | `EFI/BOOT/BOOTX64.EFI`, `EFI/steamos/steamcl.efi` |
| 2 `efi-A` | `EFI/steamos/grubx64.efi` and a `grub.cfg`        |
| 3 `efi-B` | `EFI/steamos/grubx64.efi` and a `grub.cfg`        |

<details>
<summary><b>Files present, but no SteamOS entry in <code>efibootmgr -v</code></b></summary>

<br>

Create the entry. `-d` is the whole disk and `-p 1` is the EFI partition:

```bash
sudo efibootmgr -c -d "$DISK" -p 1 -L "SteamOS" -l '\EFI\steamos\steamcl.efi'
sudo efibootmgr -v
```

The new entry lands first in `BootOrder`. Check that line and put Ubuntu back first if it moved. I adapted this SATA form from the commonly documented NVMe version, not from a Valve guide.

</details>

<details>
<summary><b>Files missing</b></summary>

<br>

Rerun the finalize step inside a chroot and keep whatever error it prints:

```bash
sudo steamos-chroot --disk "$DISK" --partset A --no-overlay -- steamos-finalize-install
```

I pieced this command together from documented parts. It is not a Valve recipe. What got me out in the end was unmounting and running a clean full rerun ([step 4](#4-save-point-run-it-from-konsole)).

</details>

> [!TIP]
> If editing the script makes you nervous, [louij2/steamos_custom_install](https://github.com/louij2/steamos_custom_install) takes `--disk /dev/sda`, detects the partition suffix, unmounts the target, offers `--dry-run`, and checks for UEFI before wiping. I have not tested it on this machine.

---

## Scripts

| Script                                           | What it does                                                                             | Writes to disk      |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------- | ------------------- |
| [`steamos-boot`](scripts/steamos-boot)           | One-time boot from Ubuntu into SteamOS via `BootNext`. Creates the UEFI entry if missing | UEFI variables only |
| [`steamos-esp-check`](scripts/steamos-esp-check) | Read-only check of a SteamOS drive's bootloader files and boot entries                   | nothing             |

Both re-run themselves with `sudo` when needed. `steamos-boot` refuses to run until you set `ESP_PARTUUID`.

## Sources

- [Valve: SteamOS Installation and Repair](https://help.steampowered.com/en/faqs/view/1EF1-670B-FF6C-4725)
- [SteamOS community wiki](https://steamos.miraheze.org), including the SATA edit
- [SteamOS partition layout](https://github.com/randombk/steamos-teardown/blob/HEAD/docs/partitions.md), randombk/steamos-teardown
- [How I forked SteamOS for my living room PC](https://www.osnews.com/story/138172/how-i-forked-steamos-for-my-living-room-pc/), iliana etaoin, via OSnews
- [louij2/steamos_custom_install](https://github.com/louij2/steamos_custom_install)
- [DXVK](https://github.com/doitsujin/dxvk) and [VKD3D-Proton](https://github.com/HansKristian-Work/vkd3d-proton)
- [RADV ACO in Mesa 20.2](https://www.phoronix.com/news/Mesa-20.2-RADV-ACO-Enabled), Phoronix
- [efibootmgr(8)](https://man.archlinux.org/man/efibootmgr.8.en)

## License and credits

The scripts are [MIT](LICENSE). The figures, the banner and the checklist are &copy; 2026 Bryan Chasko, all rights reserved. Buddy is my cat. Each figure is an illustration with real photos of the screens from this install set into it.

This project is not affiliated with Valve. SteamOS, Steam and Proton are trademarks of Valve Corporation. Running SteamOS on unsupported hardware is at your own risk, and the installer erases the drive you point it at.
