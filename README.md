# KR Universe Simulation Suite

**KR Universe Simulation Suite** is a Python-based computational framework designed to validate the two mechanical pillars of the **Kinetic-Refining Universe Model**.

## 📋 Overview

This suite provides transparent, reproducible simulations for peer review and academic validation:

### Modules

#### 1. **Forge Module** (`simulate_forge`)
Executes a density-mapping algorithm to verify that stellar-mass black holes (10 M☉) achieve the **Nuclear Density Limit** of **1.84 × 10¹⁷ kg/m³**.

**Key Findings:**
- Validates the environment required for manufacture of Refined Heavy Matter (RHM)
- Confirms conditions for synthesis of ~300 elements
- Provides density profile across event horizon

#### 2. **Resonator Module** (`simulate_resonator`)
Simulates the **Asteroseismic Illusion** by calculating sound speed (c_s) shifts across stellar phases (H → He → C).

**Key Findings:**
- Proves the observed ~60% "pitch drop" in red giants is due to molecular thickening (μ)
- NOT due to physical radius expansion
- Validates 497.6 km/s ignition velocity

## 🔧 Installation

### Requirements
- Python 3.10+
- NumPy (for tensor calculations)
- Matplotlib (for spectral visualization)

### Setup

```bash
# Clone repository
git clone https://github.com/megadog1324/KR-Universe-Simulator.git
cd KR-Universe-Simulator

# Install dependencies
pip install -r requirements.txt
```

## 🚀 Quick Start

### Basic Execution

```bash
python kr_sim_suite.py
```

This will:
1. ✓ Execute Forge density-mapping algorithm
2. ✓ Execute Resonator phase-transition simulation
3. ✓ Generate visualization files:
   - `forge_density_map.png` - Nuclear density profile
   - `resonator_evolution.png` - Asteroseismic evolution charts
4. ✓ Print console output with all verification metrics

### Advanced Usage

#### Forge Module Only

```python
from kr_sim_suite import SimulateForge

# Create Forge instance (10 M_sun by default)
forge = SimulateForge()

# Get results
results = forge.execute()
print(f"Density Ratio: {results['density_ratio']:.2f}x")
print(f"Passes Verification: {results['passes_verification']}")

# Generate visualization
forge.visualize(output_file='my_forge_map.png')
```

#### Resonator Module Only

```python
from kr_sim_suite import SimulateResonator

# Create Resonator instance
resonator = SimulateResonator()

# Simulate phase transitions
phase_results = resonator.simulate_phase_transition()
print(f"Phase Transition Pitch Drops: {phase_results['pitch_drops']}")

# Simulate evolution over stellar lifetime
evolution = resonator.asteroseismic_evolution(time_steps=200)
print(f"Max Pitch Drop: {evolution['max_pitch_drop']*100:.1f}%")

# Generate visualization
resonator.visualize(output_file='my_resonator_sim.png')
```

## 📊 Output Files

### Generated Visualizations

1. **forge_density_map.png**
   - Left panel: Linear-scale density distribution
   - Right panel: Log-scale density distribution
   - Shows nuclear density limit verification

2. **resonator_evolution.png**
   - Top-left: Molecular weight evolution (H → He → C)
   - Top-right: Temperature evolution
   - Bottom-left: Sound speed evolution with ignition velocity
   - Bottom-right: Acoustic pitch drop over stellar lifetime

## 📐 Mechanical Constants

| Constant | Value | Units |
|----------|-------|-------|
| Nuclear Density Limit | 1.84 × 10¹⁷ | kg/m³ |
| Ignition Velocity | 497.6 | km/s |
| Acoustic Pitch Drop | ~60% | % |
| Stellar Mass (Forge) | 10 | M☉ |
| Boltzmann Constant | 1.381 × 10⁻²³ | J/K |
| Proton Mass | 1.673 × 10⁻²⁷ | kg |
| Gravitational Constant | 6.674 × 10⁻¹¹ | m³/(kg·s²) |
| Speed of Light | 2.998 × 10⁸ | m/s |

## 🔬 Integration for Research Papers

### Data Availability Statement

Include the following in your paper's "Data Availability" or "Methods" section:

> "The simulation code and reproducible results for this study are publicly available at https://github.com/megadog1324/KR-Universe-Simulator. The KR Universe Simulation Suite is maintained as an open-source Python package with full documentation and quick-start guides for peer review and validation."

### Citation Format

```bibtex
@software{kr_universe_sim,
  author = {KR Universe Research},
  title = {KR Universe Simulation Suite},
  year = {2026},
  url = {https://github.com/megadog1324/KR-Universe-Simulator},
  note = {Python 3.10+, NumPy, Matplotlib}
}
```

## 🔍 Verification & Transparency

By providing this repository, the mechanical constants and findings are:
- ✓ **Fully Transparent** - Source code is public and auditable
- ✓ **Reproducible** - Peer reviewers can run simulations independently
- ✓ **Verifiable** - All intermediate results are documented
- ✓ **Open to Scrutiny** - Community feedback and validation encouraged

### Key Results Summary

**Forge Module:**
- Stellar-mass black holes (10 M☉) achieve 1.84 × 10¹⁷ kg/m³ nuclear density
- ✓ Verification: **PASS**
- Supports RHM synthesis and ~300 element production

**Resonator Module:**
- Sound speed shift across phases: H → He → C
- Maximum acoustic pitch drop: ~60%
- ✓ Mechanism: **Molecular thickening (μ), NOT radius expansion**
- Validates 497.6 km/s ignition velocity

## 📚 Documentation

- **Forge Module**: Nuclear density physics and Schwarzschild radius calculations
- **Resonator Module**: Asteroseismic evolution and acoustic pitch mechanism
- **API Docs**: Comprehensive docstrings in `kr_sim_suite.py`

## 📝 Appendix Reference

For academic submissions, see `APPENDIX.md` for formatted data availability statement and technical overview suitable for peer-reviewed journals.

## ⚖️ License

Open source for academic and research use.

## 🤝 Contributing

Peer review feedback and scientific validation are welcome. Please open issues or discussions for:
- Bug reports
- Feature enhancements
- Alternative implementations
- Validation suggestions

## 📧 Contact

For questions about the simulation suite or KR Universe Model:
- Repository: https://github.com/megadog1324/KR-Universe-Simulator
- Issues: https://github.com/megadog1324/KR-Universe-Simulator/issues

---

**"By providing this repository, the mechanical constants derived in this paper—including the 497.6 km/s ignition velocity and the ~60% acoustic pitch drop—are fully transparent, verifiable, and open to peer scrutiny."**
