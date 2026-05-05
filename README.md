# PHYS-4720-Report

This repository contains the simulation code and plotting notebooks for the report **“Smallest Magic State Distillation Protocol.”** The project studies a three-qubit magic-state distillation (MSD) protocol based on the `[[3,1,1]]` stabilizer code. The protocol distills an exotic magic state rather than the standard T state, analyzes its behavior under several noise models, and tests whether the corresponding exotic gate can reduce the non-Clifford cost of single-qubit gate synthesis.

## Project overview

The main goals of the project are:

1. Study the three-qubit `[[3,1,1]]` MSD protocol for the exotic magic state

   $$
   |\psi\rangle = \cos(\tfrac{\theta}{2})|0\rangle + \sin(\tfrac{\theta}{2})|1\rangle,
   \qquad
   \theta = \arctan\sqrt{\frac{\sqrt{5}-1}{2}}.
   $$

2. Provide numerical evidence that no one- or two-qubit stabilizer code can perform magic-state distillation, making the `[[3,1,1]]` code the smallest stabilizer-code candidate for MSD.

3. Simulate the protocol under:
   - idealized input-state noise,
   - physical circuit-level noise,
   - logical-level Steane-code encoding.

4. Identify which circuit components dominate the output infidelity.

5. Study whether adding the exotic gate `Ry(theta)` to the Clifford+T gate set reduces the magic-gate cost of approximating arbitrary single-qubit unitaries.

6. Apply the exotic gate-synthesis data to a two-logical-qubit quantum phase estimation example.

## Repository structure

```text
.
├── gate_synthesis/
│   ├── algorithm.ipynb
│   └── QPE/
│       └── QPE.ipynb
├── idealized_performance/
│   ├── scaling.ipynb
│   └── threshold.ipynb
├── logical_level/
│   └── 21_qubits.ipynb
├── physical_level/
│   └── physical_level.ipynb
├── smallest_proof/
│   └── three_qubit_plots.ipynb
└── plots/
    └── [figures used in the written report]
```

## Folder descriptions

### `smallest_proof/`

Contains the notebook used to analyze one- and two-qubit stabilizer codes.

- `three_qubit_plots.ipynb`: Searches over two-qubit stabilizer-generator and logical-operator choices, constructs the corresponding Bloch-vector maps, and checks whether stable magic fixed points exist.

### `idealized_performance/`

Contains idealized simulations of the three-qubit MSD protocol.

- `threshold.ipynb`: Estimates the input-state infidelity threshold by comparing input and output infidelities when noise is applied only to the `Ry(theta)` state-preparation gates.
- `scaling.ipynb`: Studies how the output infidelity changes under repeated rounds of distillation in the idealized setting.

### `physical_level/`

Contains physical circuit-level simulations.

- `physical_level.ipynb`: Simulates the three-qubit MSD circuit with depolarizing gate noise, idle noise, and readout errors. It also separates the contributions from different operation types, such as measurement errors, CZ errors, Hadamard errors, and idle errors.

### `logical_level/`

Contains logical-level simulations using Steane-code encoding.

- `21_qubits.ipynb`: Encodes each qubit of the three-qubit MSD protocol into a `[[7,1,3]]` Steane-code block, giving a 21-qubit logical-level implementation. The notebook studies whether encoding suppresses circuit-level errors and compares the relative impact of one-qubit, two-qubit, and measurement errors.

### `gate_synthesis/`

Contains the gate-synthesis calculations.

- `algorithm.ipynb`: Implements the brute-force/nearest-neighbor gate-synthesis procedure for comparing the standard Clifford+T gate set with an enlarged gate set that includes the exotic `Ry(theta)` rotation.
- `QPE/QPE.ipynb`: Uses the generated gate-synthesis approximations in a quantum phase estimation example and compares the resulting ground-state energy error with the idealized benchmark.

### `plots/`

Contains the figures used in the written report.

## Main results

The simulations in this repository support the following conclusions:

- The three-qubit `[[3,1,1]]` code distills an exotic magic state in the idealized setting where only the input-state preparation gates are noisy.
- The estimated idealized input-state infidelity threshold is approximately `0.159`.
- Under the physical circuit-level noise model used here, the protocol does not successfully distill because circuit errors dominate over the input-state preparation error.
- At the physical level, the dominant contributions to output infidelity come from measurement errors and CZ errors.
- At the logical level, after encoding each qubit into a Steane-code block, two-qubit gate errors become the dominant contribution because of the increased number of two-qubit gates in the encoded circuit.
- Adding the exotic gate `Ry(theta)` to Clifford+T reduces the average magic-gate count needed to approximate arbitrary single-qubit unitaries over the tested accuracy range.
- In the quantum phase estimation example, the exotic gate set achieves a ground-state energy error on the order of `10^{-3}` Ha in the noiseless-gate limit.

## Installation

The notebooks were written in Python and use Jupyter notebooks. A typical setup is:

```bash
python -m venv .venv
source .venv/bin/activate

pip install numpy scipy matplotlib sympy qiskit qiskit-aer scikit-learn line_profiler jupyter
```

Then launch Jupyter:

```bash
jupyter lab
```

or

```bash
jupyter notebook
```

## Dependencies

The notebooks were written in Python and use the following main external packages:

- `numpy`
- `sympy`
- `qiskit`
- `qiskit-aer`
- `scikit-learn`
- `matplotlib`
- `scipy`

For running the notebooks, you will also need a Jupyter environment, such as:

- `jupyter`
- `ipykernel`

Some scripts and notebooks also use Python standard-library modules, including `os`, `copy`, `pickle`, `itertools`, `typing`, and `multiprocessing`. These do not need to be installed separately.

Some notebooks may also import local helper files, such as `helpers.py` or `utils.py`. These should be kept in the same relative locations as in the original repository.

## Reproducing the results

A recommended order for running the notebooks is:

1. `smallest_proof/three_qubit_plots.ipynb`
2. `idealized_performance/threshold.ipynb`
3. `idealized_performance/scaling.ipynb`
4. `physical_level/physical_level.ipynb`
5. `logical_level/21_qubits.ipynb`
6. `gate_synthesis/algorithm.ipynb`
7. `gate_synthesis/QPE/QPE.ipynb`

Some notebooks contain long-running simulations or load precomputed data files. In particular:

- `gate_synthesis/algorithm.ipynb` may save or load gate-synthesis databases such as `exotic_set1_max6.pkl`.
- `gate_synthesis/QPE/QPE.ipynb` expects approximate-gate data such as `approx_results.pkl`.
- `physical_level/physical_level.ipynb` may load `physical_level_component_analysis.npz`.
- `logical_level/21_qubits.ipynb` may load cluster-generated `.npz` files for different logical-level noise models.

If these files are not included, rerun the corresponding simulation cells before running the plotting or analysis cells that load saved data.

## Notes on runtime

Several simulations, especially the logical-level and gate-synthesis notebooks, can be computationally expensive. The logical-level simulations involve 21 physical qubits, and the gate-synthesis search grows quickly with the maximum allowed magic-gate count. For larger parameter sweeps, it may be useful to run the notebooks or converted Python scripts on a computing cluster.

## Written report

The accompanying written report explains the theory, simulation methods, and interpretation of the results in more detail. The code in this repository is intended to reproduce the numerical calculations and figures used in that report.

## Author

Yiding (Daniel) Zhang  
Department of Physics, Yale University
