# Gioacchino Schifino

**Computational biophysicist at Uppsala University**

I study how DNA shape, motion and electric charge influence the way proteins bind. I use coarse-grained models to follow whole DNA molecules, then zoom in with atomistic simulations to see which contacts change. I work with experimental colleagues to connect those predictions to scattering and binding measurements.

## Contributions to oxDNA

I use [my fork](https://github.com/GioacchinoSchifino/oxDNA) to develop and test proposed changes to [oxDNA](https://github.com/lorenzo-rovigatti/oxDNA).

| Project | What I worked on | Code and tests |
| --- | --- | --- |
| Protein–DNA electrostatics | An optional term for the way dissolved salt screens interactions between charged residues and the DNA backbone. | [Upstream proposal #229](https://github.com/lorenzo-rovigatti/oxDNA/pull/229) · [Physics tests](https://github.com/GioacchinoSchifino/oxDNA/blob/8b2f9f943541fbaff14dbe7ce3607ec583c70c3a/test/DNANM/protein_electrostatics/test_analytical_physics_core.py) |
| Protein elastic networks | Checks on how the code reads molecular connections and calculates angular forces and pair energies. | [Draft in my fork](https://github.com/GioacchinoSchifino/oxDNA/pull/2) · [Regression test guide](https://github.com/GioacchinoSchifino/oxDNA/blob/aa26e3236f6339e6a6429e327df35703ba2a391c/test/DNANM/README_pr236_audit.md) |

## Research with experimental collaborators

- **[Gcn4 and DNA](https://doi.org/10.1021/jacsau.6c01542)** · *JACS Au*, 2026  
  I simulated straight and bent forms of the DNA-binding domain of Gcn4. Comparing their predicted X-ray scattering with measurements supported the presence of bent molecules. Antonino Calio’ and I contributed equally.
- **[DNA aptamers on gold](https://doi.org/10.1039/D6NR03038F)** · *Nanoscale*, 2026  
  In my simulations, tethering an aptamer to a surface preserved its fold but narrowed the range of shapes it explored.

## Methods and tools

- **Molecular simulation** · I use oxDNA, GROMACS, AMBER and NAMD to study DNA topology, protein binding and conformational ensembles.
- **Free energy** · I use PLUMED for enhanced sampling, including metadynamics. I also work with replica exchange, free-energy perturbation and MM-PBSA/MM-GBSA estimates.
- **Scientific computing** · I write Python and Bash workflows to prepare simulations, run independent replicas with Slurm and analyse trajectories across CPU and GPU systems.

## Reusable simulation inputs

For our [study of chiral perovskite nucleation](https://doi.org/10.1039/D4NR04735D), I helped design and run simulations with metadynamics. The [PLUMED input](https://www.plumed-nest.org/eggs/25/011/) was deposited by Adriana Pietropaolo.
