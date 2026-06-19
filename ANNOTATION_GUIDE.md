# Annotation Guide — HTWK RoboCup Dataset

This guide covers how to label robot soccer camera images. Read it before starting your first session and keep it open while you work.

We're training a vision model to detect objects and field markings in each image. There are 8 classes:

- **ball** — the soccer ball
- **robot** — other humanoid robots on the field
- **l-intersection** — L-shaped field line junction
- **t-intersection** — T-shaped field line junction
- **x-intersection** — X / cross-shaped field line junction
- **penalty_mark** — the penalty spot dot on the field
- **corner** — corner of the field where two boundary lines meet
- **centre_circle** — the centre circle marking on the field

Your task is to draw a tight bounding box around every visible instance of these, in every image. Bounding boxes from an auto-labeler are already pre-loaded — your job is to **fix wrong boxes, delete bad ones, and add any that were missed.**

---

## The robot that filmed the footage

The robot that captured this footage sometimes appears in frame — an arm, a foot, or the edge of its body. **Do not label any part of it.** It is the camera platform, not a detection target, and labeling those partial self-views would bias the model. Only label the *other* robots visible in the scene.

---

## Setting up LabelMe

Do this once. Open a terminal, navigate to the annotation folder, and create a virtual environment so LabelMe and its dependencies stay isolated from your system Python.

**macOS / Linux:**
```bash
cd ~/Desktop/Annotation_HTWK_AbuDhabi
python3 -m venv .venv
source .venv/bin/activate
pip install labelme
```

**Windows (PowerShell):**
```powershell
cd $HOME\Desktop\Annotation_HTWK_AbuDhabi
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install labelme
```

> If PowerShell blocks the activation script, run this first (once):
> `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

Once active you will see `(.venv)` at the start of your prompt. You need to activate it every new terminal session. To leave the environment later, run `deactivate`.

---

## Opening LabelMe

Every session, activate the venv first, then open the dataset you want to work on.

**macOS / Linux:**
```bash
cd ~/Desktop/Annotation_HTWK_AbuDhabi
source .venv/bin/activate
```

**Windows (PowerShell):**
```powershell
cd $HOME\Desktop\Annotation_HTWK_AbuDhabi
.venv\Scripts\Activate.ps1
```

Then open the dataset.

**macOS / Linux — HTWK_AbuDhabi_Prince_game:**
```bash
labelme HTWK_AbuDhabi_Prince_game/images/ --output HTWK_AbuDhabi_Prince_game/labels/ --labels classes.txt --nodata --autosave
```

**macOS / Linux — TestGame-01:**
```bash
labelme TestGame-01/images/ --output TestGame-01/labels/ --labels classes.txt --nodata --autosave
```

**Windows — HTWK_AbuDhabi_Prince_game:**
```powershell
labelme HTWK_AbuDhabi_Prince_game\images --output HTWK_AbuDhabi_Prince_game\labels --labels classes.txt --nodata --autosave
```

**Windows — TestGame-01:**
```powershell
labelme TestGame-01\images --output TestGame-01\labels --labels classes.txt --nodata --autosave
```

LabelMe will open with the pre-loaded auto-labels visible. Use `A` / `D` to move between images.

---

## Classes — what to label and how

### ball
The soccer ball. Usually orange or white, round. Can be partially occluded by a robot or field line. Label it even if partly hidden, as long as more than half is visible.

### robot
Any humanoid robot **other than the one holding the camera**. Includes opponents and teammates. Draw the box around the full body from head to feet. If only a partial robot is visible (e.g. just legs), label it if it is clearly a robot and more than 50% of the visible body is in frame.

### l-intersection
A point where two field lines meet at a right angle forming an L shape. The box should tightly cover the intersection area including a short stretch of both lines.

### t-intersection
A point where one field line meets another perpendicularly, forming a T. Same rule — box covers the junction and a short stretch of the three lines.

### x-intersection
A point where two field lines cross, forming an X or +. Box covers the crossing point and short stretches of all four lines.

### penalty_mark
The small circular dot painted on the field as the penalty spot. Draw a small tight box around it. It can be easy to miss — look carefully near the penalty area.

### corner
The corner of the field where two boundary lines meet at a right angle. Box covers the corner junction.

### centre_circle
The circle marking at the centre of the field. Box should cover the full visible arc or as much of it as is in frame.

---

## Labeling rules

- Draw boxes **tightly** — do not leave large empty space around the object
- Label **every visible instance** in the image, not just the obvious ones
- Skip an object if it is **more than 50% occluded**
- The auto-labeler did **not** predict `corner` or `centre_circle` — add these manually wherever you see them
- Delete any pre-loaded box that is clearly wrong (wrong class, wrong position, or covers nothing real)
- If you are unsure about a class, skip it — do not guess

---

## Keyboard shortcuts

| Key | Action |
|---|---|
| `A` | Previous image |
| `D` | Next image |
| `E` | Draw rectangle |
| `Del` | Delete selected box |
| `Ctrl+S` | Save |
| `Ctrl+Z` | Undo |
| `Ctrl+Shift+A` | Select all shapes |
| Scroll wheel | Zoom in / out |
| Middle click drag | Pan |
