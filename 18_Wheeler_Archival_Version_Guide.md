# *18 Wheeler: American Pro Trucker* — Archival Version & Forensic Comparison Guide

> **Scope:** Byte-level forensic inspection of all **15 builds** archived in `ISOs/` across **Sega NAOMI (Arcade)**, **Sega Dreamcast**, and **Nintendo GameCube** (14 unique builds + 1 duplicate format dump). Every hash, file count, SDK string, and diff below was verified directly from the disc images and ROM archives.

---

## 1. Master Inventory

| Platform | Folder in `ISOs/` | ID / Revision | Build / Release Date | Format | Main Executable / ROM | Unique? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **NAOMI** | `..._Arcade_EN_deluxe` | `BBK0` (Orig) | `1999-12-20` | MAME `.zip` (`18wheelro`) | `epr-22185.ic22` (`BD910478`) | Yes |
| **NAOMI** | `..._Arcade_EN_deluxe-Rev-A` | `BBK0` (Rev A) | `1999-12-20` | MAME `.zip` (`18wheelr`) | `epr-22185a.ic22` (`219B29B0`) | Yes |
| **NAOMI** | `..._Arcade_EN_deluxe-Rev-T` | `BBK0` (Rev T) | `1999-12-20` | MAME `.zip` (`18wheelrt`) | `epr-22185t.ic22` (`67B0122D`) | Yes |
| **NAOMI** | `..._Arcade_EN_standard` | `BBK0` (Std) | `1999-12-20` | MAME `.zip` (`18wheels`) | `epr-23298.ic22` (`BFAF8302`) | Yes |
| **NAOMI** | `..._Arcade_EN_upright` | `BBK0` (Upright) | `1999-12-20` | MAME `.zip` (`18wheelu`) | `epr-23299.ic22` (`A540BDEE`) | Yes |
| **Dreamcast** | `(Japan)` | `HDR-0080` V1.006 | `2000-09-09` | Redump `.cue`/`.bin` | `1ST_READ.BIN` (`f48d1c75934c945e`) | Yes |
| **Dreamcast** | `(Feb 2, 2001 prototype)` | `HDR-0080` V0.930 | `2001-02-01` / `02-02` | `.gdi` (2048B `.iso`) | `1ST_READ.BIN` (`dce9d90dfc1a8e79`) | Yes |
| **Dreamcast** | `(Apr 5, 2001 prototype)` | `MK-51064` V1.000 | `2001-04-05` | `.gdi` (2352B `.bin`) | `1ST_READ.BIN` (`7726d984e4bbb41c`) | Yes |
| **Dreamcast** | `(USA)` | `MK-51064` V1.500 | `2001-04-23` | Redump `.cue`/`.bin` | `1ST_READ.BIN` (`f957768b6609c9ce`) | Yes |
| **Dreamcast** | `(Europe) (En,Fr,De,Es)` | `MK-5106450` V1.700 | `2001-04-30` | Redump `.cue`/`.bin` | `1ST_READ.BIN` (`0cc3b6eae916cf98`) | Yes |
| **GameCube** | `(USA) (Beta) (2001-11-12)` | `GWEE51` Rev 1 | `2001-10-29` / `11-12` | `.ciso` (278 MB) | `main.dol` (`7b8a45b3c4f322f5`) | **Duplicate** |
| **GameCube** | `(Nov 12, 2001 Gamecube prototype)` | `GWEE51` Rev 1 | `2001-10-29` / `11-12` | CleanRip `.iso` (1.36 GB) | `main.dol` (`7b8a45b3c4f322f5`) | **Duplicate** |
| **GameCube** | `(USA) (GC)` | `GWEE51` Rev 0 | `2001-11-12` / `11-14` | `.ciso` (272 MB) | `main.dol` (`5bdacb87a403e889`) | Yes |
| **GameCube** | `(Europe) (En,Fr,De,Es) (GC)` | `GWEP8P` Rev 0 | `2001-11-12` / `11-14` | `.ciso` (272 MB) | `main.dol` (`7d2ed05490ebbd54`) | Yes |
| **GameCube** | `(Japan) (GC)` | `GWEJB0` Rev 0 | `2001-11-12` / `11-14` | `.ciso` (272 MB) | `main.dol` (`6c684c7eb992369d`) | Yes |

> **Duplicate Confirmation:** `18 Wheeler - American Pro Trucker (USA) (Beta) (2001-11-12).ciso` and `18 Wheeler American Pro Trucker (Nov 12, 2001 Gamecube prototype)/GWEE51.iso` are **100% identical builds** — identical `main.dol` SHA-256 (`7b8a45b3c4f322f5`), identical 355-file FST, identical apploader (`2001/10/29`), and identical header (`GWEE51` Rev 1). The only difference is container format (compressed `.ciso` vs uncompressed CleanRip `.iso`).

