# VQE Tutorial: ground-state energy of H₂

A guided Qiskit notebook that walks through the Variational Quantum Eigensolver on the smallest molecule worth simulating. It starts from the molecular Hamiltonian, maps it onto two qubits, and closes the loop between a quantum circuit and a classical optimizer.

The key cells are left as fill-in-the-blank exercises (`qc.__(...)`, `estimator = ____()`), so you write the ansatz and the energy measurement yourself.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Scarce01/VQE-TUTORIAL/blob/main/_VQE_tutorial.ipynb)

## How VQE works

```mermaid
flowchart LR
    H["Molecular Hamiltonian<br/>(second quantization)"] -->|Jordan-Wigner| P["2-qubit Pauli sum<br/>g₀I + g₁Z₀ + g₂Z₁ + g₃Z₀Z₁ + g₄X₀X₁ + g₅Y₀Y₁"]
    P --> E
    subgraph loop["VQE loop"]
        A["Ansatz U(θ)<br/>RY · RZ · CNOT · RY"] --> E["Estimator<br/>⟨ψ(θ)|H|ψ(θ)⟩"]
        E --> O["Classical optimizer<br/>SPSA"]
        O -->|new θ| A
    end
    E -->|converged| R["Ground-state energy<br/>vs exact diagonalisation"]
```

The quantum side prepares a trial state and measures its energy; the classical side only ever sees that number and proposes better parameters. By the variational principle the measured energy can never fall below the true ground state, so lower is always better.

## What the notebook covers

| Step | You build | Concepts |
|---|---|---|
| 1. Hamiltonian | H₂ as a `SparsePauliOp` with six Pauli terms | first vs second quantization, Jordan-Wigner mapping, what each coefficient means physically |
| 2. Ansatz | a 6-parameter hardware-efficient circuit (and a 2-parameter minimal one) | rotations for superposition, CNOT for entanglement, expressibility vs trainability |
| 3. VQE loop | energy measurement with `StatevectorEstimator`, optimisation with SPSA | hybrid quantum-classical algorithms, why SPSA suits noisy hardware |
| 4. Convergence | energy per iteration against the exact answer | chemical accuracy (1.6 mHa ≈ 1 kcal/mol) |
| 5. Experiments | minimal vs standard ansatz; energy across bond lengths 0.5 to 2.5 Å | parameter count vs accuracy, potential energy surfaces |

The exact ground-state energy of the two-qubit model used here is **−1.3894 Ha**, found by diagonalising the 4×4 matrix; it is the target VQE has to reach.

## Run it

Open it in Colab with the badge above, or locally:

```bash
pip install qiskit qiskit-algorithms numpy matplotlib
jupyter notebook _VQE_tutorial.ipynb
```

Everything runs on a statevector simulator, so no quantum hardware or account is needed.

## Going further

- Swap `StatevectorEstimator` for a noisy simulator and watch how far SPSA drifts from chemical accuracy.
- Build the Hamiltonian from first principles with `qiskit-nature` + PySCF instead of the precomputed coefficients.
- Try a chemistry-inspired ansatz (UCCSD) and compare parameter count and accuracy with the hardware-efficient one.
