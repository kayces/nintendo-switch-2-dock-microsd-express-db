# Nintendo Switch 2 Dock Firmware 21.0+/22.x, microSD Express & 60W USB-PD Compatibility Database

Open hardware compatibility dataset auditing **29 Nintendo Switch 2 TV docks, HDMI adapters, microSD Express (`EX`) vs. legacy UHS-I cards, and 60W+ (`20V/3A`) USB-PD chargers/power banks** — plus **16 verified Switch 2 game & Game-Key Card install sizes** against the console's ~232 GiB usable internal storage.

> **Unboxing a Nintendo Switch 2 or diagnosing a TV dock black screen?**
> Run the interactive checkers at **[Switch 2 Compatibility Lab (`switch2-compat.web-tools-box.com`)](https://switch2-compat.web-tools-box.com/)**:
> - [Firmware 21.0+/22.x Third-Party Dock Compatibility Checker](https://switch2-compat.web-tools-box.com/dock-firmware-compatibility-checker/)
> - [microSD Express (`EX`) vs. UHS-I Trap Checker & Storage Capacity Planner](https://switch2-compat.web-tools-box.com/microsd-express-compatibility-checker/)
> - [60W (`20V/3A`) Docked Power & Airline-Legal Power Bank Runtime Planner](https://switch2-compat.web-tools-box.com/60w-pd-battery-charger-planner/)

## Dataset Files

| File | Description |
|---|---|
| [`switch2-compatibility.json`](./switch2-compatibility.json) | Full structured JSON (29 docks, microSD cards, and 60W+ USB-PD power accessories + 16 Switch 2 game footprints) |
| [`switch2-compatibility.csv`](./switch2-compatibility.csv) | Flat CSV of all 29 hardware compatibility verdicts (`green` Native Pass, `yellow` Windows PC Firmware Flash Required, `red` Hardware Incompatible / UHS-I Trap) |
| [`switch2-game-sizes.csv`](./switch2-game-sizes.csv) | 16 verified Nintendo Switch 2 & Game-Key Card install footprints (up to 92 GB per game) |

## 3 Critical Nintendo Switch 2 Hardware Rules (Firmware 21.0.0 / 22.x / 23.0.0)

1. **Firmware `21.0.0+` Third-Party Dock Black-Screen Handshake Split**: Firmware 21.0.0 altered HDMI PID/VID authentication parameters, causing unpatched third-party DisplayPort-to-HDMI bridge chips (`JSAUX`, `Antank S3 Max`, `Jemdo`, `Hagibis`, `Velolink`) to charge the console while outputting a **black TV screen** until flashed with brand-specific Windows PC firmware tools (**WARNING: never cross-flash updaters between brands or you will brick the dock!**). Original **Switch 1 / Switch OLED docks (`HAC-007` / `HEG-007`)** and **Steam Deck docks** are permanently incompatible. Read: [Switch 2 Firmware 21.0/22.x Third-Party Dock Black Screen Fix Guide](https://switch2-compat.web-tools-box.com/switch-2-firmware-21-22-third-party-dock-black-screen-fix/) & [Best Firmware 22.x Tested Switch 2 Docks](https://switch2-compat.web-tools-box.com/best-third-party-docks-for-switch-2-firmware-22-tested/).
2. **Mandatory `microSD Express` (`EX` SD 7.1 PCIe/NVMe) Gate**: Nintendo Switch 2 enforces a physical SD 7.1 PCIe Gen 3x1 hardware check (~800–900 MB/s, dual-row pins, bold **`EX`** symbol). **Legacy UHS-I cards (`SanDisk Extreme`, `SanDisk Ultra`, `Samsung EVO Select / PRO Plus`, standard non-PRO `Lexar PLAY`, and official Mario/Zelda Switch 1 cards) CANNOT install or launch Switch 2 games**—they only import old Switch 1 screenshots. Read: [microSD Express vs. UHS-I on Switch 2 Explained](https://switch2-compat.web-tools-box.com/microsd-express-vs-uhs-i-switch-2-explained/) & [Best Verified microSD Express Cards for Switch 2](https://switch2-compat.web-tools-box.com/best-microsd-express-cards-for-nintendo-switch-2/).
3. **Strict `60W (20V / 3A)` TV Docked USB-PD Requirement**: Switch 2's official AC adapter (`NGN-01`) outputs `20V / 3A` (60W), whereas original Switch 1 adapters only output `15V / 2.6A` (39W—handheld slow-charge only, zero TV docked mode). Beware **65W multi-port GaN chargers**: plugging a phone into Port 2 drops Port 1 to `45W`, immediately browning out third-party Switch 2 docks! Use a 100W GaN charger that holds `>=65W` on Port 1. Read: [Switch 2 60W USB-PD Charger & Power Bank Guide](https://switch2-compat.web-tools-box.com/switch-2-60w-usb-pd-charger-and-power-bank-guide/).

## 1. TV Docks & HDMI Adapters — Firmware 21.0+/22.x Matrix

Head-to-head comparisons: [Official Switch 2 Dock vs. Genki Covert Dock 3](https://switch2-compat.web-tools-box.com/official-switch-2-dock-vs-genki-covert-dock-3/) · [Genki Covert Dock 3 (65W) vs. AVerMedia Core Go GC313 (100W)](https://switch2-compat.web-tools-box.com/genki-covert-dock-3-vs-avermedia-core-go-gc313/)

| Dock / Adapter | Firmware 21.0+/22.x Verdict | Price | Handshake & Patch Advisory |
|---|---|---|---|
| [Nintendo Switch 2 Official Dock Set](https://switch2-compat.web-tools-box.com/nintendo-switch-2-official-dock-set/) | `GREEN` NATIVE PASS · FW 21.0+/22.x ZERO-RISK | $119–$125 | Immune to Firmware 21.0.0/22.x/23.0.0 PID/VID handshake breaks. Receives automatic dock firmware updates directly from the console. |
| [Genki Covert Dock 3 (65W GaN Travel Dock)](https://switch2-compat.web-tools-box.com/genki-covert-dock-3/) | `GREEN` NATIVE PASS · BEST TRAVEL DOCK | $69–$75 | Engineered specifically for Nintendo Switch 2's updated 20V USB-PD & HDMI handshake; navigated Firmware 21.0+/22.x cleanly (check Genki support portal for optional DFU updates). |
| [AVerMedia Core Go (GC313) 100W GaN Charging Dock](https://switch2-compat.web-tools-box.com/avermedia-core-go-gc313/) | `GREEN` NATIVE PASS · 100W GAN MULTI-DEVICE | $89–$96 | Maintained native Switch 2 TV video compatibility through Firmware 21.0.0 and 22.x; official AVerMedia Assist Central utility available for firmware maintenance. |
| [JSAUX 7-in-1 Multifunctional Switch 2 Docking Station](https://switch2-compat.web-tools-box.com/jsaux-7-in-1-switch-2-dock/) | `YELLOW` PC FIRMWARE FLASH REQUIRED (FW 21.0+) | $39–$45 | Older inventory shipped prior to late-2025/2026 loses HDMI TV output on Switch 2 Firmware 21.0.0+/22.x (charges only). JSAUX released an official Windows PC firmware updater on jsaux.com that restores 4K video output. |
| [Antank/SIWIQU S3 Max TV Dock Station for Switch 2](https://switch2-compat.web-tools-box.com/antank-s3-max-switch-2-dock/) | `YELLOW` PC FIRMWARE FLASH REQUIRED (FW 21.0+) | $30–$40 | Widely affected by the Firmware 21.0.0 TV black-screen bug; Antank and SIWIQU released official PC firmware hotfix tools on antank.net that restore full HDMI output. |
| [Jemdo 4K HDMI Dock Cable Adapter for Switch 2](https://switch2-compat.web-tools-box.com/jemdo-switch-2-hdmi-dock-cable/) | `YELLOW` PC FIRMWARE FLASH REQUIRED (JEMDOGAME.COM) | $26–$34 | Lost HDMI output immediately upon Switch 2 Firmware 21.0.0. Jemdo was among the first brands to post dedicated model-specific PC flashing tools at jemdogame.com. |
| [Hagibis Portable Mini Dock & HDMI Adapter for Switch 2](https://switch2-compat.web-tools-box.com/hagibis-switch-2-mini-dock/) | `YELLOW` PC FIRMWARE FLASH REQUIRED (FW 21.0+) | $24–$32 | Initial Firmware 21.0.0 update broke HDMI TV output on Hagibis adapters. Hagibis rolled out a PC firmware fix restoring Switch 2 video handshaking. |
| [Original Nintendo Switch 1/OLED Dock on Switch 2](https://switch2-compat.web-tools-box.com/nintendo-switch-1-original-dock-on-switch-2/) | `RED` BROKEN · NO VIDEO OUTPUT ON SWITCH 2 | Legacy Owned | PERMANENT HARDWARE INCOMPATIBILITY: Cannot be fixed by firmware updates. Original Switch 1/OLED docks and 39W AC adapters do NOT support Switch 2 TV output. |
| [Velolink Silver Multi-Port Dock/HDMI Adapter (Switch 2)](https://switch2-compat.web-tools-box.com/best-third-party-docks-for-switch-2-firmware-22-tested/) | `YELLOW` PC FIRMWARE FLASH REQUIRED (VELOLINK.TECH) | Varies | Lost HDMI output after Switch 2 Firmware 21.0.0 PID/VID split. Velolink hosts official Windows firmware patches at velolink.tech—do NOT cross-flash with Jemdo or JSAUX tools. Download the exact Velolink firmware updater for your adapter model from velolink.tech. Connect directly to a Windows PC USB port to flash the internal HDMI bridge chip. Unplug power & HDMI for 60 seconds, reconnect a certified 60W–100W PD charger, then dock Switch 2. |
| [UGREEN Generic USB-C to HDMI Hub/Revodok (Non-Switch-2 Specific)](https://switch2-compat.web-tools-box.com/best-third-party-docks-for-switch-2-firmware-22-tested/) | `RED` BROKEN · NO VIDEO OUTPUT ON SWITCH 2 | Varies | Standard laptop USB-C DisplayPort Alt Mode hubs (including Revodok/Anker laptop hubs) charge Switch 2 but fail Nintendo's proprietary PID/VID HDMI video handshake on Firmware 21.0+/22.x. Generic laptop USB-C hubs do NOT support Switch 2's encrypted/segregated TV-out handshake. Switch to a verified native Switch 2 dock below (Official Switch 2 Dock Set, Genki Covert Dock 3, or AVerMedia Core Go GC313). |
| [Genki Covert Dock 1 (30W)/Covert Dock 2 (45W) [Switch 1 Models]](https://switch2-compat.web-tools-box.com/genki-covert-dock-3/) | `RED` BROKEN · LEGACY SWITCH 1 HARDWARE | Varies | Original Genki Covert Dock 1 (30W) and Covert Dock 2 (45W) cannot meet Switch 2's 60W (20V/3A) docked power threshold or Firmware 21.0+/22.x HDMI handshake. Legacy Covert Dock 1 & 2 cannot be firmware-patched for Switch 2 TV output. Upgrade to the Genki Covert Dock 3 (65W GaN) or AVerMedia Core Go GC313 (100W GaN) below. |
| [Valve Steam Deck Official Docking Station/Generic ROG Ally Dock](https://switch2-compat.web-tools-box.com/best-third-party-docks-for-switch-2-firmware-22-tested/) | `RED` BROKEN · NO VIDEO OUTPUT ON SWITCH 2 | Varies | PC handheld docks (Steam Deck Dock, standard ROG Ally hubs) use generic DisplayPort Alt Mode and 45W adapters—Switch 2 charges only with a black TV screen. PC handheld docks lack Switch 2's PID/VID TV handshake and require a dedicated Switch 2-compatible dock. Use the Official Nintendo Switch 2 Dock Set or a verified dual-ecosystem dock like Genki Covert Dock 3/AVerMedia Core Go GC313. |
| [Unbranded/Generic $12–$18 USB-C to HDMI Switch Dongle](https://switch2-compat.web-tools-box.com/best-third-party-docks-for-switch-2-firmware-22-tested/) | `RED` BROKEN · NO PATCH/HIGH BRICK RISK | Varies | Unbranded Amazon/AliExpress dongles went completely dark on Firmware 21.0.0 with zero manufacturer support site. Warning: flashing Jemdo/Velolink tools onto generic clones permanently bricks them! Do NOT attempt to flash Jemdo, JSAUX, or Velolink updaters onto unbranded dongles (high bricking risk). Replace with a verified native Switch 2 dock below that never leaves you stranded after a system update. |

## 2. `microSD Express` (`EX`) Cards vs. Legacy UHS-I Buyer Traps

Head-to-head comparisons: [Lexar PLAY PRO EX vs. SanDisk microSD Express](https://switch2-compat.web-tools-box.com/lexar-play-pro-vs-sandisk-microsd-express/) · [SanDisk microSD Express vs. Samsung P9 Express](https://switch2-compat.web-tools-box.com/sandisk-microsd-express-vs-samsung-p9-express/)

| microSD Card | Switch 2 Game Verdict | Read / Write | Street Price | Hardware Bus & Firmware 22.x Notes |
|---|---|---|---|---|
| [Lexar PLAY PRO microSDXC Express Card (256GB/512GB/1TB)](https://switch2-compat.web-tools-box.com/lexar-play-pro-microsd-express/) | `GREEN` VERIFIED microSD EXPRESS · TOP 1TB PICK | 900 / 600 MB/s | $59 (256G) · $119 (512G) · $219 (1TB) | 100% verified Switch 2 game install & boot support (256GB, 512GB, and 1TB). Remember Switch 2 prompts a quick internet driver check on first-ever microSD Express insertion. |
| [SanDisk microSD Express Card (128GB/256GB/512GB)](https://switch2-compat.web-tools-box.com/sandisk-microsd-express-card/) | `GREEN` VERIFIED microSD EXPRESS · BEST ALL-ROUNDER | 880 / 650 MB/s | $55–$59 (256G) · $98–$119 (512G) | Zero firmware compatibility issues across Switch 2 Firmware 20.x, 21.0.0, 22.x, and 23.0.0. Available in standard retail & official Nintendo-branded versions. |
| [Samsung P9/Nintendo-Licensed microSD Express Card (256GB/512GB)](https://switch2-compat.web-tools-box.com/samsung-p9-microsd-express/) | `GREEN` VERIFIED microSD EXPRESS · BEST VALUE FLOOR | 800 / 400 MB/s | $47–$59 (256G) · $92–$95 (512G) | Zero formatting or firmware quirks across all Switch 2 updates; Nintendo's official Mario-branded launch 256GB microSD Express card is manufactured by Samsung. |
| [PNY microSDXC Express Card (128GB/256GB/512GB/1TB)](https://switch2-compat.web-tools-box.com/pny-microsd-express-card/) | `GREEN` VERIFIED microSD EXPRESS · CHECK 1TB FW NOTE | 890 / 750 MB/s | $37 (128G) · $99 (512G) · $199 (1TB) | 128GB/256GB/512GB work smoothly; note that certain early-batch PNY 1TB microSD Express cards encountered recognition errors after Switch 2 Firmware 22.0.0 and required PNY's Windows PC card firmware patch. |
| [SanDisk Extreme/Extreme PRO microSDXC UHS-I (Legacy Card)](https://switch2-compat.web-tools-box.com/sandisk-extreme-uhs-i-microsd-trap/) | `RED` FAIL · CANNOT INSTALL SWITCH 2 GAMES | 190 / 130 MB/s | $25–$90 (WRONG CARD) | HARDWARE BUS BLOCK: Even though SanDisk Extreme says 'Extreme', 'A2', 'V30', and '190 MB/s', it is NOT microSD Express. Nintendo Switch 2 physically blocks game installs on all UHS-I cards. |
| [SanDisk Ultra & Nintendo Switch 1 Licensed microSDXC (Legacy UHS-I)](https://switch2-compat.web-tools-box.com/sandisk-ultra-microsd-switch-2-trap/) | `RED` FAIL · SWITCH 1 CARD BLOCKED ON SWITCH 2 | 140 / 40 MB/s | $18–$65 (WRONG CARD) | WARNING: Even official Zelda Triforce/Mario Mushroom/Animal Crossing Nintendo-licensed Switch 1 microSD cards are UHS-I and CANNOT store or run Switch 2 games! |
| [Samsung EVO Select/EVO Plus/PRO Plus microSDXC (Legacy UHS-I)](https://switch2-compat.web-tools-box.com/samsung-evo-select-uhs-i-trap/) | `RED` FAIL · MISSING 'EX' PCIe BUS | 160 / 120 MB/s | $22–$55 (WRONG CARD) | Do NOT confuse Samsung EVO Select/EVO Plus/PRO Plus (blue/white UHS-I cards) with Samsung P9 microSD Express! Only Samsung's 'EX' Express cards run Switch 2 games. |
| [Lexar PLAY microSDXC UHS-I (Non-PRO Blue/Red Card)](https://switch2-compat.web-tools-box.com/lexar-play-pro-microsd-express/) | `RED` TRAP · UHS-I ONLY (CANNOT RUN SWITCH 2 GAMES) | 160 / 120 MB/s | Varies | The standard 'Lexar PLAY' (without 'PRO' and without the 'EX' logo) is a legacy UHS-I card (~150–160 MB/s). Switch 2 blocks game installs on it—only the 'Lexar PLAY PRO microSDXC Express' works! |
| [Samsung PRO Plus/PRO Ultimate microSDXC (Legacy UHS-I)](https://switch2-compat.web-tools-box.com/samsung-evo-select-uhs-i-trap/) | `RED` TRAP · UHS-I ONLY (CANNOT RUN SWITCH 2 GAMES) | 160 / 120 MB/s | Varies | Even Samsung's top UHS-I cards (PRO Plus/PRO Ultimate at 180–200 MB/s) lack the dual-row PCIe/NVMe microSD Express pins required by Nintendo Switch 2. |
| [Kingston Canvas Go! Plus/Canvas Select Plus (Legacy UHS-I)](https://switch2-compat.web-tools-box.com/sandisk-extreme-uhs-i-microsd-trap/) | `RED` TRAP · UHS-I ONLY (CANNOT RUN SWITCH 2 GAMES) | 160 / 120 MB/s | Varies | Kingston Canvas UHS-I cards are single-row legacy cards (~100–170 MB/s) and cannot store or play Nintendo Switch 2 games. |
| [GameStop/onn. (Walmart) microSD Express Card (EX Marked)](https://switch2-compat.web-tools-box.com/samsung-p9-microsd-express/) | `GREEN` VERIFIED microSD EXPRESS ('EX' REQUIRED) | 800 / 400 MB/s | Varies | Retail-branded microSD Express cards carrying the official SD 7.1 'EX' mark work natively on Nintendo Switch 2 for game installs. Compare street price against Samsung P9/SanDisk/Lexar PLAY PRO for warranty & availability. |

## 3. Verified `60W+ (20V/3A)` USB-PD Power Banks & GaN Chargers

Comparison: [Anker 737 (140W, 86.4Wh) vs. INIU P63 (100W, 91Wh, 392g)](https://switch2-compat.web-tools-box.com/anker-737-vs-iniu-100w-switch-2-power-bank/)

| Power Accessory | Model | Max Single-Port | Battery Wh | Price | Switch 2 20V/3A & Multi-Port Behavior |
|---|---|---|---|---|---|
| [Anker Prime 20,000mAh Power Bank (200W Total/100W Single-Port)](https://switch2-compat.web-tools-box.com/anker-prime-20000-200w/) | `A1336` | 100W | 72.0 Wh | $119–$129 | Dual independent 100W USB-C rails allow powering Switch 2 in TV Docked Mode (60W) AND fast-charging a second device simultaneously without dropping below 20V/3A. |
| [Anker 737 Power Bank (PowerCore 24K · 140W PD 3.1)](https://switch2-compat.web-tools-box.com/anker-737-power-bank-24k/) | `A1289` | 140W | 86.4 Wh | $99–$109 | Includes a 140W E-marked USB-C cable in the box so Switch 2 immediately negotiates clean 20V/3A power without cable bottlenecks. |
| [INIU 100W 25,000mAh Power Bank (P63-E1 Compact)](https://switch2-compat.web-tools-box.com/iniu-100w-25000-p63/) | `P63-E1` | 100W | 91.0 Wh | $59–$69 | Delivers full 20V/3A (60W) and 20V/5A (100W) rails from USB-C1; compact 392g weight is nearly 240g lighter than the Anker 737 while holding MORE energy (91 Wh). |
| [UGREEN Nexode 100W 4-Port GaN USB-C Wall Charger](https://switch2-compat.web-tools-box.com/ugreen-nexode-100w-gan-charger/) | `CD226/X757` | 100W | Wall AC | $45–$55 | CRITICAL MULTI-PORT WIN: When powering a Switch 2 dock on USB-C1 AND a phone/controller on USB-C2, Nexode 100W holds 65W (20V/3.25A) on C1—preventing the black-screen brownouts that plague 65W multi-port bricks! |
| [Baseus Blade HD 100W 20,000mAh Ultra-Slim Power Bank](https://switch2-compat.web-tools-box.com/baseus-blade-hd-100w/) | `PPBLD100HD` | 100W | 74.0 Wh | $69–$79 | 18mm ultra-flat laptop-style profile slides neatly into slim Switch 2 hard-shell travel cases and airplane seatback pockets. |

## 4. Switch 2 AAA & Game-Key Card Install Footprints (vs. ~232 GiB Usable Internal)

| Game Title | Tier | Install Size | Packaging & Download Note |
|---|---|---|---|
| **Final Fantasy VII Remake Intergrade** | `AAA` | 92.0 GB | 90.4–95 GB · Physical uses Game-Key Card (full download required) |
| **Split Fiction** | `AAA` | 71.0 GB | 69.2–73 GB · One of the largest Switch 2 launch-era downloads |
| **Cyberpunk 2077: Ultimate Edition** | `AAA` | 60.0 GB | 56.8–64 GB · Base game + Phantom Liberty expansion |
| **Street Fighter 6 (Years 1–2 Edition)** | `AAA` | 49.0 GB | 48.8–50 GB · Game-Key Card/digital full install |
| **Elden Ring: Tarnished Edition** | `AAA` | 41.0 GB | ~41 GB · Full Switch 2 port + Shadow of the Erdtree content |
| **Zelda: Breath of the Wild – Switch 2 Edition** | `NINTENDO` | 24.1 GB | 24.1 GB · Includes Switch 2 4K/60Hz upgrade pack |
| **Mario Kart World** | `NINTENDO` | 23.4 GB | 21.9–23.4 GB · Flagship open-world Switch 2 racer |
| **Hogwarts Legacy (Switch 2 Edition)** | `AAA` | 23.1 GB | ~23.1 GB · Upgraded Switch 2 textures & lighting |
| **Zelda: Tears of the Kingdom – Switch 2 Edition** | `NINTENDO` | 20.1 GB | 19.9–20.1 GB · Base title + Switch 2 upgrade pack |
| **Super Smash Bros. Ultimate + All DLC (BC)** | `NINTENDO` | 17.5 GB | ~17.5 GB · Switch 1 backward-compatible install on Switch 2 |
| **Metroid Prime 4: Beyond – Switch 2 Edition** | `NINTENDO` | 16.0 GB | ~15–18 GB est. · 4K 60Hz/1080p 120Hz mouse-mode title |
| **Hades II (Switch 2 Console Edition)** | `INDIE` | 10.5 GB | ~10.5 GB · 120Hz handheld & docked rogue-like |
| **Donkey Kong Bananza** | `NINTENDO` | 9.0 GB | 8.5–9.0 GB · Highly compressed Nintendo first-party platformer |
| **Kirby & the Forgotten Land – Switch 2 Edition** | `NINTENDO` | 11.2 GB | ~11.2 GB · Base game + Star-Crossed World upgrade |
| **Pokémon Legends: Z-A – Switch 2 Edition** | `NINTENDO` | 10.0 GB | ~10 GB · Switch 2 resolution & framerate patch |
| **10× Indie Classics (Silksong, Balatro, Celeste, etc.)** | `INDIE` | 18.0 GB | ~18 GB combined · Typical travel indie rotation |

## License

MIT License. Independent hardware testing & specification reference; not affiliated with or endorsed by Nintendo Co., Ltd. Last synced: `2026-12-22`.
