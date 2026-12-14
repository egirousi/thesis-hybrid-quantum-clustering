# Hybrid quantum-classical k-Means for clustering and anomaly detection

![Python](https://img.shields.io/badge/python-3.11-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/jupyter-notebooks-F37626?logo=jupyter&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-2.6-6929C4?logo=qiskit&logoColor=white)
![PennyLane](https://img.shields.io/badge/PennyLane-0.45-00B1B0)
![Cirq](https://img.shields.io/badge/Cirq-1.7-4285F4)
![Q%23](https://img.shields.io/badge/Q%23-1.31-512BD4)
![IBM Quantum](https://img.shields.io/badge/IBM%20Quantum-ibm__fez-052FAD?logo=ibm&logoColor=white)

Code for the MSc thesis **Hybrid Quantum-Classical Approaches for Clustering and Anomaly Detection**.

Hybrid k-Means measures distances with small quantum circuits and updates the centroids on a classical computer. This repository tests it on five medical anomaly-detection datasets, in four quantum SDKs and on an IBM quantum processor. It also contains **NAH k-Means** (Noise-Aware Adaptive Hybrid k-Means), a variant that spends quantum measurements only where a decision is uncertain.

**Contents:** [Results](#results) · [How it fits together](#how-it-fits-together) · [Notebooks](#notebooks) · [Quick start](#quick-start) · [IBM Quantum](#ibm-quantum) · [FAQ](#faq)

---

## Results

| | |
|---|---|
| **Shot noise is the main error** | With 1,024 shots per circuit, hybrid k-Means (Q-EUC) reaches an ARI of 0.70 to 0.98 with classical k-Means. More shots close most of the remaining gap. |
| **NAH k-Means is cheaper** | 14 to 46% of the estimated QPU time of the standard hybrid algorithm without noise, with more compact clusters in 15 of 20 settings and the same anomaly ranking. |
| **It runs on real hardware** | A complete NAH k-Means run on `ibm_fez` took 288 s of QPU time and used 58% fewer shot executions than the standard algorithm. |
| **Cheaper anomaly scores** | Anomaly-aware scoring costs 13 to 22% of a full scoring pass and reproduces the exact anomaly flags better. |
| **The cost is predictable** | A simple shot law predicts the shots NAH k-Means needs within 0.83 to 1.09 of the measured value. |
| **Where quantum helps** | On quantum data with 10 qubits, measuring each state first (classical shadows) fails at the budget where NAH k-Means with swap tests still works. |

There is no quantum advantage on classical data. A classical computer computes the same distances exactly. The point of the work is how far the cost of the quantum version can be reduced, and where it makes sense.

<details>
<summary><b>Show figures</b></summary>

<br>

**Shot noise.** Agreement with classical k-Means against the number of shots per circuit (notebook 01).

![Shots sweep](docs/figures/shots_sweep.png)

**NAH k-Means ablation.** QPU time and cluster quality when one component of NAH k-Means is switched off (notebook 04).

![NAH ablation](docs/figures/nah_ablation.png)

**Anomaly-aware scoring.** Agreement with the exact anomaly flags against the cost of the scoring step (notebook 05).

![Anomaly-aware scoring](docs/figures/anomaly_aware_scoring.png)

**Shot law.** Predicted against measured shots, and the error of uniform shots (notebook 06).

![Shot law](docs/figures/shot_law.png)

**Quantum data.** Swap tests with NAH k-Means against classical shadows for 6 to 10 qubits (notebook 06b).

![Quantum data](docs/figures/quantum_data.png)

</details>

---

## How it fits together

```mermaid
flowchart LR
    N00["00 Datasets<br/>and protocol"] --> N01["01 Hybrid vs<br/>classical k-Means"]
    N01 --> N02["02 Four SDKs"]
    N02 --> N02b["02b Cirq and Q#35;<br/>complete runs"]
    N02 --> N03["03 IBM hardware"]
    N01 --> N04["04 Update schedule,<br/>packing, NAH k-Means"]
    N03 -. noise model .-> N04
    N04 --> N05["05 Extensions<br/>of NAH k-Means"]
    N05 --> N06["06 Shot law and<br/>quantum data"]
    N06 --> N06b["06b Quantum data<br/>up to 10 qubits"]
    N04 -. NAH k-Means .-> N03
```

Every notebook writes its tables and figures to `thesis_experiments/results/<notebook>/`. Notebook 00 downloads the data and fixes the protocol that all others read.

---

## Notebooks

Click a notebook to see what it does.

<details>
<summary><b>00 &nbsp; Datasets and protocol</b> &nbsp; <code>Python (Thesis)</code></summary>

- Downloads WDBC, Cardio, Thyroid, Annthyroid and Mammography from ADBench and checks their SHA-256.
- Fixes the preprocessing (standardise, PCA, min-max) and the experiment settings in `protocol.json`.
- Contains the shared code cell that every other notebook copies. Do not edit it in only one notebook.

</details>

<details>
<summary><b>01 &nbsp; Hybrid vs classical k-Means</b> &nbsp; <code>Python (Thesis)</code></summary>

- Three distance circuits: Q-EUC (amplitude encoding with norms), Q-NORM (normalised vectors), Q-ANG (angle encoding).
- Shots from 64 to 8,192, depolarising and hardware-calibrated noise, qubits and bandwidth.
- Anomaly scores (Delta WCSS, uCBLOF, silhouette) against Isolation Forest and LOF.
- Estimated QPU cost of a complete run.

</details>

<details>
<summary><b>02 &nbsp; Four quantum SDKs</b> &nbsp; <code>Python (Thesis QSharp)</code></summary>

- The same circuits in Qiskit Aer, PennyLane, Microsoft Q# and Cirq.
- Checked at three levels: exact probabilities, sampling statistics, complete clustering runs.
- NAH k-Means with circuits executed in each SDK.

</details>

<details>
<summary><b>02b &nbsp; Complete runs in Cirq and Q#</b> &nbsp; <code>Python (Thesis QSharp)</code></summary>

- Complete hybrid k-Means runs in Cirq and Q#, which notebook 02 skips because they are slow.
- Runs are resumable. Each finished run is saved before the next one starts.

</details>

<details>
<summary><b>03 &nbsp; IBM quantum hardware</b> &nbsp; <code>Python (thesis_ibm_hardware)</code></summary>

- Job A: calibration of a noise model on the device.
- Job B: one assignment step of hybrid k-Means.
- Job C: one NAH assignment step with adaptive shots.
- Job D: a complete NAH k-Means run.
- Every job is recorded in a ledger before its result is fetched, so an interrupted run never submits a job twice.

</details>

<details>
<summary><b>04 &nbsp; Update schedule, packing, local moves, NAH k-Means</b> &nbsp; <code>Python (Thesis)</code></summary>

- A: how often the centroids are updated.
- B: several small circuits side by side in one wide circuit.
- C: one- and two-point moves after k-Means.
- D: NAH k-Means with adaptive shots, safe skipping, noise-aware stopping and refinement.

</details>

<details>
<summary><b>05 &nbsp; Extensions of NAH k-Means</b> &nbsp; <code>Python (Thesis)</code></summary>

- E: the exact centroid update for the angle circuit.
- F: anomaly-aware scoring.
- G: how the saving changes with n and k.
- H: certified skipping with a proven bound on unsafe skips.

</details>

<details>
<summary><b>06 and 06b &nbsp; Shot law and quantum data</b> &nbsp; <code>Python (Thesis)</code></summary>

- I: a law that predicts the shots of NAH k-Means from the data.
- Q: clustering the outputs of a simulated quantum device and flagging faulty runs, with swap tests only, compared with classical shadows.
- 06b repeats Q with a noise-based stopping rule and up to 10 qubits.

</details>

---

## Quick start

**1. Get the code**

```bash
git clone https://github.com/<your-username>/thesis-hybrid-quantum-clustering.git
cd thesis-hybrid-quantum-clustering
```

**2. Create the environments** (Anaconda, Python 3.11)

| Kernel | Requirements | Notebooks |
|---|---|---|
| `Python (Thesis)` | `requirements/thesis.txt` | 00, 01, 04, 05, 06, 06b |
| `Python (Thesis QSharp)` | `requirements/thesis_qsharp.txt` | 02, 02b |
| `Python (thesis_ibm_hardware)` | `requirements/thesis_ibm_hardware.txt` | 03 |

```bash
conda create -n thesis python=3.11
conda activate thesis
pip install -r requirements/thesis.txt
python -m ipykernel install --user --name thesis --display-name "Python (Thesis)"
```

Repeat for the other two kernels with their names and requirement files.

**3. Run**

```bash
jupyter notebook
```

Open `00_medical_datasets.ipynb`, choose the kernel and run all cells. Then continue in the order of the diagram above.

<details>
<summary><b>Try it quickly first</b></summary>

<br>

Most notebooks have a switch at the top of the settings cell:

```python
QUICK_MODE = True
```

This runs a reduced version in a few minutes. Set it back to `False` for the full experiment.

| Notebook | Full run on a laptop |
|---|---|
| 05 | about 30 minutes |
| 06 | about 35 minutes |
| 04 | about 3 hours |
| 06b | about 4 hours |
| 01, 02b | longer |

</details>

---

## IBM Quantum

Notebook 03 needs an IBM Quantum account. It reads the API key, in this order, from:

1. the environment variable `IBM_QUANTUM_API_KEY`,
2. an account saved with Qiskit,
3. a hidden prompt.

```bat
set IBM_QUANTUM_API_KEY=your_key
jupyter notebook
```

All hardware jobs are switched off by default. Switch them on one by one in the settings cell. Before submitting, the notebook estimates the QPU time of every job and refuses any job that would exceed the budget you set.

> **Never write your API key into a notebook or commit it to the repository.**

---

## FAQ

<details>
<summary><b>Does this show a quantum advantage?</b></summary>

<br>

No, not on classical data. A classical computer computes the same distances exactly and faster. The work measures the cost of the quantum version and how much of it can be saved. Notebook 06b shows a setting with quantum data in which measuring two copies jointly (swap test) needs far fewer copies than measuring each state first.

</details>

<details>
<summary><b>Why does a notebook stop with a SHA-256 error?</b></summary>

<br>

Either a dataset file changed, or the shared code cell differs from the one in notebook 00. Run notebook 00 again, and keep the shared code cell identical in all notebooks.

</details>

<details>
<summary><b>Where are the results?</b></summary>

<br>

In `thesis_experiments/results/`, one folder per notebook, with `tables/`, `figures/`, `raw_results/`, a `summary.txt` and a `manifest.json`. This folder is created when you run the notebooks and is not part of the repository.

</details>

<details>
<summary><b>Can I run notebook 03 without spending QPU time?</b></summary>

<br>

Yes. With all job switches off it connects (if `CONNECT_TO_IBM = True`), transpiles the circuits and simulates them with the device noise model. Jobs that already ran are loaded from their saved results.

</details>

---

## Data

The datasets come from [ADBench](https://github.com/Minqi824/ADBench) and are downloaded by notebook 00. Please cite ADBench if you use them.
