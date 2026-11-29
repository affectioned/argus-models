# eventuri-models

Model hosting for [EVENTURI-AI for MAKCU](https://github.com/affectioned/my_eventuri_ai_fork).

This repo is **public on purpose**: the main app repo stays private, but its "Online Models" downloader must be able to fetch model files without authentication. This is the "sister repo".

`catalog.json` lists every available game model; the app reads it and downloads files into its local `models/` folder.

## Available models

| Game | File | Classes | Size | Source |
|---|---|---|---|---|
| Counter-Strike 2 | `cs2-yolov8n.pt` | ct, cthead, t, thead | 6 MB | keremberke/yolov8n-csgo-player-detection (HF) |
| Valorant | `valorant-yolov8s.pt` | enemy, teammate, dropped spike, planted spike | 21 MB | keremberke/yolov8s-valorant-detection (HF) |
| Fortnite | `fortnite-yolov5m.onnx` | player (single class) | 80 MB | Jordancolome/fortnite-yolov5 (HF) |
| Apex Legends | `apex-yolov5s.pt` | person | 14 MB | Leaf48/YOLO-Models-For-ApexLegends (GitHub) |
| Rainbow Six Siege | `r6-red.onnx` | person | 21 MB | suno-ctrl/Aptitude-ai-aimbot-R6 (GitHub) |
| Marvel Rivals | `marvelrivals-hero.pt` | per-hero classes | 84 MB | Chappieut/MarvelRivals-Detection-Suite (HF) |

Thanks to the original model authors — weights are used as-is, attribution retained above.

## Adding a game

1. Put the model file in this repo (`.pt` / `.onnx` / `.engine`, keep it under 100 MB or enable LFS)
2. Add an entry to `catalog.json`:
   ```json
   { "game": "My Game", "name": "mygame-yolo11n.onnx", "url": "https://raw.githubusercontent.com/affectioned/eventuri-models/main/mygame-yolo11n.onnx",
     "format": "onnx", "size": 12345678, "classes": ["player", "head"] }
   ```
3. Users get the new game on next catalog sync — no app update required.
