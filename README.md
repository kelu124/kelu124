<div align="center">

### Hi there 👋 I'm LJ, aka Kelu Ghosh

**Open-source ultrasound hardware · retro-engineering · futures-gazing**

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0e76a8?style=flat-square&logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/lucjonveaux)
[![Hackaday](https://img.shields.io/badge/-Hackaday-1a1a1a?style=flat-square&logo=hackaday&logoColor=white)](https://hackaday.io/kelu124)
[![Substack](https://img.shields.io/badge/-Substack-ff6719?style=flat-square&logo=substack&logoColor=white)](https://substack.kghosh.me/)
[![Website](https://img.shields.io/badge/-KGhosh.me-555?style=flat-square&logo=About.me&logoColor=white)](https://kghosh.me/)
[![Matrix chat](https://img.shields.io/badge/-%23un0rick--general-000000?style=flat-square&logo=matrix&logoColor=white)](https://app.element.io/#/room/#un0rick-general:matrix.org)

[![Website: un0rick.cc](https://img.shields.io/badge/website-un0rick.cc-green?style=flat-square)](https://un0rick.cc)
[![Documentation: pic0rick](https://img.shields.io/badge/documentation-pic0rick-green?style=flat-square)](https://un0rick.cc/pic0rick)
[![Email: kelu@un0rick.cc](https://img.shields.io/badge/email-kelu%40un0rick.cc-informational?style=flat-square)](mailto:kelu@un0rick.cc)
[![OSII Matrix](https://img.shields.io/badge/OSII-Matrix-black?style=flat-square&logo=matrix)](https://matrix.to/#/#osii-ultrasound:matrix.org)
[![Buy on Tindie](https://img.shields.io/badge/Tindie-store-17aeb9?style=flat-square)](https://www.tindie.com/stores/kelu124/)

[![pic0rick OSHWA FR000023](https://img.shields.io/badge/pic0rick%20OSHW-FR000023-blue?style=flat-square)](https://certification.oshwa.org/fr000023.html)
[![pic0rick firmware build](https://img.shields.io/github/actions/workflow/status/kelu124/pic0rick/firmware.yml?branch=main&style=flat-square&label=pic0rick%20build)](https://github.com/kelu124/pic0rick/actions/workflows/firmware.yml)
[![pic0rick latest firmware](https://img.shields.io/github/v/release/kelu124/pic0rick?style=flat-square&label=pic0rick%20firmware)](https://github.com/kelu124/pic0rick/releases/latest)
[![pic0rick last commit](https://img.shields.io/github/last-commit/kelu124/pic0rick?style=flat-square&label=pic0rick%20last%20commit)](https://github.com/kelu124/pic0rick/commits/main)

</div>

---

### 😄 About me

- 💬 I'm into
  - **open source, especially hardware**: cofounder of the echOpen association in 2014, and since then promoting open-source ultrasound hardware to give affordable, accessible tools to students and researchers
  - retroengineering, and understanding how stuff works
  - futures-gazing
  - learning (big fan of MOOCs too =)
- 👯 Looking to collaborate on open projects, AI/LLMs, ultrasound stuff. You'll see my repos ;)
- 🌱 I got back into coding in... the early 90s, testing BASIC on the Apple ][ my father used to write his thesis. Since then I've tested a few languages and broken a few things, but hopefully built more.

| | |
|---|---|
| ⚡ Ultrasound pages | [un0rick.cc](http://un0rick.cc/) |
| 💥 Blowing stuff up | [hackaday.io/kelu124](https://hackaday.io/kelu124) |
| 📰 Substack (futurism) | [substack.kghosh.me](https://substack.kghosh.me/) |
| 🏫 Poor-quality papers | [ResearchGate](https://www.researchgate.net/profile/Luc-Jonveaux) |
| 🎲 Fun stuff | [KGhosh.me](https://kghosh.me/) |

---

### 🔊 Ultrasound hardware

> Latest stable release: **[pic0rick](https://github.com/kelu124/pic0rick/)** ⭐ 125, an rp2040-based pulse-echo acquisition board.

**In the works**

- **[ultr4rick](https://github.com/kelu124/ultr4rick)** - The higher-power successor to pic0rick: RP2350B, 60 MS/s ADC, bipolar HV pulser, 8-channel HV mux, on-board envelope detection
- **[rp569](https://github.com/kelu124/rp569)** - An RP2350B paired with a WCH CH569W to stream high-speed acquisitions to the host over USB 3.0 (v1.0 routed, JLCPCB files ready, firmware untested on hardware)
- **[rp417](https://github.com/kelu124/rp417)** - A 6-layer test bench for the WCH CH32H417 (USB3, DVP capture from a 65 MS/s ADC, SDIO), supervised by an RP2350 that powers, flashes and pokes it for automated tests (rev A schematic + draft layout)
- **[minus](https://github.com/kelu124/minus)** - A minimal, single-channel, low-cost pulse-echo platform, designed as a conference-workshop badge: RP2354A + PIC32AK (on-chip ADC at ~25 Msps), working v1.1 prototype with datasheet and Python lib, OSHWA certified FR000032 ;)
- **[wulrick](https://github.com/kelu124/wulrick)** - Side-by-side technical comparison of pic0rick and ETH Zurich's WULPUS wearable probe
- **[piezOpen](https://github.com/kelu124/piezOpen)** - Literature review for building ultrasound transducers, to make your own immersion piezos (1-10 MHz, single elements and arrays): 60+ papers boiled down to one-pagers, a materials tracker and build guides. First build still to come ;)
- **[rpDoppler](https://github.com/kelu124/rpDoppler)** - Documenting the requirements for ultrasound Doppler, pulsed (PW) and continuous wave (CW), as a future complement to pic0rick: 17 sources analysed so far, no hardware yet

**Software & libraries**

- **[pyusbus](https://github.com/kelu124/pyusbus)** ⭐ 31 - Python APIs for USB ultrasound probes
- **[us_rf_processing](https://github.com/kelu124/us_rf_processing)** ⭐ 31 - B-mode ultrasound image reconstruction from RF data
- **[openultrasoundprojects](https://github.com/kelu124/openultrasoundprojects)** ⭐ 27 - Curated collection of open-source ultrasound projects
- **[pyUProbe1](https://github.com/kelu124/pyUProbe1)** - Python library for uProbe-1 ultrasound probe acquisitions
- **[device_datasheet_template](https://github.com/kelu124/device_datasheet_template)** - Common test methodology and LaTeX datasheet skeleton for pulse-echo boards, so they all get measured the same way

<details>
<summary><b>🕰️ Past devices</b> (not maintained anymore)</summary>

| Board | What it was |
|---|---|
| **[murgen-dev-kit](https://github.com/kelu124/murgen-dev-kit)** ⭐ 310 | The initial BeagleBone board |
| **[echomods](https://github.com/kelu124/echomods/)** ⭐ 470 | Ultrasound processing modules |
| **[un0rick](https://github.com/kelu124/un0rick)** ⭐ 177 | The first FPGA board, ice40 + Raspberry Pi: large and efficient |
| **[lit3rick](https://github.com/kelu124/lit3rick/)** ⭐ 48 | Its smaller successor, and the [lit3-32](https://github.com/kelu124/lit3rick/tree/lit3-32) variant with more gain |
| **[0xa5eded](https://github.com/kelu124/0xa5eded)** | A fast rp2040 acquisition board |
| **[bomanz](https://github.com/kelu124/bomanz)** ⭐ 22 | High-speed Raspberry Pi HAT for data acquisition |
| **[PMOD_rp2040](https://github.com/kelu124/PMOD_rp2040)** | Signal acquisition and transmission modules, PMOD standard |

And plenty of other stuff: [AD8332 dev board](https://github.com/kelu124/AD8332-devboard), [FT600 PMOD](https://github.com/kelu124/ft600), [HV9150 HV source](https://github.com/kelu124/HV9150DevKit), [DAC2932](https://github.com/kelu124/DAC2932), [MAX14866 HV switch](https://github.com/kelu124/max14866), [ADC08200 PMOD](https://github.com/kelu124/ADC08200-PMOD)...

Software for these: **[python-usb-un0rick](https://github.com/kelu124/python-usb-un0rick)** and **[pyUn0-lib](https://github.com/kelu124/pyUn0-lib)**.

</details>

**🚧 Backlog**

- A [PIC32A](https://github.com/kelu124/pic32arick) ultrasound board ;)
- A [rp2040/FT600 board](https://github.com/kelu124/oshmri/tree/main/hardware/13.FT600/v0.4)

---

### ✅ OSHWA-certified open hardware

Designs certified by the [Open Source Hardware Association](https://certification.oshwa.org/):

<!-- OSHWA:START -->
| Project | OSHWA UID | Certified | Hardware licence |
|---|---|---|---|
| **[minUS - low cost pic32/rp2354 pulse-echo](https://github.com/kelu124/minus)** | [FR000032](https://certification.oshwa.org/fr000032.html) | 2026-11-20 | TAPR |
| **[pic0rick](https://github.com/kelu124/pic0rick/)** | [FR000023](https://certification.oshwa.org/fr000023.html) | 2024-10-21 | TAPR |
| **[daq0rick](https://github.com/kelu124/0xa5eded)** | [FR000022](https://certification.oshwa.org/fr000022.html) | 2024-10-11 | TAPR |
| **[MAX14866 devkit](https://github.com/kelu124/max14866)** | [FR000014](https://certification.oshwa.org/fr000014.html) | 2021-04-02 | CERN |
| **[FT600-breakout](https://github.com/kelu124/ft600)** | [FR000015](https://certification.oshwa.org/fr000015.html) | 2021-04-02 | CERN |
| **[lit3-32 ultrasound board](https://github.com/kelu124/lit3rick/tree/lit3-32)** | [FR000016](https://certification.oshwa.org/fr000016.html) | 2021-04-02 | TAPR |
| **[lit3rick](https://github.com/kelu124/lit3rick)** | [FR000006](https://certification.oshwa.org/fr000006.html) | 2019-01-13 | TAPR |
| **[un0rick - ultrasound imaging development platform](https://github.com/kelu124/un0rick)** | [FR000005](https://certification.oshwa.org/fr000005.html) | 2018-03-07 | TAPR |
<!-- OSHWA:END -->

---

### 🧪 Experimental, FPGA & AI

- **[awesome-latticeFPGAs](https://github.com/kelu124/awesome-latticeFPGAs)** ⭐ 369 - Curated list of Lattice FPGA boards using open tools
- **[lattice-verilog-projects](https://github.com/kelu124/lattice-verilog-projects)** - Knowledge base of 200+ reusable open gateware cores for ULX3S and other Lattice boards ([website](https://kelu124.github.io/lattice-verilog-projects/))
- **[frugalai-challenge_pico](https://github.com/kelu124/frugalai-challenge_pico)** - TinyML inference on the RP2040 microcontroller
- **[Futures](https://github.com/kelu124/Futures)** - Substack newsletter link management and analysis
- **[ultrasound-patents](https://github.com/kelu124/ultrasound-patents)** - Mining and analysis of ultrasound technology patents

**🤖 Experiments with Claude**

- **[E32Mud](https://github.com/kelu124/E32Mud)** - An ESP32 MUD to play on a portal, nice HTML page, for a persisting world served on WiFi by the ESP32
- **[ESP32C6_PlanesFeed](https://github.com/kelu124/ESP32C6_PlanesFeed)** - The three planes closest overhead, live on a tiny ESP32-C6 LCD board: routes, a mini radar, one button to flip through it all
- **[inky-frame](https://github.com/kelu124/inky-frame)** - My fork of Pimoroni's Inky Frame, with an SD photo frame added to the ePaper display ;)

**🦞 Experiments with NanoClaw**

- **[OrmuzOsint](https://github.com/kelu124/OrmuzOsint)** - OSINT toolkit for detecting dark vessels in the Strait of Hormuz using Sentinel-1 SAR and AIS fusion
- **[learn-bangla](https://github.com/kelu124/learn-bangla)** - Bengali sentence dataset and interactive flashcard practice site
- **[Resume_RDF_update](https://github.com/kelu124/Resume_RDF_update)** - Convert CVs into structured RDF/OWL knowledge graphs using the ResumeRDF ontology

The whole list is at [Clawd](https://github.com/stars/kelu124/lists/clawd).

---

### 🎲 Fun

- **[barcodebattler](https://github.com/kelu124/barcodebattler)** - BarClode Battler, a browser remake of the 1991 Barcode Battler II: scan any barcode, get a card, fight ([play](https://kelu124.github.io/barcodebattler/))
- **[pikl](https://github.com/kelu124/pikl)** - Pickomino rules, strategies and Monte Carlo simulations ([live simulation](https://kelu124.github.io/pikl/))
- **[5mins](https://github.com/kelu124/5mins)** - Why you always seem to wait longer at the bus stop than the average interval: the inspection paradox, simulated ([live](https://kelu124.github.io/5mins/))
- **[8x8_mapper](https://github.com/kelu124/8x8_mapper)** - Extracting 8x8 sprites from sprite sheets for pixel-art projects

---

### 📚 Papers & publications

<!-- PAPERS:START -->
**Papers, preprints & reports**

- 2026 · **[Accelerating the Transition to Green Building Neighbourhoods: A New Decision Support Platform](https://doi.org/10.66408/abc2.2026.23)** · *ABC2: Journal of Architecture, Building, Construction, and Cities* · with 10 co-authors
- 2026 · **[Placemaking Maptivity: A Serious Game to Facilitate Sustainable Urban Planning](https://doi.org/10.3390/su18157746)** · *Sustainability* · with 3 co-authors
- 2024 · **[A rp2040-based ultrasound pulse-echo acquisition device](https://doi.org/10.5281/zenodo.10968503)** · *Zenodo*
- 2024 · **[Interview: Ultrasound pulse-echo device](https://doi.org/10.59350/mxgjr-rb704)** · *Front Matter*
- 2024 · **[Using Generative AI to accelerate Green Building Neighbourhoods assessments using the ISO 37100 series and LLMs.](https://doi.org/10.5281/zenodo.14216012)** · *Zenodo*
- 2024 · **[Using Large Language Models for a standard assessment mapping for sustainable communities](https://doi.org/10.48550/arxiv.2411.00208)** · *arXiv*
- 2022 · **[Review of Current Simple Ultrasound Hardware Considerations, Designs, and Processing Opportunities](https://doi.org/10.5334/joh.28)** · *Journal of Open Hardware* · with 4 co-authors
- 2021 · **[An opensource max14866 development board](https://doi.org/10.5281/zenodo.5792251)** · *Zenodo*
- 2021 · **[lit3rick: an up5k ultrasound pulse-echo device](https://doi.org/10.5281/zenodo.5792244)** · *Zenodo*
- 2021 · **[pyusbus: opening usb ultrasound probes](https://doi.org/10.5281/zenodo.5792255)** · *Zenodo*
- 2019 · **[un0rick : open-source fpga board for single element ultrasound imaging](https://doi.org/10.5281/zenodo.3364558)** · *Zenodo*
- 2017 · **[Arduino-Like Development Kit for Single-Element Ultrasound Imaging](https://doi.org/10.5334/joh.2)** · *Journal of Open Hardware*

<details>
<summary><b>Software & datasets with a DOI</b> (6)</summary>

- 2026 · **[Placemaking Maptivity: How-to-Play Pack](https://doi.org/10.5281/zenodo.20691228)** · *Zenodo* · with 3 co-authors
- 2025 · **[GBN Health resilience Knowledge Graph (T3.5)](https://doi.org/10.5281/zenodo.15209674)** · *Zenodo*
- 2025 · **[PROBONO Knowledge Assistant](https://doi.org/10.5281/zenodo.17856432)** · *Zenodo*
- 2025 · **[Sustainable-City Use-Case Explorer](https://doi.org/10.5281/zenodo.17764006)** · *Zenodo*
- 2025 · **[The Evaluation Assistant (EVA) - Social Innovation Analyser](https://doi.org/10.5281/zenodo.17468927)** · *Zenodo*
- 2017 · **[Kelu124/Echomods: Stable Modules Set](https://doi.org/10.5281/zenodo.377054)** · *Zenodo*

</details>
<!-- PAPERS:END -->

---

### 📈 Stats

<p align="center">
  <img height="170em" src="https://github-readme-stats.vercel.app/api?username=kelu124&show_icons=true&hide_border=true&count_private=true&include_all_commits=true" />
  <img height="170em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kelu124&exclude_repo=van_design&show_icons=true&hide_border=true&layout=compact&langs_count=8" />
</p>
