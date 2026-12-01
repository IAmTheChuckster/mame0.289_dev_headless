# MAME Headless Test Environment — Project Template

> **Purpose**: Document the structure, setup, and workflow of this MAME 0.289 headless test environment so it can be replicated for new projects.

---

## Project Overview

**What this is**: A minimal, per-driver MAME 0.289 build system for scripted, headless arcade game testing in WSL Ubuntu. Each driver compiles to a standalone binary (~40-50 MB) with only the source files it needs.

**Use case**: Private testing with your own ROM dumps — no ROM data included. Designed for automation: boot tests, scripted inputs, state save/load, RAM dumps, watchpoint debugging.

---

## Supported Drivers (Binaries in `bin/`)

| Binary | Driver | Source Files | Key Games |
|--------|--------|--------------|-----------|
| `cv1k` | CV1000 (Cave SH-3) | `cave/cv1k.cpp` + blit variants | Mushi, Deathsmiles, Pink Sweets, Akatana, Matsuri 1.5 |
| `cave` | 68000 Cave | `atlus/cave.cpp`, `cave_v.cpp`, `sprite013.cpp` | Dangun Feveron, Feversos |
| `batsugun` | Toaplan Batsugun | `toaplan/batsugun.cpp`, `gp9001.cpp`, `toaplan_coincounter.cpp` | Batsugun, Batsugun Special |
| `cps2` | Capcom CPS2 | `capcom/cps2.cpp`, `cps2comm.cpp`, `cps2crypt.cpp`, `cps1.cpp`, `cps1_v.cpp`, `kabuki.cpp` | Mars Matrix, CPS1 games |
| `psikyo` | Psikyo SH-2 | `psikyo/psikyosh.cpp`, `psikyosh_v.cpp`, `psikyo.cpp`, `psikyo_v.cpp` | **Dragon Blaze**, Strikers 1945 II/III, Gunbird 2, TGM2 |
| `pgm` | IGS PGM | `igs/pgm.cpp`, `igs/pgm2.cpp`, `igs/pgm3.cpp`, `igs/pgmcrypt.cpp`, `igs/pgmprot_*.cpp`, `igs/igs02*.cpp`, `igs/igs_*.cpp` | **DoDonPachi III (ddp3)**, DaiOuJou, PGM2, PGM3 games |

> **Adding a driver**: Edit `scripts/build_mame.sh` — add to `DRIVERS` list and add a `case` entry with `SOURCES=` pointing to the driver's `.cpp` files in MAME source.

---

## Folder Structure

```
mame0.289_dev_headless/
├── bin/                    # Compiled driver binaries (cv1k, cave, batsugun, cps2, psikyo, pgm)
│   └── apt_packages.txt    # Runtime deps for Ubuntu
├── roms/                   # Your ROM zips/7z go here (gitignored)
│   ├── dragnblz.zip
│   ├── mmatrix.zip
│   └── ...
├── scripts/                # Automation scripts
│   ├── build_mame.sh       # Build one or all drivers
│   ├── boot_test.sh        # Quick boot + screenshots
│   ├── run.sh              # Scripted inputs, save/load, RAM dumps
│   └── debug_trace.sh      # Watchpoint debugging
├── lua/                    # Lua harness
│   └── harness.lua         # MAME Lua script for frame control
├── work/                   # Runtime output (gitignored)
│   ├── snap/<game>/        # PNG screenshots
│   ├── state/              # Save states
│   ├── dump.bin            # RAM dumps
│   └── error.log           # Watchpoint logs
├── dev_notes/              # This file
└── README.md               # User-facing docs
```

---

## WSL Setup (Ubuntu 24.04)

```bash
# One-time setup
sudo apt update && sudo apt install -y git gcc g++ python3 libsdl2-dev libfontconfig-dev make
cp -r /mnt/d/GitHub/mame0.289_dev_headless ~/mame
chmod +x ~/mame/bin/* ~/mame/scripts/*.sh

# Set default user (optional)
echo -e '[user]\ndefault=mame_dev' | sudo tee /etc/wsl.conf
wsl --terminate Ubuntu-24.04
```

### Adding ROMs (from Windows)

Copy your ROM zips to the WSL roms folder via the Windows network path:

```
\\wsl$\Ubuntu-24.04\home\mame_dev\mame\roms\
```

Or from PowerShell:

