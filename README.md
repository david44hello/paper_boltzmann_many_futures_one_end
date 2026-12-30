# The Gismondi–Golding–Novack (2026) Nonuniqueness Conjecture Holds for Planar Hard-Sphere Boltzmann Gases: Many Futures, One Equilibrium

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-30)  
**Permanent record:** https://mathpreprints.org/ZSPNB.NMXKW  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25797213  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25797212

## Abstract

Does the initial state of a gas determine its future? Gismondi, Golding and Novack conjectured in 2026 that renormalized solutions of the Boltzmann equation are not unique for a dense class of initial data. We prove this for hard spheres in a periodic box and states that depend on one space variable and on three velocity components: there is a dense set of initial states with finite mass, energy and entropy such that each of them has a continuum of different renormalized solutions with the usual inequalities for the energy and the entropy. The conservation of the total mass, momentum and energy and the theorem of Boltzmann on the entropy, which holds for all these solutions even with equality, do not select one of them. But all of them have the same end. In 1994 Lions called it a major open question to show that the limits of such solutions for large times are unique, and he expected that the initial energy determines the temperature. We prove this for hard spheres and one space variable: every renormalized solution with the usual inequalities for the energy and the entropy has integrable collision terms, it conserves the energy, and it converges to the Maxwellian with the mass, the momentum and the energy of the initial state. Nothing is small. The same is true between two perfect mirrors, where the limit is at rest in the direction perpendicular to them. For initial states that are bounded with a weight in the velocity the convergence was known. On the other hand, in this class of solutions an initial state has only one future if it lies below a state F(x) e^(−c|v|²) with finite mass and entropy, where F may be infinite at a point. So a high density in the space does no harm if the velocities are spread. Bounded states that decay fast enough for large velocities have only one future too, and so has every state in a set that is large in the sense of Baire. The reason for the nonuniqueness is a cascade in a row of smaller and smaller cold drops of gas: a particle that crosses a drop slowly enough collides with a probability near one, however small the mass of the drop is, and two particles come out and cross the next larger drop. So a seed whose mass tends to zero has an effect that does not tend to zero.

## Contents

- `paper/boltzmann_many_futures_one_end_v1.pdf`: the paper (v1, 50 pages).
- `paper/boltzmann_many_futures_one_end_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 15:35:07 UTC` (verified) | Bitcoin (OpenTimestamps): Pending Bitcoin confirmation (submitted `2026-12-30 15:35 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
