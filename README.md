# Parameter Estimation of Open Quantum Systems with Encoder-Decoder Architectures

Code and results for **Scalable Parameter Estimation of Open Quantum Systems Using Encoder-Decoder Architectures** ([arXiv:2612.03352](https://arxiv.org/abs/2612.03352)) by Sandra Stankovic, Shahram Dehdashti, Alonso Viladomat, Janis Nötzel, Jeanette Lorenz and Pramod Bhatotia.

Noisy expectation-value trajectories of coupled qubits are simulated under Lindblad dynamics. An encoder-decoder network estimates the system parameters from them, and a nearest-neighbor step in latent space refines the estimates.

## Files

| File | Description |
| :--- | :--- |
| `qutip_pinn_revised.ipynb` | Simulation, training, evaluation and figures |
| `results_percent.csv` | Estimation errors for every experiment, seed, initial state and parameter |
| `runtimes.csv` | Time per estimate (network, kNN step) and per QuTiP simulation |

## Running

```bash
pip install jupyter numpy pandas scipy matplotlib seaborn joblib scikit-learn qutip tensorflow
jupyter notebook qutip_pinn_revised.ipynb
```

Python 3.12 was used. The notebook simulates the datasets on the first run (about 0.8 GB, saved in `datasets/`) and caches trained results in `cache/`. Figures are written to `figures_revised/`. Simulating the seven-qubit set takes about 45 minutes on 8 cores.

The datasets are also archived on Zenodo: 10.5281/zenodo.25721096

## `results_percent.csv`

| Column | Meaning |
| :--- | :--- |
| `exp` | Experiment: `undriven/…` and `driven/…` (two qubits; `minimal`, `standard` or `tomography` measurements), `drive12.5`, `drive25`, `drive50` (drive duration, % of the time window), `dmn` (dichotomous Markovian noise), `N3`, `N5`, `N7` (number of qubits) |
| `seed` | Network seed (0, 1, 2) |
| `state` | Initial state |
| `param` | `J`, `chi`, `gamma`, `gamma_m`, `Gflip`, `delta` |
| `stage` | `raw` = network output, `ref` = after the nearest-neighbor refinement |
| `MAE %`, `RMSE %` | Error in % of the parameter's sampled range |
| `R2` | Coefficient of determination |

`Gflip` and `delta` are reported only for the `dmn` experiment; the other experiments report the first four parameters.

## `runtimes.csv`

For `N` qubits: number of network parameters, and mean time in milliseconds for a network estimate, nearest-neighbor step and one QuTiP simulation, each followed by its standard deviation (`sd`). The times were measured on an Apple M6 CPU.