---

## 2. Version Lineage

```mermaid
flowchart TD
    NAOMI["Sega NAOMI Arcade (Dec 1999 / 2000)<br/>Sega AM2 — Deluxe / Standard / Upright"]
    DC_JP["Dreamcast Japan (Sep 9, 2000)<br/>HDR-0080 V1.006 — Kamui 1 + DreamPassport 3"]
    DC_FEB["Dreamcast Proto (Feb 2, 2001)<br/>HDR-0080 V0.930 — Kamui 2 + DreamPassport 3"]
    DC_APR["Dreamcast Proto (Apr 5, 2001)<br/>MK-51064 V1.000 — Kamui 2 + Shinobi 1.00am2c<br/>DreamPassport removed, STREAM.AFS split"]
    DC_US["Dreamcast USA (Apr 23, 2001)<br/>MK-51064 V1.500"]
    DC_EU["Dreamcast Europe (Apr 30, 2001)<br/>MK-5106450 V1.700 (En,Fr,De,Es)"]
    PS2["PlayStation 2 (Acclaim, 2001)<br/>SLUS-20210 / SLES-50214"]
    GC_BETA["GameCube Beta (Nov 12, 2001)<br/>GWEE51 Rev 1 — Apploader 2001/10/29"]
    GC_US["GameCube USA (Apploader Nov 14, 2001)<br/>GWEE51 Rev 0"]
    GC_EU["GameCube Europe (Apploader Nov 14, 2001)<br/>GWEP8P Rev 0 (En,Fr,De,Es)"]
    GC_JP["GameCube Japan (Apploader Nov 14, 2001)<br/>GWEJB0 Rev 0 (built atop EUR asset tree)"]

    NAOMI --> DC_JP --> DC_FEB --> DC_APR --> DC_US --> DC_EU
    DC_EU -.-> PS2
    PS2 --> GC_BETA --> GC_US --> GC_EU --> GC_JP
```

---

## 3. Sega NAOMI Arcade Versions (5 ROM Sets)

### Shared vs. Differing Hardware ROMs
- **100% Shared Assets (160 MB):** All 5 sets contain the **exact same 20 mask ROMs** (`mpr-22164.ic1` through `mpr-22183.ic20s`, 8 MB each) holding all 3D models, textures, stages, and audio, plus identical sound/security/EEPROM chips and NAOMI BIOS files.
- **Only 2 Chips Differ Across All 5 Sets:**
  1. **Main Program EPROM (`*.ic22`, 4 MB):** Unique per revision/cabinet (`epr-22185.ic22`, `epr-22185a.ic22`, `epr-22185t.ic22`, `epr-23298.ic22`, `epr-23299.ic22`). All 5 share the same cartridge header (`Title='18WHEELER'`, `Date=1999-12-20`, `Serial=BBK0`, `SEGA ENTERPRISES,LTD.`).
  2. **Force-Feedback Drive Board EPROM (`epr-23000.ic8`, 64 KB, CRC `E3B162F7`):** Contains the internal identifier `18WHEELER      SEGA V19991202 by HIDEKI.W`. Present in **Deluxe**, **Deluxe Rev A**, **Deluxe Rev T**, and **Standard**, and **absent from Upright** (the upright stand-up cabinet lacks the motorized force-feedback steering drive board).

### Revision & Cabinet Differences
- **Deluxe (`18wheelro`) → Deluxe Rev A (`18wheelr`) → Deluxe Rev T (`18wheelrt`):** Early bug-fix and operator/settings revisions for the full sit-down semi-truck cab. `Deluxe Rev A` is MAME's parent set.
- **Deluxe Rev A vs. Standard (`18wheels`):** Nearly identical program strings (only 3–4 minor string differences), reflecting Standard's smaller sit-down cabinet I/O while keeping the same force-feedback drive board (`epr-23000.ic8`).
- **Standard vs. Upright (`18wheelu`):** Distinct cabinet test/calibration menu strings (`BRAKE SETTING`, `VOLUME SETTING`, `[CENTER %02xH]`, `[MIN %02xH]`, `18WHEELER TEST MENU`, `OUTPUT TEST`) and no drive-board firmware.
- **Arcade vs. Home Consoles:** Arcade only has the coin-op Arcade Mode (no 2-Player Versus, Score Attack, or Parking Challenge modes added in the Dreamcast/PS2/GameCube ports).

---

