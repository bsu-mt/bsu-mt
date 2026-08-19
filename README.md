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

Active research & prototyping — exporting an ABB RobotStudio robot-arm
assembly simulation (geometry, joint motion, I/O signals) into a package a
Unity app can play back interactively on Meta Quest 2.

| Stage | Repo | Status |
|---|---|---|
| 1. Export | [RobotStudio-Exporter-for-Unity](https://github.com/bsu-mt/RobotStudio-Exporter-for-Unity) | Skeleton only — no RobotStudio API integration code yet. |
| 2. Import & playback | [Unity-Importer-from-RobotStudio](https://github.com/bsu-mt/Unity-Importer-from-RobotStudio) | Early / v0 — project skeleton done, import/playback logic not started. |

## Personal Automation Tools

- **[WizTreeAnalyst](https://github.com/bsu-mt/WizTreeAnalyst)** — personal
  disk-space monitoring tool that tracks what's growing on my drives over
  time by diffing periodic [WizTree](https://diskanalyzer.com/) CSV exports.
  Tkinter GUI plus a CLI compare script, stdlib-only (no third-party
  packages). Diffs two folder-level scans and reports the top 50 folders by
  size change, tagging folders that newly appeared or disappeared.

## Skills

- **BIM Automation & Development** — Revit API, pyRevit, Dynamo
- **Programming** — C#, Python
- **AEC Software** — Revit, Navisworks, Rhino
- **Tools & Workflow** — Git, MS Office

## Contact

[LinkedIn](https://www.linkedin.com/in/bo-su-04a9b726a/) · [bsu12689@gmail.com](mailto:bsu12689@gmail.com)
