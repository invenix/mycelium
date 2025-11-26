# Mycelium

An open-source hexapod robot for polyculture farming.

## The Problem

Polyculture farming (combining multiple species of plants, trees, and animals) offers higher yields and environmental benefits, but lacks automation. Current agricultural robots are expensive, vendor-locked and focused on monoculture. 

## Our Approach

Mycelium is different:

**Hexapod locomotion** — Six legs step over and through dense vegetation instead of crushing it. This makes polyculture automation physically possible.

**Local-first AI** — All processing runs on-device (Jetson Orin Nano). No cloud required. Your farm data stays on your farm unless you choose to share it with the community.

**Modular tool use** — We envision a modular robot that can use different tools for seeding, weeding, fruit picking etc., likely varying per plant/tree species. 

**Open source** — The agricultural transition requires a community effort. We build on [AntDroid](https://github.com/antdroid-hexapod/antdroid) and release everything openly.

**Affordable** — Target BOM under €1,500.

## Architecture

| Layer | Function | Technology |
|-------|----------|------------|
| System 1 | Navigation, obstacle avoidance | YOLO11 (TensorRT) |
| System 2 | Plant ID, health analysis, semantic queries | Tiny-VLM (Moondream2 / VILA) |
| Mapping | Localization, semantic voxel map | RTAB-Map, sensor fusion |
| Platform | Locomotion, power | AntDroid hexapod base |

## Status

🌱 **Early development** — Grant application submitted. 

## Roadmap

**Phase 1 (current):** Hardware integration, AI pipeline development, field validation

**Phase 2 (future):** Weatherproofing, tool use (weeding, seeding, picking), multi-robot coordination


## Contact

Frits Koppelaar — f.koppelaar@invenix.nl

---

*Mycelium: returning autonomy to farmers.*
