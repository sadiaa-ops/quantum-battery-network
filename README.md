# Quantum Battery Network Simulation

**CSE499 Capstone Project - Networked Quantum Batteries via Sequential LOCC Extraction**

A quantum computing simulation exploring energy extraction dynamics and topology effects in quantum battery networks using Qiskit.

## Overview

This project implements a quantum battery network simulator that demonstrates quantum energy teleportation across multiple batteries arranged in different network topologies. The simulation models energy extraction through Local Operations and Classical Communication (LOCC) protocols, inspired by Quantum Energy Teleportation (QET), showing how energy can be transferred between quantum batteries.

**Research Focus**: Energy Extraction Dynamics and Topology in Quantum Battery Networks with Emax-Inspired States Driven by Sequential LOCC

## Features

- **Multiple Network Topologies**: Path, star, and ring configurations
- **Sequential LOCC Protocol**: Alice-Bob quantum teleportation protocol for energy transfer
- **Comprehensive Energy Tracking**: Monitors energy extraction, conservation, and flow throughout the system
- **Network Visualizations**: Interactive plots of battery networks and quantum circuit representations
- **Quantum Advantage Analysis**: Compares quantum vs classical energy extraction limits
- **Step-by-Step Simulation**: Detailed tracking of each measurement and operation

## Physics Background

The system models N=4 two-qubit quantum batteries with:
- Local Hamiltonian terms with Pauli Z and XX interactions
- Inter-battery coupling terms defined by network topology
- Initial state: Maximum energy state (|Emax⟩)
- Energy reference: Shifted so maximum energy state has E=0

### Energy Teleportation Protocol

1. **Alice's Measurement**: X-basis measurement on source battery qubit
2. **Classical Communication**: Measurement result sent to Bob
3. **Bob's Operation**: Conditional unitary U(φ, μ) applied to target battery qubit
4. **Energy Transfer**: Net energy extracted from system and transferred between batteries

## Requirements

```
qiskit>=2.2.3
qiskit-aer>=0.17.2
networkx>=3.6.1
scipy>=1.16.3
numpy>=2.0.2
matplotlib>=3.10.0
seaborn>=0.13.2
pandas>=2.2.2
tqdm>=4.67.1
pylatexenc>=2.10
```

## Installation

```bash
pip install qiskit qiskit-aer networkx scipy numpy matplotlib seaborn pandas tqdm pylatexenc
```

## Usage

### Run Complete Simulation

```python
from quantum_battery_network import run_quantum_battery_simulation

# Run simulation across all topologies (path, star, ring)
run_quantum_battery_simulation()
```

### Custom Configuration

```python
from quantum_battery_network import QuantumBatteryNetwork

# Create a 4-battery network
qb_network = QuantumBatteryNetwork(num_batteries=4)

# Set topology
qb_network.set_network_topology('star')  # Options: 'path', 'star', 'ring'

# Generate teleportation path
path = qb_network.generate_teleportation_path()

# Run energy teleportation
results = qb_network.teleport_energy_network(path)

# Access results
print(f"Total energy extracted: {results['energy_flow']['total_extraction']:.6f}")
print(f"Bob/Alice ratio: {results['energy_flow']['extraction_ratio']:.2f}%")
```

### Visualization

```python
from quantum_battery_visualization import visualize_all_topologies

# Generate visualizations for all network topologies
visualize_all_topologies(num_batteries=4)
```

## Project Structure

```
quantum-battery-network/
├── .gitignore
├── README.md
├── capstone.ipynb
├── outputs/
│   ├── path_topology.png
│   ├── star_topology.png
│   └── ring_topology.png
└── poster/
    └── research_poster.pdf
```

## Key Results

### Energy Extraction by Topology

| Topology | Alice Extraction | Bob Extraction | Total | Extraction Ratio |
|----------|-----------------|----------------|-------|------------------|
| Path     | -2.309          | 0.109         | -2.200 | 4.72%           |
| Star     | -3.016          | -0.822        | -3.838 | 27.25%          |
| Ring     | -3.572          | 1.336         | -2.236 | 37.40%          |

### Key Findings

- **Energy Conservation**: All simulations verify energy conservation to within numerical precision (~10⁻¹⁰)
- **Topology Dependence**: Network topology significantly affects energy extraction efficiency and Bob/Alice extraction ratios
- **Classical Limit**: Classical energy extraction limit is 2.828 per battery; no individual battery exceeded this limit
- **Ring Topology Advantage**: Ring topology achieved highest Bob/Alice extraction ratio (37.40%) and included instances of Bob gaining energy (step 4: 103.05% extraction ratio)

## Implementation Details

### Hamiltonian

Each battery has a local Hamiltonian with:
- h = 1.0 (Z-coupling strength)
- k = 1.0 (XX-coupling strength)

Battery Hamiltonian: H_battery = -h·Z₁ - h·Z₂ - 2k·X₁X₂ + constant

Inter-battery coupling: H_coupling = -k·X_i,2·X_j,1 for connected batteries (i,j)

### Operators

- **Alice's Projector**: X-basis measurement |±⟩⟨±|
- **Bob's Unitary**: U = cos(φ)I - i·μ·sin(φ)Y, where μ = ±1 based on Alice's result
- **Optimal angle**: φ calculated to maximize energy transfer efficiency

## Research Context

This project explores quantum energy teleportation in networked systems, demonstrating how quantum correlations enable energy transfer without direct energy-carrying particles. The sequential LOCC protocol shows different energy extraction dynamics across topologies, with potential applications in:

- Quantum energy distribution networks
- Quantum battery charging protocols
- Quantum communication systems
- Study of quantum thermodynamics

## Academic Information

**Supervisor**: Dr. Mahdy Rahman Chowdhury [Mdy]  
**Department**: Electrical and Computer Engineering  
**Institution**: North South University

**Authors**:
- Maisha Subha
- Sadia Afrin Talukder
- Md. Ashrafur Rahman Khan Abid

## References

- Quantum Energy Teleportation (QET) protocols
- Local Operations and Classical Communication (LOCC)
- Quantum battery charging and energy extraction
- Network topology effects on quantum systems

## License

This project is for academic and educational purposes.

## Acknowledgments

Special thanks to Dr. Mahdy Rahman Chowdhury for supervision and guidance on this capstone project.