```powershell
cp D:\GitHub\mame0.289_dev_headless\roms\*.zip \\wsl$\Ubuntu-24.04\home\mame_dev\mame\roms\
```

The roms folder in WSL is: `~/mame/roms/` (expands to `/home/mame_dev/mame/roms/`)

---

## Build Commands

```bash
cd ~/mame

# Build all drivers (~30 min each on 2 cores, first run clones MAME source)
./scripts/build_mame.sh

# Build single driver
./scripts/build_mame.sh psikyo
./scripts/build_mame.sh cps2
# etc.

# Output: bin/<driver> (stripped, ~40-50 MB)
```

**Build script internals** (`scripts/build_mame.sh`):
- Clones MAME 0.289 to `~/mame-src` (shallow, tag `mame0289`)
- Patches CV1000 to re-enable `akatana`, `ddpsdoj`, add `matsuri15`
- Compiles with `SUBTARGET=<driver> SOURCES="<comma-separated .cpp files>"`
- Strips debug symbols

---

## Test Workflow

### 1. Quick Boot Test
```bash
GAME=dragnblz ./scripts/boot_test.sh 1500
# Runs 1500 frames, saves PNG every 100 frames -> work/snap/dragnblz/
```

### 2. Scripted Inputs (via schedule file)
```bash
BT_SCHED=work/example_sched.txt BT_SNAP=50 ./scripts/run.sh 3000
# Schedule format: frame tokens (U D L R A B C Q K V S T X), held until next line
```

### 3. Save/Load State + RAM Dump
```bash
# Save state at frame 2400
BT_SAVE=2400:stage1 ./scripts/run.sh 2400

# Load state, dump RAM each frame
STATE=stage1 BT_DUMP=c000000:10000 ./scripts/run.sh 600
# -> work/dump.bin (raw bytes)
```

### 4. Watchpoint Debugging
```bash
./scripts/debug_trace.sh 'wpset 0c001234,4,w,1,{logerror "pc=%08x\n",pc;go}' 2000
# -> work/error.log (PC values on write to 0x0C001234)
```

---

## RAM Addresses (for `BT_DUMP` and watchpoints)

| Driver | Region | Address Range | Example `BT_DUMP` |
|--------|--------|---------------|-------------------|
| CV1000-D | Main RAM | 0x0C000000–0x0CFFFFFF (16 MB) | `0c000000:100000` |
| CV1000-B | Main RAM | 0x0C000000–0x0C7FFFFF (8 MB) | `0c000000:80000` |
| 68000 Cave | 68K RAM | 0x100000–0x10FFFF (64 KB) | `100000:10000` |
| Batsugun | 68K RAM | 0x100000–0x10FFFF (64 KB) | `100000:10000` |
| CPS2 | 68K Work RAM | 0xFF0000–0xFFFFFF (64 KB) | `ff0000:10000` |
| **Psikyo SH-2** | Main RAM | **0x0C000000–0x0C0FFFFF (64 KB)** | **`c000000:10000`** |
| **IGS PGM (ddp3)** | 68K Main RAM | **0x000000–0x0FFFFF (1 MB)** | **`0:10000`** |
| | ARM7 Protection | 0x200000–0x20FFFF | — |

> Psikyo SH-2 uses the same base as CV1000 but only 64 KB mapped.

---

## ROM Management

```bash
# List ROMs for a set
~/mame/bin/psikyo -listroms dragnblz

# Verify ROM dump
~/mame/bin/psikyo -verifyroms dragnblz -rompath ~/mame/roms

# Place ROMs in ~/mame/roms/ as:
#   dragnblz.zip
#   dragnblz/ (folder)
#   dragnblz.7z
```

