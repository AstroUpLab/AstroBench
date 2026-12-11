<div align="center">

# 🚀 AstroBench

### Free-floating Manipulation Benchmark

[📄 Paper](https://arxiv.org/abs/2610.31064) · [🌐 Website](https://astroup.com/astrobench/) · [📖 Docs](https://astroup.com/astrobench/docs/current/index.html) · [🎬 Videos](https://astroup.com/astrobench/#videos) · [🐛 Issues](https://github.com/AstroUpLab/AstroBench/issues)

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md) | [Deutsch](README.de.md)

[![Tests](https://github.com/AstroUpLab/AstroBench/actions/workflows/protocol.yml/badge.svg)](https://github.com/AstroUpLab/AstroBench/actions/workflows/protocol.yml)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](pyproject.toml)
[![Objects](https://img.shields.io/badge/Default-20_classes-227799)](docs/objects.md)
[![Objaverse](https://img.shields.io/badge/Objaverse-8414_objects-448844)](docs/objects.md)

<a href="https://astroup.com/astrobench/#videos"><img src="https://astroup.com/astrobench/posters/dynamic-spool-ExternalCamera.jpg" alt="AstroBench free-floating grasping" width="760"></a>

</div>

AstroBench studies capture and retention of free-floating objects, together with cabin manipulation tasks. Contact can move or rotate the target; successful grasping requires the object to stay secure through the end of the episode.

## ⚡ Quick start

The package provides object selection, deterministic episode plans, trajectory scoring and result aggregation. Python 3.11+; standard-library runtime.

```bash
git clone https://github.com/AstroUpLab/AstroBench.git
cd AstroBench
python3 -m venv .venv
. .venv/bin/activate
python -m pip install .
python -m unittest discover -s tests -v
```

## 🛠️ Space workcells

Two workcells connect space hardware to specific manipulation goals: **MELFI V6** for sample storage and **RRM TB1** for servicing caps and captive screws. Each includes editable Blender models, portable GLB assets, named parts, task definitions and measurement-based scoring.

| MELFI V6 — sample storage | RRM TB1 — servicing panel |
| :---: | :---: |
| <img src="docs/media/melfi.png" alt="MELFI V6: two narrow boxes and one wide box mounted along the wall" width="420"> | <img src="docs/media/rrm.png" alt="RRM TB1 servicing panel with caps, captive screws and tools" width="420"> |
| [GLB](assets/workcells/melfi_v6/melfi_v6.glb) · [Blender](assets/workcells/melfi_v6/melfi_v6.blend) · [Parts](assets/workcells/melfi_v6/parts.json) | [GLB](assets/workcells/rrm_tb1/rrm_tb1.glb) · [Blender](assets/workcells/rrm_tb1/rrm_tb1.blend) · [Parts](assets/workcells/rrm_tb1/parts.json) |

| Workcell | Task ID | English prompt template |
| --- | --- | --- |
| MELFI V6 | `card_transfer_to_mouth` | Move the card to the opening of the {target_name} and hold it aligned. |
| MELFI V6 | `card_insert` | Insert the card fully into the {target_name}, release it, and leave it retained inside. |
| MELFI V6 | `card_extract` | Remove the card from the {target_name} and hold it clear of the opening. |
| MELFI V6 | `lid_open` | Open the lid of the {target_name} and leave it open. |
| MELFI V6 | `lid_close` | Close and latch the lid of the {target_name}, then withdraw the gripper. |
| RRM TB1 | `fdv1_remove_stow` | Unscrew and remove the {target_name}, retain it in its adapter, dock the adapter in its stowage holder, and withdraw the driver. |
| RRM TB1 | `sma_remove_stow` | Unscrew and remove the {target_name}, retain it in its adapter, dock the adapter in its stowage holder, and withdraw the driver. |
| RRM TB1 | `captive_loosen` | Loosen the {target_name} without releasing it from the panel and hold it in the loosened position. |
| RRM TB1 | `captive_tighten` | Tighten the {target_name} until it is seated, keep it captive, and withdraw the driver. |

The RRM panel is wall-mounted, with the arm centered directly in front on a floor plate. The workcells contain 9 tasks and 29 task–target combinations. `{target_name}` resolves to a specific box, cap or captive screw; [all 29 instructions and the grasping prompts](docs/tasks.md) are listed in the task catalog.

```bash
astrobench workcells --output workcells.json
astrobench workcell-check-assets assets/workcells --output asset-check.json
astrobench workcell-plan --workcell all --repeats 10 --seed 42 --output workcell-plan.json
```

[📖 Tasks, setup and scoring](docs/workcells.md) · [📖 中文指南](docs/workcells.zh-CN.md) · [🎬 FDV1](docs/media/fdv1.mp4) · [🎬 SMA](docs/media/sma.mp4) · [🎬 Captive screw](docs/media/captive.mp4)

The linked RRM videos show the cap and screw mechanisms in the original tabletop layout.

The hardware follows NASA / ESA references, with source links and modeling notes in the [workcell guide](docs/workcells.md).

## 💬 Tasks and prompts

Grasping uses `Capture the {object_name} and hold it securely.` under four tracks: `static`, `drift`, `tumble` and `fast_tumble`. The same instruction applies across motion conditions. Export the complete language interface:

```bash
astrobench task-prompts --output task-prompts.json
astrobench task-prompts --object-set objaverse8414 --scope capture --output objaverse-prompts.json
```

[📋 Every task, target and English prompt](docs/tasks.md) · [📋 中文任务目录](docs/tasks.zh-CN.md)

## 🧰 Object collections

Default: **20 classes**. Choose **Objaverse: 8,414 objects** for the expanded inventory. The expansion contains tools, containers, portable electronics, mechanical parts and cabin supplies. It represents 51 LVIS category labels plus unlabeled objects.

The inventory includes object IDs, names, category labels, source links and author attribution. Select objects with the commands below.

```bash
astrobench objects --output core20.json
astrobench objects --object-set objaverse8414 --output objaverse8414.json
```

[📖 Object catalog & selection](docs/objects.md) · [📖 物体集与筛选](docs/objects.zh-CN.md)

## 🛰️ Cabin scenes

| ID | Cabin |
| --- | --- |
| `iss_jpm` | Kibo / JPM |
| `iss_us_lab` | US Laboratory |
| `iss_eu_lab` | European Laboratory |
| `iss_node2` | Node 2 |
| `iss_cupola` | Node 3 workcell near Cupola |

Each cabin background can be used with the static and dynamic grasping tracks. Select MELFI and RRM through the separate [workcell task interface](docs/workcells.md), and install their hardware according to the task layout.

```bash
astrobench scenes --output scenes.json
```

## 📏 Protocol tools

The example catalog demonstrates the asset interface. For your catalog, provide object_id, asset_sha256, geometry_group and split; see the protocol reference for measurement fields.

```bash
astrobench plan examples/catalog.json --object-set custom --seed 42 --output plan.json
astrobench plan assets.json --seed 42 --output core20-plan.json
astrobench plan assets.json --object-set objaverse8414 --seed 42 --output expanded-plan.json
```

```bash
astrobench score plan.json EPISODE_ID trace.json --output episode-result.json
astrobench report plan.json results.json --output report.json
```

[📖 Protocol reference](docs/protocol.md)

## 🎬 Resources

| Dynamic spool | Dynamic wrench | Static spool |
| :---: | :---: | :---: |
| [![Spool](https://astroup.com/astrobench/posters/dynamic-spool-ExternalCamera.jpg)](https://astroup.com/astrobench/media/dynamic-spool-ExternalCamera.mp4) | [![Wrench](https://astroup.com/astrobench/posters/dynamic-wrench-ExternalCamera.jpg)](https://astroup.com/astrobench/media/dynamic-wrench-ExternalCamera.mp4) | [![Spool](https://astroup.com/astrobench/posters/static-spool-ExternalCamera.jpg)](https://astroup.com/astrobench/media/static-spool-ExternalCamera.mp4) |

[Objaverse](https://objaverse.allenai.org/) · [NASA Astrobee ISS assets](https://github.com/nasa/astrobee_media/tree/master/astrobee_iss) · [Space Robotics Bench](https://arxiv.org/abs/2509.23328)

## 🌐 Astroup Lab Open-Source Ecosystem

Explore our full suite of open-source projects for **space embodied AI, orbital manipulation, and AI-for-Spacecraft design** ([astroup.com](https://astroup.com)):

| Project | Domain | Highlights & Paper | Stars |
| :--- | :--- | :--- | :---: |
| **[AstroBench](https://github.com/AstroUpLab/AstroBench)** *(this repo)* | Space Manipulation Benchmark | Free-floating capture & ISS cabin manipulation benchmark (8,414 objects, 5 cabins, MELFI & RRM workcells; [arXiv:2610.31064](https://arxiv.org/abs/2610.31064)) | [![Stars](https://img.shields.io/github/stars/AstroUpLab/AstroBench?style=flat-square)](https://github.com/AstroUpLab/AstroBench) |
| **[CoMo-WM](https://github.com/AstroUpLab/CoMo-WM)** | Orbital Manipulation & World Models | Conservation-structured $SE(3)\times\mathfrak{se}(3)^*$ hybrid world model, label-free IC-CLS & $>1\,\text{kHz}$ `CoMo-GJM` ([arXiv:2612.14830](https://arxiv.org/abs/2612.14830)) | [![Stars](https://img.shields.io/github/stars/AstroUpLab/CoMo-WM?style=flat-square)](https://github.com/AstroUpLab/CoMo-WM) |
| **[SatDesign Studio](https://github.com/AstroUpLab/dsh-satdesign-studio)** | Spacecraft Conceptual Design | Zero-dependency Python + 60 FPS WebGL Phase 0/A smallsat workbench & `dsh` plugin (MDO, 16×16 thermal CAE, 8K Earth, STEP/STL) | [![Stars](https://img.shields.io/github/stars/AstroUpLab/dsh-satdesign-studio?style=flat-square)](https://github.com/AstroUpLab/dsh-satdesign-studio) |
| **[SatDesign-Bench](https://github.com/AstroUpLab/satdesign-bench)** | AI4S Spacecraft Benchmark | Open 4-tier (`L1–L4`) benchmark for spacecraft MDO & AI4S co-design agents across 77 real orbiting satellites | [![Stars](https://img.shields.io/github/stars/AstroUpLab/satdesign-bench?style=flat-square)](https://github.com/AstroUpLab/satdesign-bench) |

## 📚 Citation

If you use AstroBench in your research, please cite our paper:

[arXiv](https://arxiv.org/abs/2610.31064) · [PDF](https://arxiv.org/pdf/2610.31064) · [BibTeX](CITATION.bib)

```bibtex
@misc{wang2026astrobench,
  title         = {{AstroBench}: Benchmarking Free-Floating Capture and Space Robotic Manipulation},
  author        = {Zizhe Wang and Jia Deng and Xin Lu and Zehao Jia and Yi Huang and Yao Zhu},
  year          = {2026},
  eprint        = {2610.31064},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  doi           = {10.48550/arXiv.2610.31064},
  url           = {https://arxiv.org/abs/2610.31064}
}
```

Use the repository URL and commit identifier when citing this version.