## 4. Sega Dreamcast Versions (5 Builds)

### 4.1 Core File & `.AFS` Archive Matrix

| File | Japan (2000-09-09) | Feb 2, 2001 Proto | Apr 5, 2001 Proto | USA (2001-04-23) | Europe (2001-04-30) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`0GDTEX.PVR`** | `131,104 B` (`2c9d446a`) | Identical | Identical | Identical | Identical |
| **`1ST_READ.BIN`** | `2,162,688 B` (`f48d1c75`) | `dce9d90d` | `7726d984` | `f957768b` | `0cc3b6ea` |
| **`OBJECT.AFS`** | 118 subfiles (`44.5 MB`) | 126 subfiles (`48.2 MB`) | 126 subfiles (`48.3 MB`, `a1253131`) | **Identical to Apr 5** | **Identical to Apr 5** |
| **`SEQDATA.AFS`** | 28 subfiles (`2.25 MB`) | 29 subfiles (`2.37 MB`) | 29 subfiles (`2.37 MB`, `79acd26b`) | **Identical to Apr 5** | **Identical to Apr 5** |
| **`STAGEDAT.AFS`** | 40 subfiles (`44.7 MB`) | 40 subfiles (`45.2 MB`) | 40 subfiles (`45.2 MB`, `b32526ef`) | **Identical to Apr 5** | **Identical to Apr 5** |
| **`SOUND.AFS`** | **302 subfiles (`108.1 MB`)** | **Identical to JP** | **288 subfiles (`16.1 MB`, `40d876b9`)** | **Identical to Apr 5** | **Identical to Apr 5** |
| **`STREAM.AFS`** | *(absent)* | *(absent)* | **14 subfiles (`92.6 MB`, `66736c56`)** | **Identical to Apr 5** | **Identical to Apr 5** |
| **`SPRITE.AFS`** | 72 subfiles (`29.2 MB`) | 122 subfiles (`67.0 MB`) | 128 subfiles (`71.6 MB`, `fbf137fd`) | 128 subfiles (`d2f000c9`) | 128 subfiles (`f7d79e8f`) |
| **DreamPassport 3** | **113 files** (`2_DP.BIN`, `DPETC/`, `DPFONT/`, `DPSS/`) | **113 files** (retained) | *(removed)* | *(removed)* | *(removed)* |

### 4.2 Key Technical & Asset Discoveries
1. **100% Lossless Audio Split (`SOUND.AFS` → `SOUND.AFS` + `STREAM.AFS`):**
   - Although `SOUND.AFS` drops by 92 MB between Feb 2 and Apr 5, 2001, **hashing every subfile proves all 302 audio entries are byte-for-byte identical across all 5 Dreamcast builds** (`288` SFX/voice clips in `SOUND.AFS` + `14` streaming ADX BGM/ambience tracks in `STREAM.AFS` = `302`, with **0** tracks added, removed, or altered).
   - The 14 split streaming tracks named in `1ST_READ.BIN` are: `A090.adx`, `ADV_BGM_DC.adx`, `BONUS_BGM_DC.adx`, `ENDING.adx`, `OVAL1.adx`, `OVAL2.adx`, `PARKING34.adx`, `PARKING56.adx`, `STAGE1.adx`, `STAGE2.adx`, `STAGE3.adx`, `STAGE4.adx`, `TIMEATTACK.adx`, and `ambience.adx`.
2. **Major SDK Migration (Japan → Western Builds):**
   - **Japan (`HDR-0080`):** Built on **Kamui 1** (`KAMUI Ver 1.11.0.0 Build:Jul 26 1999`), `AM2/AICAsoundDrv990920/Ver1.76`, and CRI ADX `Ver.5.66` (Aug 1999). Volume ID: `KEYDISK_SUGIMOTO`.
   - **Feb 2, 2001 Prototype:** Transitional build — still uses Product ID `HDR-0080`, Volume ID `KEYDISK_SUGIMOTO`, and retains DreamPassport 3, but already migrated to **Kamui 2** (`KAMUI2` / `KAMUI-Darkness`), `AICAsoundDrv000927/Ver1.78h`, `NAOMI LIBRARY Ver 0.9` / `NLOBJPUT Ver 0.99` (Oct 23, 2000), CRI ADX `Ver.5.93` (Oct 26, 2000), and a built-in Rockwell/TriSignal modem/PPP stack (`REV 1.0309`). Still contains the `DEBUG SCREEN DISP` string and Japanese staff/dev strings (`KANATANI`, `KAWAGUCHI`).
   - **Apr 5, 2001 Prototype → USA → Europe:** Rebuilt on **Shinobi `Ver 1.00am2c` + Kamui 2 + CRI ADX (`Feb 20 2001`)**, modem `REV 1.0311`, Volume ID changed to `18WHEELER`, DreamPassport 3 stripped (120 files → 8 files), and `DEBUG SCREEN DISP` removed.
