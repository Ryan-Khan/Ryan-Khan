<p align="center">
  <a href="https://ryan-khan.github.io/">
    <img src="assets/hero.png" alt="Ryanudeen Khan — Embedded Firmware, DSP, Games & Web Systems" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://ryan-khan.github.io/"><img src="https://img.shields.io/badge/LIVE%20PORTFOLIO-ryan--khan.github.io-a05226?style=for-the-badge&labelColor=173a2b" alt="Live Portfolio" /></a>
  <a href="https://brickway.embarko.app/"><img src="https://img.shields.io/badge/PLAY-BRICKWAY-173a2b?style=for-the-badge&labelColor=0f241b" alt="Play BRICKWAY" /></a>
  <a href="https://ryan-khan.github.io/aharvana-website/"><img src="https://img.shields.io/badge/CLIENT%20SITE-AHARVANA-173a2b?style=for-the-badge&labelColor=0f241b" alt="AHARVANA Live" /></a>
  <a href="https://jeedex.vercel.app"><img src="https://img.shields.io/badge/LIVE%20APP-JEEdex-173a2b?style=for-the-badge&labelColor=0f241b" alt="JEEdex Live" /></a>
  <a href="mailto:ryanromiet@gmail.com"><img src="https://img.shields.io/badge/EMAIL-ryanromiet%40gmail.com-a05226?style=for-the-badge&labelColor=173a2b" alt="Email" /></a>
</p>

<p align="center">
  <img src="assets/kpi.png" alt="322 Public Commits, 104 Published Releases, 307 Version Tags, 3 Live Apps" width="100%" />
</p>

---

### `01 //` Selected Engineering Highlights

#### 🟧 **[BRICKWAY](https://github.com/Ryan-Khan/BRICKWAY)** — `TOP FLAGSHIP` · `v0.227 | Gate 19` · `239 commits` · `227 tags` · [Play Live ↗](https://brickway.embarko.app/)
Hackathon-born **3D browser open-world driving & adventure game** built across sustained 10–12 hour deep-focus sessions. Features a continuous airport journey (`BW019` → `FUNLUND`), Midtown driving with traffic signals, walk-in shops with 3D items, voiced opening, clamshell flip-phone UI (`Tigger 95`), GitHub Milestones roadmap, automated regression suites, local `v0.239` headless `.cjs` test harnesses, and a native **C++17 / SDL3 / OpenGL** handheld port.

#### 🟩 **[Kela-OS](https://github.com/Ryan-Khan/Kela-OS)** — `EMBEDDED HARDWARE` · `Nokia 2660 Flip (TA-1480)` · `C 720.6 KB`
RAM-resident dual-display operating interface for the commercial **Nokia 2660 Flip** (Unisoc T107 / `UMS9117`, `SC2720` PMIC) leaving factory firmware untouched. Drives inner `240×320 GC9307` + outer `128×160 GC9104` **SPI displays** with zero-flash flip switching (`SLPOUT` wait, SPI drain) and `GPIO 45` lid polarity; verified `PD_CA7_TOP` deep sleep with **VFPv4 register save/restore** so MP3 decoding survives wake cleanly; `SC2720 RTC` + `EIC1` wake; unused LDO rail gating; and a `GPIO 114` speaker PA limiter (~600 Hz HPF + AGC + soft-knee ceiling) preventing Class-D battery brownouts.

