# Trp-cage molecular dynamics starting point for challenge

This repository contains the inputs and results of an all-atom GROMACS simulation of the 20-residue Trp-cage miniprotein in water. The simulation starts from a system prepared from PDB entry **2JOF** (first structure) and includes energy minimization, NVT and NPT equilibration runs, and **1 µs of production dynamics** at 300 K and 1 bar.

## System and input files

| Path | Contents |
| --- | --- |
| [2JOF.pdb](2JOF.pdb) | Experimental solution NMR ensemble of 28 conformers. Chain A has the sequence `DAYAQWLKDGGPSSGRPPPS`. |
| [conf.gro](conf.gro) | Prepared starting coordinates. The 6 × 6 × 6 nm box (original D.E.Shaw paper has 4 × 4 × 4 nm box) contains one peptide, 6,896 TIP3P water molecules, 20 sodium ions, and 20 chloride ions (salt concentration 0.15 M), for a total of 21,012 atoms. |
| [topol.top](topol.top) | GROMACS system topology. |
| [posre.itp](posre.itp) | Positional restraints on peptide heavy atoms, enabled during NVT equilibration. |
| [charmm36-feb2026_cgenff-5.0.ff/](charmm36-feb2026_cgenff-5.0.ff/) | Bundled GROMACS port of CHARMM36 with CHARMM36m protein parameters and CGenFF 5.0. Forcefield is the latest one downloaded form MacKerell web-site. |

## Simulation stages

Each stage has a text parameter file (`.mdp`) at the repository root and a directory containing its compiled run input (`.tpr`) and results.

| Stage | Parameters | Results | Protocol and recorded outcome |
| --- | --- | --- | --- |
| 1. Energy minimization | [em.mdp](em.mdp) | [em/](em/) | Steepest descent with flexible water. |
| 2. Constant-volume equilibration (NVT) | [nvt-eq.mdp](nvt-eq.mdp) | [nvt-eq/](nvt-eq/) | 2 ns at 300 K with peptide heavy-atom restraints. Initial velocities were generated at 300 K with seed 42. |
| 3. Constant-pressure equilibration (NPT) | [npt-eq.mdp](npt-eq.mdp) | [npt-eq/](npt-eq/) | 10 ns at 300 K and 1 bar with the peptide restraints released. Isotropic pressure coupling used a 1 ps time constant. |
| 4. Production (NPT) | [md.mdp](md.mdp) | [md/](md/) | 1 µs at 300 K and 1 bar over 500 million steps. The pressure-coupling time constant was 5 ps. |

The three dynamics stages use a 2 fs time step, constraints on h-bonds, and the velocity-rescaling thermostat. The NPT stages use the C-rescale barostat. All four stages use particle-mesh Ewald electrostatics with a 1.2 nm real-space cutoff and a Lennard-Jones force switch from 1.0 to 1.2 nm.

## Software and performance

The GROMACS 2026.2 was used to run all simulations on a single RTX 5080 GPU. Performance is approximately 1.2 mcs per day for signle simulation per GPU (with 85% of utilization) and 700 ns per day for two simulations per GPU (with 98% of utilization). 

## References

- Barua et al. (2008), *The Trp-cage: optimizing the stability of a globular miniprotein*. [Structure paper](https://doi.org/10.1093/protein/gzm082) · [PDB entry 2JOF](https://www.rcsb.org/structure/2JOF)
- [Bundled parameter source](https://mackerell.umaryland.edu/charmm_ff.shtml#gromacs)