3. **3D Objects, Stages & Sprites:**
   - Between **Japan** and **Feb 2**, `OBJECT.AFS` gained **+8 subfiles** (118 → 126; 77/110 unique JP subfiles retained), `SEQDATA.AFS` gained **+1 subfile** (28 → 29), and 14 of 40 `STAGEDAT.AFS` subfiles changed (4 more changed by Apr 5).
   - **Apr 5, USA, and Europe share byte-identical `OBJECT.AFS`, `SEQDATA.AFS`, `STAGEDAT.AFS`, `SOUND.AFS`, `STREAM.AFS`, and `0GDTEX.PVR`.** Only `1ST_READ.BIN` and `SPRITE.AFS` changed after Apr 5, 2001.
4. **Late Text & Regional Polish in `1ST_READ.BIN`:**
   - **Apr 5 Proto → USA Retail:** British spelling `"or a VM is being recognised."` → US `"or a memory card is being recognized."`; `"the controller has been removed"` → `"The controller has been removed"`; credits headers pluralized/cleaned (`- PROGRAMMER -` → `- PROGRAMMERS -`, `- DESIGNER 1 -` → `- DESIGN TEAM 1 -`, `- ASSIST -` → `- ASSISTANT -`, `18WHEELER STAFF` → `18 WHEELER STAFF`, `ORIGINAL GAME` → `ORIGINAL GAME ^SEGA, 1999`).
   - **USA Retail → Europe Retail:** Nearly identical executable; notable string change is `"VMU Unplugged!"` (USA) → `"VM Unplugged!"` (Europe, matching Sega Europe's "Visual Memory" branding).

---

## 5. Nintendo GameCube Versions (4 Unique Builds)

### 5.1 Forensic Proof of Direct PS2 Lineage & Regional Build Order
- **Ported Directly from PlayStation 2:** Every GameCube `main.dol` still embeds the **PS2 memory-card save ID** for its region:
  - USA (`GWEE51`): `BASLUS-20210WHEELER` (PS2 US `SLUS-20210`)
  - Europe (`GWEP8P`): `BESLES-50214WHEELER` (PS2 EU `SLES-50214`)
  - Japan (`GWEJB0`): `BISLPS-00000WHEELER` (placeholder PS2 JP `SLPS-00000`)
- **Proven Regional Build Order (`Beta → USA → EUR → JPN`):**
  - The Japan disc (`GWEJB0`) accidentally includes two leftover developer files: `newsizes.txt` and `sizes.dat.old`.
  - `JPN/sizes.dat.old` has SHA-256 `15ad4e5e807afff6` — **byte-for-byte identical to `EUR/sizes.dat`**, proving Acclaim built the Japanese GameCube master directly on top of the European asset tree.
- **Architecture:** All 4 builds are statically linked (`main.dol` only, **zero `.rel` overlays**), with unpacked loose assets (`object/`, `sprite/`, `stagedat/`, `human/`), a dummy disc-check file `18w.txt` (`"dummy file for disk cover closed check."`), and an asset memory-budget manifest `sizes.txt`.

### 5.2 Byte-Level FST & Binary Comparison

| Metric | Beta (2001-11-12) | USA Retail | Europe Retail | Japan Retail |
| :--- | :--- | :--- | :--- | :--- |
| **Game ID / Rev** | `GWEE51` Rev 1 | `GWEE51` Rev 0 | `GWEP8P` Rev 0 | `GWEJB0` Rev 0 |
| **Apploader Date** | `2001/10/29` | `2001/11/14` | `2001/11/14` | `2001/11/14` |
| **Internal Build Date** | `Oct 29 2001` | `Nov 12 2001` | `Nov 12 2001` | `Nov 12 2001` |
| **`main.dol` Size** | `3,400,352 B` | `3,404,864 B` | `3,716,448 B` (+311 KB `.data`) | `3,213,312 B` (-191 KB `.data`) |
| **FST File Count** | 355 | 354 | 354 | 356 |
| **Banner Publisher (`opening.bnr`)** | `Acclaim Entertainment Inc.` | `Acclaim Entertainment Inc.` | `Acclaim Entertainment Inc.` | `Acclaim Japan Ltd.` |

- **236 of 357 FST files are 100% byte-identical** across all 4 GameCube builds — including **all 24 `.adp` audio files**, the `.h4m` movie, `.fnt` font, `human/` character models, and most 3D objects.
- **Beta (2001-11-12) → USA Retail (93 differing files):**
  - **Leftover Backup Stage:** Beta contains `stagedat/Copy of stg1dat.sob` (**6,265,152 bytes** — 1.5 MB larger than Beta's own `stg1dat.sob` at 4,756,448 bytes and USA's 4,756,416 bytes), an unoptimized earlier Stage 1 backup removed before retail.
  - **3D/Stage Updates:** 7 `.wob` object/traffic/trailer bundles (`basic_ob`, `stage1ca`–`stage4ca`, `tr_cbcar`, `tr_scrap`) and 3 stage data files (`stg1dat`, `stg3dat`, `stg4dat`) were updated.
  - **UI/Sprite Updates:** 81 localized sprite packs (`SP000*`, `SP012*`, `SP054*`–`SP068*`) changed.
  - **Code/Credits:** `main.dol` grew +3.5 KB `.text` / +1 KB `.data`, fixed credits plurals (`- QA MANAGERS -` / `- QA SUPERVISOR -` → `- QA MANAGER -` / `- QA SUPERVISORS -`), and added ARAM/AI DMA diagnostic strings.
- **USA Retail → Europe Retail (22 differing files):**
  - **Zero 3D models, zero stages, and zero audio files differ.**
  - Only `sizes.dat` and 21 UI/HUD sprite packs (`SP000*`, `SP012*`, `SP029G`, `SP055E/U`, `SP068*`) changed. All six `SP000*.all` files shrank by `2,048 B` (`64,608` → `62,560 B`) in Europe (and Japan) compared to USA.
  - `main.dol` `.data` expanded by **+311 KB** for multi-language (En/Fr/De/Es) text and PAL 50Hz/60Hz support (`p_select_50hz` / `p_select_60hz`).
- **USA Retail → Japan Retail (48 differing files):**
  - **Zero 3D models, zero stages, and zero audio files differ.**
  - Changes are limited to `opening.bnr`, `sizes.dat`, the two leftover dev files (`newsizes.txt`, `sizes.dat.old`), and 44 sprite sheets (primarily `*J.all` Japanese UI graphics plus the EUR-derived `SP000*`/`SP012*`/`SP055*`/`SP068*` updates).

---

## 6. Regional Differences, Licensing & Censorship Summary

1. **No Audio or Gameplay Censorship Found Across Regions:**
   - **Dreamcast:** All 302 audio subfiles (SFX, announcer/trucker voice lines, and 14 BGM tracks) are **100% byte-identical** across Japan, both prototypes, USA, and Europe.
   - **GameCube:** All 24 `.adp` audio files, all 3D vehicle/traffic/trailer models, and all stages are **100% byte-identical** across USA, Europe, and Japan retail builds.
   - **Arcade:** All 160 MB of mask ROM assets (stages, models, signage, audio) are **100% byte-identical** across all 5 cabinet/revision sets.
2. **Real-World Licensing & Product Placement:**
   - The original NAOMI arcade and Sega Dreamcast versions feature authentic licensed American roadside branding (such as **Texaco**, **Holiday Inn**, and **Denny's**).
   - Forensic check of Acclaim's GameCube `main.dol` confirms **`TEXACO`**, **`HOLIDAY INN`**, and **`DENNY'S`** are still explicitly credited under `- SPECIAL THANKS -` (directly after `YU SUZUKI`) in **all four** GameCube builds (Beta, USA, Europe, Japan).
3. **Regional Feature Cuts & Localization:**
   - **DreamPassport 3 (Online Ranking/Browser):** Present in Dreamcast Japan and the Feb 2, 2001 prototype (113 files); completely removed from Apr 5, 2001 proto, USA, and Europe.
   - **Hardware/Regional Naming:** Dreamcast USA uses `VMU` (`"VMU Unplugged!"`, `"memory card"`), while Europe uses `VM` (`"VM Unplugged!"`). GameCube Japan credits `Acclaim Japan Ltd.` in `opening.bnr` instead of `Acclaim Entertainment Inc.`.
   - **PAL 50Hz/60Hz:** Both Dreamcast Europe and GameCube Europe add PAL display mode handling (`p_select_60hz` / `p_select_50hz` present in GC `main.dol`).
   - **Debug Leftovers:** `DEBUG SCREEN DISP` appears in Dreamcast Japan, Dreamcast Feb 2 proto, and all 4 GameCube `main.dol` builds, but was stripped from Dreamcast Apr 5 proto / USA / Europe. No build on any platform contains `.map`, `.elf`, or `.sym` debug symbol files.
