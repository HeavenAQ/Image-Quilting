**Image Quilting (CS445 Project 2)**

- Texture synthesis and texture transfer via Efros & Freeman’s Image Quilting (2001).
- Work primarily happens in the starter Jupyter notebook with helper functions in Python modules.

**Overview**

- Synthesizes new textures by tiling source patches with overlap and minimum‑error seams.
- Supports texture transfer: match a target image’s structure while preserving source texture appearance.
- Core seam computation uses a dynamic‑programming cut on per‑pixel error.

**Repo Structure**

- `CS445_Proj2_Starter.ipynb` — Main notebook with the assignment, algorithms, and experiments.
- `utils.py` — `cut(err_patch)` implements the minimum‑error boundary cut (dynamic programming).
- `tmp.py` — Helper routines used by the notebook:
  - `ssd_patch(sample, template, mask)` — convolutional SSD cost for selecting candidate patches.
  - `choose_sample(cost, tol)` — pick a patch within tolerance of the minimum cost.
  - `gaussian2d(sigma)`, `guidance_error_patch(...)`, `weighted_sum(...)` — utilities for texture transfer.
- `samples/` — Example input textures and guidance images.
- `requirements.txt` — Python dependencies with pinned versions used in the course.
- `CS 445 Project 2.pdf`, `CS445_Proj2_Starter.pdf` — Project writeup/spec (reference).

**Prerequisites**

- Python 3.8–3.10 recommended. The pinned packages in `requirements.txt` are older; a Conda env is suggested for compatibility.
- OS: macOS, Linux, or Windows. OpenCV wheels are provided via pip.

**Setup**

- Create and activate a virtual environment:
  - `python3 -m venv .venv && source .venv/bin/activate` (macOS/Linux)
  - `python -m venv .venv && .venv\Scripts\activate` (Windows PowerShell)
- Install dependencies:
  - `pip install -r requirements.txt`
  - If you plan to run the notebook and don’t have Jupyter: `pip install notebook` (or `jupyterlab`).

**Running the Notebook**

- Launch Jupyter in the project folder:
  - `jupyter notebook` (or `jupyter lab`)
- Open `CS445_Proj2_Starter.ipynb` and run cells in order.
- The notebook contains functions and experiments for:
  - Simple quilting with overlapping patches.
  - Quilting with minimum‑error seams using `utils.cut`.
  - Texture transfer combining overlap error and guidance error.

**Using the Python Helpers**

- `utils.cut(err_patch)`
  - Input: 2D float array of per‑pixel error for an overlap region.
  - Output: 0/1 mask indicating pixels to keep from the new patch across the minimal‑cost seam.
- `tmp.py` helpers are imported in the notebook; you can also import them directly:
  - `from tmp import ssd_patch, choose_sample, gaussian2d, guidance_error_patch, weighted_sum`

**Data**

- Put your source textures and (optionally) guidance/target images in `samples/`.
- Most notebook cells expect RGB images loaded via OpenCV, normalized to `[0, 1]` in float32 for processing, and converted back to `uint8` for display.

**Reproducibility Tips**

- Set a seed before sampling to stabilize results: `np.random.seed(0)`.
- Patch placement uses random selection among low‑cost candidates (controlled by tolerance `tol`).

**Troubleshooting**

- Shape mismatches: Ensure the overlap `overlap <= patch_size` and patches at the image boundary are clipped correctly.
- OpenCV errors about kernel size: `ssd_patch` expects `mask` and `template` to match the overlap region dimensions.
- Environment conflicts: If pinned versions fail to install on your platform, try a fresh Conda env (e.g., Python 3.9) or relax pins gradually starting with NumPy and Matplotlib.

**References**

- Efros, A. A., & Freeman, W. T. (2001). Image Quilting for Texture Synthesis and Transfer. SIGGRAPH.

