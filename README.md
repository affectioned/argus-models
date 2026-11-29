# argus-models

Model hosting for **Argus AI** ([app repo](https://github.com/affectioned/argus-ai)).

This repo is **public on purpose**: the main app repo stays private, but the in-app model downloader must fetch files without authentication. This is the "sister repo".

`catalog.json` lists every available game model; the app reads it and downloads files into its local `models/` folder.

## Available models

| Game | File | Classes | Size | Source |
|---|---|---|---|---|
| General (Person Test) | `general-person-yolov8n.pt` | person, car, bus, truck | 6 MB | Ultralytics COCO-pretrained YOLOv8n - for pipeline testing with any video/webcam |
| Counter-Strike 2 | `cs2-yolov8n.pt` | ct, cthead, t, thead | 6 MB | keremberke/yolov8n-csgo-player-detection (HF) |
| Valorant | `valorant-yolov8s.pt` | enemy, teammate, dropped spike, planted spike | 21 MB | keremberke/yolov8s-valorant-detection (HF) |
| Fortnite | `fortnite-yolov5m.onnx` | player | 80 MB | Jordancolome/fortnite-yolov5 (HF) |
| Apex Legends | `apex-20k.onnx` | Enemy | 12 MB | Aimmy model by brock |
| Rainbow Six Siege | `r6-v2.onnx` | Enemy | 12 MB | Aimmy model by lazy |
| Marvel Rivals | `marvelrivals-hero.pt` | per-hero classes | 84 MB | Chappieut/MarvelRivals-Detection-Suite (HF) |
| Overwatch 2 | `overwatch2-yolov8n.onnx` | Enemy | 12 MB | Aimmy model by MrPingviin |
| Rust | `rust-yolov8n.onnx` | Enemy | 12 MB | Aimmy model by Roach |
| The Finals | `thefinals-yolov8n.onnx` | Enemy | 12 MB | Aimmy model by MagicModz89 |
| Call of Duty: Warzone | `warzone-enemy-head.pt` | enemy, head | 14 MB | nkolly/cv-aimbot (GitHub) |
| Delta Force | `deltaforce-yolov8n.onnx` | body, head | 12 MB | advent259141/YOLO_DeltaForce (GitHub) |
| Battlefield 4 | `bf4-yolov8n.onnx` | Enemy | 12 MB | Aimmy model by plzh |
| BattleBit Remastered | `battlebit-yolov8n.onnx` | Enemy | 12 MB | Aimmy model by Terr |
| Blood Strike | `bloodstrike-yolov8n.onnx` | Enemy | 12 MB | Aimmy model by BihiBihi |

Alternate weights also present in-repo: `overwatch2-yolov8n.pt` (CodeTricycle/overwatch-yolo), `warzone-yolov8n.onnx` (Aimmy by Ruje).

Thanks to the original model authors - weights used as-is, attribution retained above.

## Adding a game

1. Put the model file in this repo (`.pt` / `.onnx` / `.engine`, keep it under 100 MB or enable LFS)
2. Add an entry to `catalog.json`:
   ```json
   { "game": "My Game", "name": "mygame-yolo11n.onnx", "url": "https://raw.githubusercontent.com/affectioned/argus-models/main/mygame-yolo11n.onnx",
     "format": "onnx", "size": 12345678, "classes": ["player", "head"] }
   ```
3. Users get the new game on next catalog sync - no app update required.

