# Bo Su

BIM Automation Engineer / Revit API Developer

I build tools that automate BIM workflows and connect Revit models to other
platforms, pyRevit extensions that catch model QC issues, BIM-XR pipelines
that bring Revit and RobotStudio into mixed reality, and personal automation
tools for everyday workflows.

**Portfolio**: **[bsu-mt.github.io](https://bsu-mt.github.io)**

## BIM Automation

- **[RevitQC](https://github.com/bsu-mt/RevitQC)** — pyRevit extension that
  adds one-click model-QC tools to Revit's ribbon: naming convention
  checks, duct/pipe sizing checks, and equipment tagging checks, all driven
  by editable JSON rule files and unit tested independent of Revit. Rules
  are grounded in real standards (SMACNA, ASME B36.10M/19M, ASHRAE
  terminology). Includes an **AI Copilot** ribbon button — plain-English
  questions routed to the right check and run live against the open Revit
  document, via a swappable LLM tool-calling layer (local/free via Ollama,
  or a hosted Claude model).

## BIM-XR

### Featured: Revit → Unity → HoloLens 2 pipeline

Three projects, one workflow — a live Revit model is exported and streamed
over WebSocket, picked up and turned into a Unity asset, then deployed to
HoloLens 2 for spatial review with Life Cycle Assessment (LCA) data
attached.

| Stage | Repo | What it does |
|---|---|---|
| 1. Export & stream | [Revit-Exporter-to-WebSocket-Server](https://github.com/bsu-mt/Revit-Exporter-to-WebSocket-Server) | Revit add-in that exports the active 3D view to OBJ/MTL and streams it to a WebSocket server. |
| 2. Receive & load | [Unity-Importer-from-WebSocket-Server](https://github.com/bsu-mt/Unity-Importer-from-WebSocket-Server) | Unity package that downloads OBJ/MTL from the same server, loads it at runtime, and can save it as a prefab. |
| 3. Visualize in MR | [HoloLens-Viewer-for-Unity](https://github.com/bsu-mt/HoloLens-Viewer-for-Unity) | MRTK3-based Unity project that deploys the model to HoloLens 2 with LCA data attached. |

### In development: RobotStudio → Unity → Quest 2 pipeline

Exporting an ABB RobotStudio robot-arm assembly simulation (per-link
geometry, joint motion timeline, I/O signal timeline) into a package a
Unity app can play back interactively on Meta Quest 2. Import + playback
now works end-to-end against a real RobotStudio export, including gripper
mount attachment; still missing the on-Quest UI and device validation.

| Stage | Repo | Status |
|---|---|---|
| 1. Export | [RobotStudio-Exporter-for-Unity](https://github.com/bsu-mt/RobotStudio-Exporter-for-Unity) | RobotStudio add-in exporting per-link OBJ+MTL geometry, joint/I-O timelines, and gripper-mount detection into one package. |
| 2. Import & playback | [Unity-Importer-from-RobotStudio](https://github.com/bsu-mt/Unity-Importer-from-RobotStudio) | Loads the export package and plays back the recorded motion end-to-end in Editor; Play/Pause/Step UI and on-device Quest 2 validation not yet started. |

## Personal Automation Tools

- **[WizTreeAnalyst](https://github.com/bsu-mt/WizTreeAnalyst)** — personal
  disk-space monitoring tool that tracks what's growing on my drives over
  time by diffing periodic [WizTree](https://diskanalyzer.com/) CSV exports.
  Tkinter GUI plus a CLI compare script, stdlib-only (no third-party
  packages) — auto-installs Python and WizTree itself if either is missing.
  Diffs two folder-level scans and reports the top 25 folders by size
  change, tagging folders that newly appeared or disappeared.

## Skills

- **BIM Automation & Development** — Revit API, pyRevit, Dynamo
- **Programming** — C#, Python
- **AEC Software** — Revit, Navisworks, Rhino
- **Tools & Workflow** — Git, MS Office

## Contact

[LinkedIn](https://www.linkedin.com/in/bo-su-04a9b726a/) · [bsu12689@gmail.com](mailto:bsu12689@gmail.com)
