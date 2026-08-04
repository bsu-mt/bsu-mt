# Bo Su

BIM Automation Engineer / Revit API Developer

I build tools that automate BIM workflows and connect Revit models to other
platforms — pyRevit extensions that catch model QC issues, and a Revit →
Unity → HoloLens 2 pipeline for reviewing models in mixed reality.

Portfolio: **[bsu-mt.github.io](https://bsu-mt.github.io)**

## Featured: Revit → Unity → HoloLens 2 pipeline

Three projects, one workflow — a live Revit model is exported and streamed
over WebSocket, picked up and turned into a Unity asset, then deployed to
HoloLens 2 for spatial review with Life Cycle Assessment (LCA) data
attached.

| Stage | Repo | What it does |
|---|---|---|
| 1. Export & stream | [RevitWebSocketAddin](https://github.com/bsu-mt/RevitWebSocketAddin) | Revit add-in that exports the active 3D view to OBJ/MTL and streams it to a WebSocket server. |
| 2. Receive & load | [UniWeb](https://github.com/bsu-mt/UniWeb) | Unity package that downloads OBJ/MTL from the same server, loads it at runtime, and can save it as a prefab. |
| 3. Visualize in MR | [HoloLens-LCA-Viewer](https://github.com/bsu-mt/HoloLens-LCA-Viewer) | MRTK3-based Unity project that deploys the model to HoloLens 2 with LCA data attached. |

## Other projects

- **[RevitQC](https://github.com/bsu-mt/RevitQC)** — pyRevit extension that
  adds one-click model-QC tools to Revit's ribbon: naming convention
  checks, duct/pipe sizing checks, and equipment tagging checks, all driven
  by editable JSON rule files and unit tested independent of Revit.

## Skills

- **BIM Automation & Development** — Revit API, pyRevit, Dynamo
- **Programming** — C#, Python
- **AEC Software** — Revit, Navisworks, Rhino
- **Tools & Workflow** — Git, MS Office

## Contact

[LinkedIn](https://www.linkedin.com/in/bo-su-04a9b726a/) · [bsu12689@gmail.com](mailto:bsu12689@gmail.com)
