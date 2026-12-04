# LinkoArts build

**English** · [Русский](README.ru.md)

**A build of Darner (the new name of VIctory-NVIDIA) for ordinary PCs: NVIDIA cards with 8 GB, and AMD cards from build 0.21. Its own launcher picks the settings for your PC.**

Latest release: **test build 0.20** (2026-12-04) and **LinkoArts Launcher 0.4.1**. In the works: build **0.21** and launcher **0.4.2**.

![license](https://img.shields.io/badge/license-GPL--3.0--or--later-blue)
![build](https://img.shields.io/badge/build-0.20%20test-orange)
![launcher](https://img.shields.io/badge/launcher-0.4.1-6f42c1)
![gpu](https://img.shields.io/badge/GPU-NVIDIA%20RTX%208%20GB%20·%20AMD%20from%200.21-76b900)
![os](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078d4)

This is a runner: a compatibility layer that starts **your own copy** of a game made for Xbox
Series (build 1.0.2.1). The game, its files and NVIDIA's files are not here and never will be. The
project is not affiliated with or endorsed by the game's developer or publisher, NVIDIA or AMD.

---

## Getting started

1. Download **`LinkoArts-Launcher.exe`** from the release named **LinkoArts Launcher** on the
   [Releases](../../releases) page and run it. Nothing to install.
2. Our build's **Overview** tab has a step-by-step guide: install the build, show where the game
   is, get NVIDIA's files, set the page file, prepare the shaders. Below it, "Something does not
   work?" answers the common questions.
3. On the **Mode** tab pick the set marked "Suits your PC" and press **Play**.

**You need:**

- Windows 10 or 11 x64. On Windows 10 the runner fetches Microsoft's Direct3D 12 by itself on the
  first start, about 22 MB.
- An NVIDIA RTX card with 8 GB (DLSS; frame generation on RTX 40 and newer) or, from build 0.21,
  an AMD Radeon. On AMD it is known to run for one player so far, see below.
- 32 GB of RAM, or 16 GB and a 40 GB page file on an SSD.
- A CPU with AVX2 and the game on an SSD.

**Controls** — as GTA V on a PC: `W A S D` to walk, the mouse to look, `Shift` to run, `Space` to
jump, `F` to get in a car, `E` for action. The mouse is captured from the start, `F9` lets it go.
`F1` is the settings menu, `F3` the frame panel, `F6` / `F5` turn frame generation on and off.
Every key can be rebound in the launcher.

Without the launcher: download `LinkoArts-build.zip` from the build's release, unpack it **whole**
into the game's folder, run "Подготовка шейдеров (один раз).cmd" (prepare the shaders) once, then
"Играть.cmd" (play). Details: [linkoarts/HOW-TO-RUN.en.md](linkoarts/HOW-TO-RUN.en.md).

---

## What to expect (honestly)

All figures are real frames measured on one PC: RTX 4060 8 GB, Ryzen 5 7500F, 32 GB, Windows 11.

| What | Frames a second |
|---|---|
| 0.20, a busy street, one save, DLSS balanced + frame generation 2x | **15-21 real**, about twice that on screen |
| 0.18, the same place and settings | 16-22: the same |
| 0.10-0.17, the dock by script, DLSS balanced, no frame generation | **24-25** |

- **0.20 is not faster than 0.18, but lighter on the PC.** The CPU prepares a frame in 16-20 ms
  instead of 22-29, and with frame generation 2x the video memory never overflows (0.18 had 4,458
  NVIDIA warnings in one run).
- **The limit.** On the street the RTX 4060 is busy 94 % of the time: 41 ms of card work in a
  50 ms frame. No build has 30 real frames in the open world on a card like this today; more than
  30 on screen comes only from frame generation.
- **The first 1-3 minutes** after new shaders can dip and freeze for up to 20 seconds while the
  driver builds its pipelines. Then it is smoother.
- **AMD.** A player's first report: RX 6600 XT 8 GB, Ryzen 5 5500, build 0.20. The game runs, but
  after a few minutes the video memory overflowed: with 8 GB AMD gives the game about 5.7-6.7 GB,
  less than NVIDIA, and 0.20's memory settings are made for NVIDIA. Frames fell to 6-12. 0.21 has
  memory settings of its own for AMD; how much they help is not known yet.

---

## What is new

### 0.21 — in the works, not released

- **Darner of 3-4 December, 172 changes:**
  - five shader translation optimisations: on its authors' RTX 2080 Ti the card's work went from
    51.2 to 46.4 ms a frame;
  - NVIDIA Reflex;
  - an old pipeline library of another build no longer slows the preparation.
- **The game's own graphics:** as the game has them, High, Medium, Low, Lowest. These are the
  game's own quality settings (how far models reach, small objects, shadows, volumetric light,
  trees, grass), set in memory at the start; the game's files are not changed.
  - From lobomfz/VIctory-xmem through hingeowl (Darner).
  - The presets' author measured 28 / 35 / 36 / 40 / 45 fps on a 16 GB AMD card.
- **Small textures packed on NVIDIA:** about 2.4 GB of video memory to spare by Darner's
  measurement.
- **Memory settings of their own for AMD and Intel cards.**
- **Launcher 0.4.2:**
  - tells NVIDIA, AMD and Intel apart;
  - shows "Recommended for your PC" (a set and the game's graphics) with "Apply".

0.21 is not measured on our PC yet. It comes out after the test runs, with honest figures.

### 0.20 — 2026-12-04

- The base is Darner, VIctory-NVIDIA's new name: about 680 of its changes, all of ours carried
  over.
- The mouse is captured from the start.
- Frame generation keeps room in video memory on 8 GB cards.
- Two settings the base turned off itself are gone:
  - `UAV_FOLD` — a crash after a few minutes;
  - `AMBIENT_SPECULAR` — cars wholly green or purple.
- A fast texture hash from ProjectLeonida/mandy.

Earlier builds and their measurements are on the [Releases](../../releases) page; a chart of
builds 0.4-0.17 at the dock: [docs/linkoarts/fps.en.svg](docs/linkoarts/fps.en.svg).

---

## What is different from the base

| | |
|---|---|
| **A runner name of its own** | NVIDIA's driver has a ready profile of another game for a file named `victory.exe`; under it every frame waited 8-10 ms. Our runner is `LinkoArts-VI.exe`: a present takes 0.4 ms. |
| **Mouse and keyboard** | GTA V's layout, the mouse captured from the start and turning the camera without stops, `F5` / `F6` for frame generation. |
| **Memory for 8 GB** | Room for frame generation, the textures' share, textures with no room on the card kept in the PC's memory, settings of their own for AMD (0.21). |
| **Windows 10** | The runner fetches Microsoft's Direct3D 12 itself; otherwise the game closes at the start. |
| **One launch table** | `linkoarts/linkoarts.json`: the same settings for the launcher and the `.cmd` files, by video memory, the card's maker and the game's graphics. |
| **Taken from other forks** | Memory work from foxhound 0.8.3, the texture hash from mandy, changes from VIctory-Turing and Leila. |

Every change, with measurements and where its code comes from:
[linkoarts/CHANGES.txt](linkoarts/CHANGES.txt) (in Russian).

---

## LinkoArts Launcher

- Downloads the build and checks it by the SHA-256 GitHub reports. Updates the build and itself.
- **Mode:**
  - ready-made sets for different hardware, with the one that suits your PC marked;
  - DLSS, frame generation, the game's graphics (0.4.2), shadows, a frame cap.
- **Controls:** ready layouts and every key on its own, for our build only.
- **Overview:** a step-by-step guide and answers to common problems, the page file click by click
  among them.
- Prepares the shaders with the same settings the game runs with. Fetches NVIDIA's files from
  NVIDIA's own GitHub at a button.
- Saves: export and import as ZIP, checkpoints.

The exe is not signed: Windows may ask before it runs, and Windows Defender sometimes deletes an
update by mistake. Then download the launcher by hand from the releases page.

The launcher is a fork of [VILauncher](https://github.com/dazacode/vilauncher) (GPL-3.0-or-later),
made with its author's permission. Its source is the [`launcher`](../../tree/launcher) branch;
GitHub Actions builds the releases.

---

## How it is checked

- **Measuring.** One PC (RTX 4060 8 GB, Ryzen 5 7500F, 32 GB, Windows 11), one save or scripted
  scene, figures from the runner's logs. A gain counts only when it repeats.
- **Building.** GitHub Actions compiles and tests the runner and the launcher, not the author's
  PC.
- **Screenshots.** There are no screenshots of the game in the repository, by the project's rule
  ([docs/asset-policy.md](docs/asset-policy.md)).

---

## Build it yourself

The release archive has the runner: GitHub Actions builds it from the tag
(`.github/workflows/runner.yml`). To build it yourself (Rust, the version pinned in
`rust-toolchain.toml`, and MSVC build tools with the Windows SDK):

```powershell
cargo build --release --locked -p darner
```

That gives `target\release\darner.exe`. Put it as `linkoarts\runner\LinkoArts-VI.exe` (the name
matters, see above) beside `vcruntime140.dll`, and the `linkoarts` folder is the same package as
the release's.

---

## What is where

| Where | What |
|---|---|
| `linkoarts/` | the build's package: the launch table, `.cmd` files, scripts, guides, the list of changes |
| `crates/`, `apps/`, `xtask/` | the runner's source: Darner with our changes |
| branch `main` | the latest state: now the work on 0.21 |
| branch [`darner`](../../tree/darner) | the same; GitHub compiles and tests it on every push |
| branch [`launcher`](../../tree/launcher) | LinkoArts Launcher's source (a history of its own) |
| branches `next`, `rc-*` | earlier builds on VIctory-NVIDIA, kept for history |
| tags `v0.NN`, `launcher-vX.Y.Z` | the build's and the launcher's releases |

---

## Credits and license

Nearly all the work here is that of the projects this build stands on:

- **VIctory** — Marvisak and contributors: the loader, the runtime services, the Direct3D 12
  layer, shader translation.
- **VIctory-NVIDIA, now Darner** — trustno1-coder (TrustNo1) and contributors; the foxhound line
  (readmet3xt-lab): DLSS, frame generation, the settings menu.
- **Changes from other forks:**
  - ProjectLeonida/mandy;
  - lobomfz/VIctory-xmem, hingeowl, ToLIManl/VIctory-Hydra — the game's graphics settings, 0.21;
  - AirKyzzZ/VIctory-Turing, tshadofr/Leila;
  - codec-d/cool_fox, Belobug, DexNom, fxceless.

  Each is named in the commit history and in [linkoarts/CHANGES.txt](linkoarts/CHANGES.txt).

LinkoArts build adds 8 GB settings, runner changes, the launcher and documentation in Russian.

- **License:** **GPL-3.0-or-later**, as VIctory's ([LICENSE](LICENSE)).
- **NVIDIA's libraries** (DLSS, Streamline) are not in the repository or the archives: a script or
  the launcher fetches them from NVIDIA's own GitHub.
- **The game is not here:** no files, code or material of it. You need your own copy.
