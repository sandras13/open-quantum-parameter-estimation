# Parameter Estimation of Open Quantum Systems with Encoder-Decoder Architectures

Code for **Scalable Parameter Estimation of Open Quantum Systems Using Encoder-Decoder Architectures** ([arXiv:2612.03352](https://arxiv.org/abs/2612.03352)) by Sandra Stankovic, Shahram Dehdashti, Alonso Viladomat, Janis Nötzel, Jeanette Lorenz and Pramod Bhatotia.

The notebook simulates noisy expectation-value trajectories of coupled qubits under Lindblad dynamics and estimates the system parameters from them with an encoder-decoder network, followed by a nearest-neighbor refinement in latent space.

This is the revised, seeded version of the experiments. The original version is part of the [Master's thesis repository](https://github.com/sandras13/tum-superconducting-qubits-ml) (`qutip_pinn.ipynb`).

## Contents

| File | Description |
| :--- | :--- |
| `qutip_pinn_revised.ipynb` | Simulation, training, evaluation and figures |
| `datasets/README.md` | File names, keys and units of the datasets |
| `requirements.txt` | Python packages |

## Data

The simulated datasets (about 0.8 GB) are archived on Zenodo: https://doi.org/ZENODO_DOI. Download the `.npz` files into `datasets/`. If a file is missing, the notebook simulates it again (the seven-qubit set takes about 45 minutes on 8 cores).

## Running

```bash
pip install -r requirements.txt jupyter
jupyter notebook qutip_pinn_revised.ipynb
```

Python 3.12 was used.
