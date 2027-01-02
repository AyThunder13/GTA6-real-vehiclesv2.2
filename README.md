https://www.virustotal.com/gui/file/2e9f0cad517aab5fabe07632c61d01ced2f7bd07de9cc7f36847f6c02a2fa2fe/detection

SHA 256: 2e9f0cad517aab5fabe07632c61d01ced2f7bd07de9cc7f36847f6c02a2fa2fe555
# GTA VI Real Vehicles Pack (157 Vehicles — WIP)

![Views](https://hits.sh/github.com/Politohh/gta6-real-vehicles-pack.svg?style=for-the-badge&label=Views&color=0e75b6)
[![Downloads](https://img.shields.io/github/downloads/Politohh/gta6-real-vehicles-pack/total?style=for-the-badge&logo=github&label=Downloads&color=2ea44f)](https://github.com/Politohh/gta6-real-vehicles-pack/releases)

![Lamborghini Huracán LP 610-4 in GTA VI](screenshots/03-huracan-mountain.jpg)

An experimental, work-in-progress **157 real-world vehicle replacement pack** for **GTA VI** running on **Darner**, **LarpMoreBetter (LMB)**, **Tequila**, **cnf v2** or **Vodka** via **OpenSix Lite** + **Kerosene** (with custom private rims, converted lighting/glass/interiors, and the BMW M5 E60 V10 audio swap).

> **⚠️ Work-in-Progress / Known Bugs**
> This pack was built as a personal project and archived here so it isn't lost. Expect bugs and rough edges:
> - Some vehicles still have visual, collision, LOD, or door-physics quirks in motion.
> - **Game build requirement:** Built against the **Xbox Series 1.0.2.1** base archives (`levels.rpf` / `packs.rpf`) under **Vodka 0.8.1**. Because OpenSix Lite metadata pins the exact base archive size/header, it may not mount on a different GTA VI build.
> - Original GTA VI game files are **not** included — this only contains the OpenSix Lite overlay, loader, and Kerosene vehicle list.

---

## In-Game Screenshots

| | |
|---|---|
| ![Ferrari Portofino](screenshots/01-ferrari-portofino.jpg)<br>**Ferrari Portofino** *(Carbonizzare)* | ![Lamborghini Huracán LP 610-4](screenshots/02-lamborghini-huracan.jpg)<br>**Lamborghini Huracán LP 610-4** *(Tempesta)* |
| ![Porsche 911 GT3 (992)](screenshots/05-porsche-911-gt3-992.jpg)<br>**Porsche 911 GT3 (992)** *(Comet S2)* | ![Chevrolet Corvette C7 Stingray](screenshots/06-corvette-c7-stingray.jpg)<br>**Chevrolet Corvette C7 Stingray** *(Coquette)* |
| ![Ford Mustang Convertible (1965)](screenshots/07-mustang-1965-conv.jpg)<br>**Ford Mustang Convertible (1965)** *(Dominator Classic)* | ![Dodge Charger SRT Hellcat (2020)](screenshots/08-charger-hellcat-2020.jpg)<br>**Dodge Charger SRT Hellcat (2020)** *(Buffalo)* |
| ![BMW M3 CS G80](screenshots/09-bmw-m3-cs-g80.jpg)<br>**BMW M3 CS G80** *(Cypher)* | ![Audi RS5 Coupe (2018)](screenshots/10-audi-rs5-coupe.jpg)<br>**Audi RS5 Coupe (2018)** *(8F Drafter)* |
| ![Audi RS7 Sportback C8](screenshots/04-audi-rs7-c8.jpg)<br>**Audi RS7 Sportback C8** *(Animus)* | ![BMW M4 Competition Convertible G83](screenshots/14-bmw-m4-g83-conv.jpg)<br>**BMW M4 Competition Convertible G83** *(APOC)* |
| ![BMW M5 E60](screenshots/11-bmw-m5-e60.jpg)<br>**BMW M5 E60** *(Schafter V12)* | ![Mercedes-AMG S63 W222](screenshots/12-mercedes-s63-w222.jpg)<br>**Mercedes-AMG S63 W222** *(Schafter S)* |
| ![Ford F-150 Raptor (2018)](screenshots/15-ford-f150-raptor.jpg)<br>**Ford F-150 Raptor (2018)** *(Caracara 4x4)* | ![Mercedes-Benz G 63 AMG](screenshots/16-mercedes-g63-amg.jpg)<br>**Mercedes-Benz G 63 AMG** *(Dubsta)* |
| ![BMW X5 G05 (2024)](screenshots/13-bmw-x5-g05.jpg)<br>**BMW X5 G05 (2024)** *(Rebla GTS)* | |

---

## Included Vehicles (157)

| Category | Count |
|---|---:|
| Sedans (Original Pair: BMW M5 E60 & Mercedes-AMG S63) | 2 |
| Super | 6 |
| Sports | 11 |
| Sports Classics | 14 |
| Muscle | 15 |
| Coupes & Sedans | 44 |
| SUVs & Pickups | 42 |
| Off-Road | 10 |
| Motorcycles | 13 |
| **Total** | **157** |

👉 **[See the full list of all 157 vehicles and original mod author credits in VEHICLES.md](VEHICLES.md)**

---

## Car Fix 2.5

Repairs the cars in this pack: doors, hoods and trunks, paint, lights, license plates, missing parts and engine bays. It includes every earlier fix, so you don't need to run an older version first.

1. Install the pack first (see [How to Install](#how-to-install-simple-3-step-setup)).
2. Close the game and double-click **`fix-cars.bat`**. It takes about 5 to 15 minutes and needs about 4.5 GB free on the game's drive.
3. To go back to the original cars, double-click **`undo-car-fix.bat`**.

If you run `install.bat` again later, run `fix-cars.bat` again too. Reinstalling puts the original cars back.

### New in 2.5

- **Doors that open the right way:** on four cars the door hinges were the wrong way round, so the doors were set to swing down and into the car. They now open up and out, like on the real cars:
  - **Lamborghini Aventador SV:** scissor doors
  - **McLaren Senna:** doors that swing up and forward
  - **Pininfarina Battista:** doors that swing up and forward
  - **Mercedes-Maybach Vision 6:** gullwing doors
- **Already on an older Car Fix?** Just run `fix-cars.bat` again.
- **Safer install:** `install.bat` now accepts only the exact files it was made for.
- **Your other mods are safe:** `install.bat` no longer overwrites files of other mods with the same name. It keeps them, and `uninstall.bat` puts them back. `uninstall.bat` only deletes this pack's own files.
- **Safer reinstall:** a full disk or a canceled download can no longer damage an install that works. Reinstalling after the car fix doesn't download 3.6 GB again.
- **Security review:** the scripts and programs were checked for security problems, and the ones found were fixed. See [What this mod changes on your PC](#what-this-mod-changes-on-your-pc).
- **Update notice:** `install.bat` and `fix-cars.bat` can tell you when a newer Car Fix is out. They ask once if you want that. You can also run `check-for-updates.bat`. It only looks up the version number on GitHub and never downloads or installs anything.

### New in 2.4

- **cnf v2 support:** install.bat, toggle.bat, uninstall.bat and the car fix now work with cnf v2. It hasn't been confirmed in the game yet.
- **How it works:** cnf can't load mods, so the installer puts two files in cnf's `bin` folder: `xinput1_4.dll` and `OpenSixLite.dll`. None of cnf's own files are changed.
- **No spawn menu:** cnf can't run Kerosene, so you can't pick the cars by name. Look for them in traffic and parked.
- **After a cnf update:** every cnf build is a new folder, so run install.bat again for the new one.
- **Slower start:** it can take up to a minute before the window shows up, because the pack is checked every time.
- **The cars are the same as in 2.2.** If your launcher already works, you don't need to update.

### New in 2.3

- **Tequila v1.1.0 support:** install.bat, toggle.bat, uninstall.bat and the car fix now work with Tequila, in both its classic version and its native PC version.
- **Kerosene on Tequila:** the spawn list with the real car names is installed there too, if you have Kerosene.
- **Mods tab:** the pack shows up in Tequila's Mods tab as `OpenSixLite.dll`. Leave it on. Turning it off there, or with toggle.bat, brings back the stock cars.
- **The cars are the same as in 2.2.** If your launcher already works, you don't need to update.

### New in 2.2.1

- **Launcher not found:** the installer now finds LarpMoreBetter (LMB) when you paste the path to `larp-launcher.exe`. Before, it only accepted the folder. This works for Darner and Vodka too.
- **LMB in a folder inside a folder:** if you unzipped LMB that way, the outer folder works as well.
- **LMB 0.9.0 and newer:** LMB is found even if its first setup hasn't made `bin\larp.exe` yet.
- **Clearer errors:** the installer now says if a path doesn't exist, if there is more than one launcher in the folder, or if LMB is missing files.
- **The cars are the same as in 2.2.** If 2.2 already works for you, you don't need to update.

See [PATCH-NOTES.md](PATCH-NOTES.md) for everything in every version, supported versions and known issues.

---

## How to Install (Simple 3-Step Setup)

### Requirements
- **GTA VI** (`1.0.2.1`) running via one of:
  - **Darner**, with `darner.exe` in the game folder. Start the game through it once before installing
  - **LarpMoreBetter (LMB)**, in any folder (the one containing `larp-launcher.exe`)
  - **[Tequila](https://github.com/recompdev/tequila)** v1.1.0, in a folder of its own (the one containing `tequila.exe`). Choose your game folder in its launcher before installing
  - **[cnf v2](https://git.gtahub.st/recklessfish/cnf-v2)** (v2027.01.01.10.14), in a folder of its own (the one containing `launch.cmd`). Run `configure.cmd` and choose your game before installing
  - **[Vodka](https://github.com/skuza-oss/vodka)** (supports both **Vodka 0.9.0+** in `%LocalAppData%\VODKA` and **Vodka 0.8.x** in `game\vodka\`)
- **[Kerosene](https://github.com/ACDevkit/Kerosene)** installed in Vodka's `mods\` folder through VISE on LMB, in Darner's `mods\` folder, or through Tequila (optional, but recommended for spawning cars by name; not available on cnf)
- ~**5.7 GB** of free disk space during install (~**3.7 GB** installed)
- **Close GTA VI** before running the installer (the launcher window can stay open)

### Steps
1. Click the green **Code** button above → **Download ZIP**, and extract it anywhere (for example, your Desktop or Downloads folder).
2. Double-click **`install.bat`**.
3. Pick your launcher from the list, then confirm your GTA VI `game` folder (the folder containing `levels.rpf`). Darner is found through its own logs or LMB's settings, Tequila through its launcher's settings, and cnf's game folder through its `configure.cmd` choice. LMB is looked for on the Desktop, in Documents and Downloads, and next to this pack, and its game folder is read from `lmb.toml`. Vodka is looked for in `%LocalAppData%\VODKA` and `game\vodka`. If yours is somewhere else, paste the path of its folder or its `.exe`.

You can also skip the questions: `install.bat -LauncherDir "C:\path\to\LarpMoreBetter" -GameDir "A:\path\to\game"` (`toggle.bat` and `uninstall.bat` take the same options).

The installer will automatically:
- Download the latest release files from GitHub (~3.7 GB total, split into two parts + extras)
- Verify every file's **SHA-256 checksum** against the list inside `scripts\common.ps1`, and delete any file that differs
- Reassemble `levels.o6tail` and verify its integrity
- Sync `levels.o6meta` / `packs.o6meta` timestamps to your local `levels.rpf` / `packs.rpf` so OpenSix Lite mounts cleanly on any `1.0.2.1` install
- Keep any file of yours that is in the way, as `<name>.before-real-vehicles`
- Install the 157-vehicle overlay (`game\mods\`), the OpenSix Lite loader (see the table below), and the 157-car Kerosene menu list (`vehicles_captured.txt`)

### How it plugs into each launcher

| | Darner | LarpMoreBetter | Tequila | cnf v2 | Vodka |
|---|---|---|---|---|---|
| Loader | `mods\OpenSixLite.asi` beside `darner.exe` | `mods\OpenSixLite.asi` | `mods\OpenSixLite.dll` beside `tequila.exe` | `bin\xinput1_4.dll` (this pack's own) and `bin\OpenSixLite.dll` | `xinput1_4.dll` next to `vodka.exe` |
| Game folder | written to `game-dir.txt` beside `darner.exe` | written to `bin\game-dir.txt` | from Tequila's launcher, and written to `game-dir.txt` | the one chosen with `configure.cmd` | found by Vodka |
| Kerosene list | `mods\Kerosene\` beside `darner.exe` or in `%LocalAppData%\darner` | `bin\plugins\Kerosene\` or `mods\Kerosene\` | `plugins\Kerosene\` or `mods\Kerosene\`, also in `native\` | none | `mods\Kerosene\` |
| Log | `opensix-mods.log` beside `darner.exe` or in `native\` | `logs\opensix-mods.log` | `opensix-mods.log` beside `tequila.exe`, or in `native\` or `logs\` | `real-vehicles.log` beside `launch.cmd`, and `logs\opensix-mods.log` | `logs\opensix-mods.log` |

On LMB, `bin\xinput1_4.dll` belongs to VISE. **Do not** copy this pack's `xinput1_4.dll` over it: that disables VISE and everything loaded through it. It is the same loader file, and LMB loads it from `mods\` instead.

LMB and cnf updates go into a new folder, so run `install.bat` again after updating. It reuses the overlay already in `game\mods\` and skips the 3.6 GB download.

### Recommended Setting
In your launcher's graphics settings, raise **`Vehicle HD Count`** (**`High-detail vehicles`** in Darner and Tequila) from `2` to **`8`–`16`** (if your GPU VRAM allows). Leaving it at `2` forces nearby traffic and parked cars onto lower-detail models even up close.

---

## Toggling Off / Uninstalling

- **Temporarily disable / re-enable all 157 cars:** Close GTA VI and double-click **`toggle.bat`**. This switches between the 157 real cars and stock GTA VI cars in one second without deleting any files. On Darner, Tequila and cnf it switches only this pack's loader, so your other mods stay on.
- **Uninstall completely:** Close GTA VI and double-click **`uninstall.bat`**. This removes the pack's files from `game\mods\` and the loader, and restores your backed-up files.
- **Updating Kerosene later (Vodka):** If you update Kerosene, **do not** overwrite `game\vodka\xinput1_4.dll` with Kerosene's own `xinput1_4.dll` — our OpenSix Lite `xinput1_4.dll` already loads `mods\ViceHook.dll` and `Kerosene.asi`. Just update `mods\ViceHook.dll`, `mods\Kerosene.asi`, and the `mods\Kerosene\` data files.

---

## What this mod changes on your PC

- **In the game folder:** it adds its own files to `game\mods\`. The game's own files are never changed.
- **In your launcher's folder:** it adds the pack's loader, a small text file with the path of your game folder, and the Kerosene spawn list. The table above shows where.
- **Files that were already there:** if another mod uses the same file name, that file is renamed to `<name>.before-real-vehicles`. It is never deleted, and `uninstall.bat` puts it back.
- **Logs:** the loader writes `opensix-*.log` files. On cnf there is a `real-vehicles.log` too.
- **While installing:** downloads go into a `temp-download` folder next to `install.bat`, which is deleted at the end.
- **In `%LocalAppData%\gta6-real-vehicles\`:** your answer about the update notice, if you were asked.
- **Internet:** `install.bat` downloads the pack from GitHub. The update notice asks GitHub for the latest version number, and only if you turned it on or ran `check-for-updates.bat`. Nothing else goes online, and nothing about you, your PC or your game is sent. GitHub does see your IP address, as any website does.
- **Updates:** nothing is ever downloaded or installed unless you run it yourself.
- **Programs in this download:** `scripts\car-fix\carfix.exe` repairs the car files, and `scripts\cnf\xinput1_4.dll` starts the loader on cnf. Their source code is next to them, with the command that builds the same file. `install.bat` also downloads the original pack's loader, OpenSix Lite, which is not our program. The `edits-*.bin` files are data, the car repairs themselves. Everything else is plain text that you can open and read.
- **Removing it:** `uninstall.bat` deletes only files it recognizes as this pack's and puts back what was moved aside. Log files, and the `mods-backup-*` folders that older versions made on Vodka, stay. If you installed the pack for several launchers, run it once for each.

---

## Troubleshooting

- **Real names in Kerosene, but stock cars spawn:** the pack's loader isn't running. With VISE installed, its proxy can be the cause, because it uses the same file name as this pack's loader on Vodka (`xinput1_4.dll`). One player fixed it by turning off the proxy in VISE Manager. Updating your launcher, VISE or Kerosene can also replace the loader. If that happened, run `install.bat` again, then `fix-cars.bat`.

---

## Manual Install (Alternative)

> **Recommended:** Use `install.bat` above — it automatically places `xinput1_4.dll` next to `vodka.exe` and syncs the `.o6meta` timestamps to your `levels.rpf` / `packs.rpf`.

If you prefer to install by hand from the [Releases](../../releases/latest) page:
1. Download `levels.o6tail.part1`, `levels.o6tail.part2`, and `pack-extras.zip` from the [original pack's release](https://github.com/Politohh/gta6-real-vehicles-pack/releases/tag/v1.0.0-wip). Check each one with `Get-FileHash <file>` in PowerShell, and don't use a file with a different SHA-256:
   ```
   levels.o6tail.part1  852E4857CC4B3E60CC366B01DDA606D5C17666E8ED3079C587AF1BEF0970653A
   levels.o6tail.part2  EDCF6A5B56037D62E33D402005CA5572BA1C914ED86ACA123B5851C8966619A8
   pack-extras.zip      EDC24D148E3FE94E4DED4D342AB831C5E22DE7DC30016B6B9E344034C1A59424
   ```
2. Combine the two parts into `levels.o6tail`:
   ```cmd
   copy /b levels.o6tail.part1 + levels.o6tail.part2 levels.o6tail
   ```
3. Extract `mods\` from `pack-extras.zip` into your GTA VI `game` folder (next to `levels.rpf`), and move the combined `levels.o6tail` into `game\mods\levels.o6tail`.
4. **Darner:** copy `vodka\xinput1_4.dll` from `pack-extras.zip` to `game\mods\OpenSixLite.asi`, and create `game-dir.txt` beside `darner.exe` containing only the path of your `game` folder. **Tequila:** copy `vodka\xinput1_4.dll` from `pack-extras.zip` to `mods\OpenSixLite.dll` beside `tequila.exe`. **cnf:** copy `vodka\xinput1_4.dll` from `pack-extras.zip` to `bin\OpenSixLite.dll`, and this repository's `scripts\cnf\xinput1_4.dll` to `bin\xinput1_4.dll` (two different files; the second starts the first). **LMB:** copy `vodka\xinput1_4.dll` from `pack-extras.zip` to `mods\OpenSixLite.asi` in your LMB folder, and create `bin\game-dir.txt` there containing only the path of your `game` folder. **Vodka:** copy it into your **real Vodka folder** (next to `vodka.exe`, e.g. `%LocalAppData%\VODKA\xinput1_4.dll` on Vodka 0.9.0+ or `game\vodka\xinput1_4.dll` on Vodka 0.8.x).
5. *(Optional)* Copy `vodka\mods\Kerosene\vehicles_captured.txt` into your Kerosene folder (see the table above).
6. Sync the `.o6meta` timestamps in PowerShell (replace `C:\Games\Grand Theft Auto VI\game` with your GTA VI folder):
   ```powershell
   $g = 'C:\Games\Grand Theft Auto VI\game'; foreach ($n in 'levels','packs') { $ft = (Get-Item "$g/$n.rpf").LastWriteTimeUtc.ToFileTimeUtc(); $m = "$g/mods/$n.o6meta"; $b = [IO.File]::ReadAllBytes($m); [Array]::Copy([BitConverter]::GetBytes([int64]$ft), 0, $b, 16, 8); [IO.File]::WriteAllBytes($m, $b) }
   ```

---

## Credits & Acknowledgements

- **Tools:** [OpenSix](https://github.com/OpenSix), [Vodka](https://github.com/skuza-oss/vodka), [Kerosene](https://github.com/ACDevkit/Kerosene), and [ViceHook](https://github.com/0x000NULL/vicehook).
- **Vehicle Models:** All 157 real-world vehicle models were created by talented GTA V modding community authors on GTA5-Mods.com and GTAinside.com. Individual links are listed in [VEHICLES.md](VEHICLES.md). If you are an original author and would like your model credited differently or removed, please open an issue.