> ⚠️ **When adding a new ROM**: If its driver isn't in `bin/` yet, you **must add the driver** before testing:
> 1. Find the MAME driver name: `~/mame/bin/<existing> -listxml | grep <romname>` or check [MAME drivers list](https://wiki.mamedev.org/index.php/Game_Drivers)
> 2. Find the source file: e.g., `psikyo/psikyosh.cpp` for Psikyo SH-2 games
> 3. Edit `scripts/build_mame.sh`:
>    - Add driver name to `DRIVERS="cv1k cave batsugun cps2 psikyo <newdriver>"`
>    - Add `case` entry with `SOURCES=` pointing to the driver's `.cpp` files
> 4. Build: `./scripts/build_mame.sh <newdriver>`
> 5. Update `README.md` Supported Drivers table and RAM addresses
> 6. Update this file's driver table and RAM addresses

---

## Replicating This Setup for a New Project

1. **Copy this folder** to new location
2. **Update `README.md`** with new project name, supported drivers
3. **Edit `scripts/build_mame.sh`**:
   - Update `DRIVERS` list
   - Add `case` entries for each driver with correct `SOURCES=`
4. **Update `bin/apt_packages.txt`** if new runtime deps needed
5. **Update RAM addresses table** in `README.md` and this file
6. **Test build** each driver: `./scripts/build_mame.sh <driver>`
7. **Test boot** with a known ROM: `GAME=<set> ./scripts/boot_test.sh 300`

---

## 🔄 Ongoing: Adding New ROMs/Driver Later

**When you add a new ROM to `roms/` and its driver doesn't exist in `bin/`:**

| Step | Action |
|------|--------|
| 1 | Identify driver: `MAME -listxml \| grep <romname>` or check [MAME drivers wiki](https://wiki.mamedev.org/index.php/Game_Drivers) |
| 2 | Find source file(s) in MAME source: `src/mame/<driver>/<driver>.cpp` |
| 3 | Edit `scripts/build_mame.sh`: add to `DRIVERS` + add `case` with `SOURCES=` |
| 4 | Build: `./scripts/build_mame.sh <newdriver>` → creates `bin/<newdriver>` |
| 5 | Update `README.md`: Supported Drivers table + RAM addresses |
| 6 | Update `dev_notes/dev_notes.md`: driver table + RAM addresses |
| 7 | Test: `GAME=<newrom> ./scripts/boot_test.sh 300` |

> The scripts auto-detect the driver from `GAME=` using the `DRIVERS` list in `build_mame.sh`. If the driver isn't listed there, the boot script won't know which binary to use.

---

## Key Files to Modify Per Project

| File | Purpose |
|------|---------|
| `scripts/build_mame.sh` | Driver list, source files, MAME tag |
| `README.md` | User docs, supported games, RAM addresses |
| `bin/apt_packages.txt` | Ubuntu runtime dependencies |
| `dev_notes/dev_notes.md` | **This file — append all build changes, new drivers, RAM addresses, issues, fixes here** |

> 📝 **Rule**: Every time you add a driver, change build flags, discover a new RAM address, fix a build issue, or update a workflow — **append it to this file**. This file is the living build log for the project.

---

## Common Issues

| Issue | Fix |
|-------|-----|
| Binary won't start | Install `apt_packages.txt` deps or rebuild |
| "wait a moment" on first boot | Boot twice — first initializes EEPROM/NAND |
| ROM not found | Check `roms/` path, verify with `-verifyroms` |
| Build fails | Ensure `~/mame-src` exists, try `REGENIE=1` |
| No screenshots | Check `work/snap/<game>/`, ensure `boot_test.sh` frames > 100 |

---

## Credits / References

- MAME 0.289 source: https://github.com/mamedev/mame (tag `mame0289`)
- Psikyo driver: `src/mame/psikyo/psikyosh.cpp` (Dragon Blaze = `dragnblz`)
- CV1000 patches: re-enable `akatana`, `ddpsdoj`, add `matsuri15` clone
- Tested on: WSL Ubuntu 24.04

---

## 📋 Build Change Log

> Append every build-related change here with date.

| Date | Change | Files Modified |
|------|--------|----------------|
| 2026-12-01 | Added IGS PGM driver (`pgm`) for ddp3 (DoDonPachi III) | `scripts/build_mame.sh` (DRIVERS + case), `README.md`, `dev_notes/dev_notes.md` |
| 2026-12-01 | Moved WSL to D:\WSL\Ubuntu-24.04 (33.8 GB VHDX) | `/etc/wsl.conf` |
| 2026-12-01 | Set `mame_dev` as default WSL user | `/etc/wsl.conf` |
| 2026-11-30 | Added Psikyo SH-2 driver (`psikyo`) for Dragon Blaze (`dragnblz`) | `scripts/build_mame.sh` (DRIVERS + case), `README.md`, `dev_notes/dev_notes.md` |
| 2026-11-30 | Set `mame_dev` as default WSL user | `/etc/wsl.conf` |
| 2026-11-30 | Copied MAME setup to `/home/mame_dev/mame/` | — |

---
*Add new entries above this line*