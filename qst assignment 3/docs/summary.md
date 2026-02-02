# Assignment 3 Findings

## 1. Scalability Experiment
- **Runtime:** As expected, the runtime increases exponentially as we add more qubits (N=2 to N=6).
- **Fidelity:** The model maintains high fidelity (>90%) for small systems, but N=6 requires significantly more optimization time to converge.

## 2. Ablation Study
- **Epochs:** We found that 50-100 epochs are sufficient for small systems (N=4).
- **Diminishing Returns:** Training beyond 300 epochs yielded negligible improvements in fidelity, confirming that our default setting is efficient.

## 3. Serialization
- We successfully implemented a `pickle` based save/load system.
- Checkpoints save the model architecture (n_qubits) along with the `state_dict` and optimizer status, allowing training to resume seamlessly.