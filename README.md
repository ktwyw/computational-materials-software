# Computational Chemistry & Materials Modeling Software Directory

A curated, searchable directory of simulation software for computational materials science and chemical engineering, covering four length scales: electronic structure, molecular dynamics, Monte Carlo & kinetics, and phase-field / mesoscale modeling.

Live site: **<https://ktwyw.github.io/computational-materials-software/>** (hosted on GitHub Pages)

Source: <https://github.com/ktwyw/computational-materials-software>

## What's in the repository

| File | Purpose |
|---|---|
| `index.html` | The whole site: layout, styling and client-side search in one file (no build step, no dependencies). |
| `software_master.json` | The directory itself: one JSON array, one object per package. This is the only file most contributors need to touch. |

The page fetches `software_master.json` at load time, so any merged change to the data shows up on the next deploy.

## Domains covered

The directory currently lists 88 packages. Counts below are per domain; a package that spans two domains is counted in each.

* **Electronic structure & quantum chemistry** (42) – plane-wave DFT, localized Gaussian orbitals, all-electron LAPW, quantum Monte Carlo and many-body methods (VASP, Quantum ESPRESSO, ORCA, PySCF, CP2K, WIEN2k, …).
* **Molecular dynamics & multiscale modeling** (41) – ab initio, all-atom, coarse-grained and polarizable MD, machine-learned potentials and enhanced sampling (GROMACS, LAMMPS, OpenMM, DeePMD-kit, MACE, PLUMED, …).
* **Monte Carlo & kinetics** (13) – GCMC and Gibbs-ensemble codes, continuous fractional component MC, lattice and adaptive kinetic Monte Carlo (RASPA, GOMC, Cassandra, Zacros, kmcos, SPPARKS, …).
* **Phase field & mesoscale** (7) – multiphase-field solidification, precipitate coarsening and coupled mechanics (MOOSE, PRISMS-PF, MICRESS, OpenPhase, FiPy, …).

A package can belong to more than one domain (CP2K and Quantum ESPRESSO are listed under both electronic structure and molecular dynamics, for example); it appears in each tab but is stored once.

## Run it locally

Browsers refuse to `fetch()` a local file when `index.html` is opened directly, so serve the folder over HTTP:

```bash
git clone https://github.com/ktwyw/computational-materials-software.git
cd computational-materials-software
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy to GitHub Pages

1. Push the repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment → Source** choose *Deploy from a branch*, pick `main` and `/ (root)`, then save.
4. The site is live at <https://ktwyw.github.io/computational-materials-software/> within a minute or two of each push.

The "Contribute on GitHub" button in the header detects a `*.github.io` host and links to the repository automatically. If you host elsewhere, edit the `href` of `#contribute-link` in `index.html`.

## Adding or updating a package

1. Fork [this repository](https://github.com/ktwyw/computational-materials-software/fork) and open `software_master.json`.
2. Add a new object (or edit an existing one) following the schema below. Keep `id` unique, lowercase and hyphenated.
3. Set `domains` to every pillar the package belongs to.
4. Check that `website` and `repository` resolve, then open a [pull request](https://github.com/ktwyw/computational-materials-software/pulls) with a one-line summary. Spotted a mistake but don't want to edit JSON? [Open an issue](https://github.com/ktwyw/computational-materials-software/issues) instead.

```json
{
  "id": "package-slug",
  "name": "Package Name",
  "domains": ["electronic_structure"],
  "website": "https://example.org",
  "repository": "https://github.com/org/repo",
  "license": "GPL-3.0",
  "open_source": true,
  "category": "Plane-wave DFT",
  "primary_methods": ["DFT", "GW"],
  "basis_or_model": "Plane waves + PAW",
  "system_type": "Periodic (3D, 2D, 1D)",
  "gpu_support": true,
  "hardware_acceleration": ["NVIDIA CUDA", "MPI"],
  "primary_language": "Fortran",
  "description": "One or two sentences on what the code does and what it is for."
}
```

Field notes:

* `domains` – any of `electronic_structure`, `molecular_dynamics`, `monte_carlo`, `phase_field`.
* `repository` – `null` when the source is not publicly hosted.
* `open_source` – `true` only for OSI-style licenses. Codes that are free for academics but closed-source stay `false`; the page groups them under "Free for academics" by reading the `license` text.
* `category` – a short human-readable subcategory shown under the name (e.g. "All-atom MD", "Lattice kinetic MC"). Keep it consistent with existing entries where possible.
* `primary_methods` – include the common abbreviation in parentheses, e.g. `"Grand canonical MC (GCMC)"`, so searches for the abbreviation work.
* `basis_or_model` – basis set for electronic-structure codes, force fields or ML architectures for MD, ensembles for MC, discretization for phase field.

## License

Code and web assets are released under the [MIT License](LICENSE). Package metadata is compiled from each project's public documentation and remains the property of its authors.