| Project | Focus | Stack | Highlights | Links |
| --- | --- | --- | --- | --- |
| **[reel-lens](https://github.com/Ryan-Khan/reel-lens)** `v6.0.0` | **DSP & Polyglot** | `Rust` `Go` `C11` `FFmpeg` `Python` `Node 22` | Zero-API-key 6-engine video analyzer: 12-thread Rust DSP (`χ²` cuts, 3-band crossover), Go HTTP/2 & goroutine pool, C11 `dHash64`/`popcount`, FFT BPM/beat-sync & offline dashboard | [Repo ↗](https://github.com/Ryan-Khan/reel-lens) |
| **[aharvana-website](https://github.com/Ryan-Khan/aharvana-website)** `v1.33.0` | **Client Web App** | `JS` `Three.js` `PWA` `Python` | Bilingual `EN ↔ தமிழ்` storefront (**40 releases**), 4-tier GPU/RAM profiler, thermal FPS governor, 14-device Python auditor & baked GPU WebP map atlas (`index.html -53.3%`) | [Live ↗](https://ryan-khan.github.io/aharvana-website/) · [Repo ↗](https://github.com/Ryan-Khan/aharvana-website) |
| **[R36S](https://github.com/Ryan-Khan/R36S)** `ry@nOS 4.1` | **Embedded Linux** | `C++17` `SDL3` `CMake` `Clang/LLD` | `640×480` handheld launcher cross-compiled for `armhf` Linux with isolated sysroot; **45/45 host checks pass** *(hardware test pending)* | [Repo ↗](https://github.com/Ryan-Khan/R36S) |
| **[JEEdex](https://github.com/Ryan-Khan/JEEdex)** `v8.8` | **EdTech PWA** | `React` `PWA` `Web Workers` | Peer-used study planner (**38 releases**) with dedicated timer workers, offline fallback & scoped `2002–2026` marks research report | [Live ↗](https://jeedex.vercel.app) · [Repo ↗](https://github.com/Ryan-Khan/JEEdex) |

> **Hardware & Systems Lab** *(experimental / local builds)*: `ryanka-os` (`ryanka-splash.c` `/dev/fb0` C boot bar on Allwinner A33) · `tigger-refs` (`SC2720` Linux driver study) · `r36s-arkos` (SD backup/flash & panel switcher) · `brickway-r36s` (C++17/SDL3/OpenGL port) · `kennel-win95` (USB skin deployer) · **[LiMac (R5)](https://github.com/Ryan-Khan/LiMac)** (Ubuntu GNOME Shell 50 / Wayland).  
> *Private firmware dumps, USB loaders, and backups are intentionally excluded. Exploratory forks (`Convx`, `WacOS`, `WacOS1`) are not claimed as original work.*

---

<p align="center">
  <img src="assets/timeline.png" alt="Engineering Journey: Grades 2-4 Robotics Kits, Arduino Uno, Grade 6 Win 11 on iMac, Repairs & CFW, Shipping Systems" width="100%" />
</p>

### `02 //` Technical Toolkit
![C](https://img.shields.io/badge/C-173a2b?style=flat-square&logo=c&logoColor=white)
![C++17](https://img.shields.io/badge/C++17-173a2b?style=flat-square&logo=cplusplus&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-a05226?style=flat-square&logo=rust&logoColor=white)
![Go](https://img.shields.io/badge/Go-173a2b?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python%203-173a2b?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-a05226?style=flat-square&logo=javascript&logoColor=white)
![SDL3](https://img.shields.io/badge/SDL3-173a2b?style=flat-square)
![CMake](https://img.shields.io/badge/CMake%20%2F%20Clang-173a2b?style=flat-square&logo=cmake&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-173a2b?style=flat-square&logo=threedotjs&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg%208-a05226?style=flat-square&logo=ffmpeg&logoColor=white)
![Linux](https://img.shields.io/badge/Linux%20%2F%20Wayland-173a2b?style=flat-square&logo=linux&logoColor=white)

<p align="center">
  <img src="assets/beyond.png" alt="Beyond the Workbench: Football with Manikandan Sir, Badminton, Table Tennis, Pickleball, Swimming, Cricket" width="100%" />
</p>

<p align="center">
  <sub>Interactive version with project filters &amp; Monocraft typography: <a href="https://ryan-khan.github.io/"><strong>ryan-khan.github.io</strong></a> &middot; <a href="mailto:ryanromiet@gmail.com">ryanromiet@gmail.com</a></sub>
</p>
