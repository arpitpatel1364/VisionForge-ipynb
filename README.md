# ⚡ VisionForge — Model Training Studio

> Train custom YOLOv8 object detection models through a premium web UI,
> powered entirely by a single Google Colab notebook on a free T4 GPU.

---

## How It Works

Everything lives inside **one notebook** — no `app.py`, no separate frontend file, no local installation needed.

```
Google Colab (your browser)
    └── T4 GPU runtime
        └── Cell 2 starts Flask server
            └── UI renders inside the notebook cell
                └── Paste snippet → configure → train on T4
```

---

## Quickstart

### Step 1 — Open in Google Colab
Upload `VisionForge.ipynb` to [colab.research.google.com](https://colab.research.google.com)
or open it directly from Google Drive.

### Step 2 — Set T4 GPU Runtime
```
Runtime → Change runtime type → T4 GPU → Save
```

### Step 3 — Run Cell 1
Installs all packages and verifies the GPU:
```
flask, flask-cors, ultralytics, roboflow
```
You should see `GPU: Tesla T4` printed at the end.

### Step 4 — Run Cell 2
The full VisionForge UI appears **directly inside the notebook cell** — no URL, no ngrok, no extra setup.

### Step 5 — Train
1. Get your Roboflow snippet from your project dashboard
2. Paste it into the **Roboflow Dataset** field → click **Parse Snippet**
3. Set your hyperparameters (epochs, image size, model variant)
4. Click **Start Training** — runs directly on T4 GPU
5. Watch live epoch logs stream in real time in the UI

### Step 6 — Download Weights
After training, run **Cell 3** to download `best.pt` to your computer.

---

## Getting Your Roboflow Snippet

1. Go to [roboflow.com](https://roboflow.com) → your project
2. Click **Export Dataset** → Format: **YOLOv8**
3. Click **Show download code** → copy the Python snippet
4. Paste into the VisionForge UI

It looks like this:
```python
rf = Roboflow(api_key="YOUR_API_KEY")
project = rf.workspace("your-workspace").project("your-project")
version = project.version(1)
dataset = version.download("yolov8")
```

---

## Features

- **Zero setup** — runs entirely in Google Colab, no local install
- **Free T4 GPU** — Google Colab's free tier GPU
- **UI inside notebook** — rendered as an iframe directly in the cell output
- **Live epoch logs** — every epoch streams to the UI in real time with loss, mAP50, mAP50-95, precision, recall
- **Progress bar** — fills automatically as epochs complete
- **Cancel Run** — stops training cleanly mid-run
- **GPU pill** — header shows detected GPU name
- **Dark / Light theme** — toggle in header, saved to browser
- **Results viewer** — shows `results.png` chart after training completes
- **Download weights** — one cell to download `best.pt` to your PC

---

## Live Epoch Log Format

Each epoch prints a line like this to the UI:

```
Epoch 3/25  loss=0.0842  mAP50=0.7431  mAP50-95=0.5210  prec=0.8102  rec=0.7654
```

---

## Notebook Structure

| Cell | What it does |
|------|-------------|
| Cell 1 | Installs packages + runs `nvidia-smi` + verifies T4 GPU |
| Cell 2 | Writes UI to disk, starts Flask server, renders UI in notebook |
| Cell 3 | Downloads `best.pt` to your computer after training |

---

## Output Files

| File | Location |
|------|----------|
| Best weights | `runs/detect/trainX/weights/best.pt` |
| Last weights | `runs/detect/trainX/weights/last.pt` |
| Results chart | `runs/detect/trainX/results.png` |
| Dataset | Downloaded to Colab working directory |

---

## Notes

- Keep **Cell 2 running** the entire time you use the UI. Stopping it kills the server.
- Colab free tier has a session time limit (~12 hours). Save your weights before the session ends.
- If the UI goes blank, re-run Cell 2.
- Training logs also print in the Cell 2 output below the UI.

---

## License

MIT
