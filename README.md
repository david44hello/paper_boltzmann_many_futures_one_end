# The Gismondi–Golding–Novack (2026) Nonuniqueness Conjecture Holds for Hard Spheres: A Boltzmann Gas Can Have Many Futures

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v2` (2026-12-30)  
**Permanent record:** https://mathpreprints.org/ZSPNB.NMXKW  
**Preprint (Zenodo, v2):** https://doi.org/10.5281/zenodo.25801987  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25797212

## Abstract

Does the initial state of a gas determine its future? Gismondi, Golding and Novack conjectured in 2026 that renormalized solutions of the Boltzmann equation are not unique for a dense class of initial data. We prove this for hard spheres, in the whole space and in a periodic box with one, two or three space variables: there is a dense set of initial states with finite mass, energy and entropy (and in the whole space with a finite second moment in the position) such that each of them has a continuum of different renormalized solutions with the usual inequalities for the energy and the entropy. These solutions separate in a short time, and during this time all of them satisfy the equation itself, with integrable collision terms, and they conserve the mass, the momentum and the energy, also locally. In a periodic box with one space variable all these futures have the same end. In 1994 Lions called it a major open question to show that the limits of such solutions for large times are unique, and he expected that the initial energy determines the temperature. We prove this for hard spheres in a periodic box with one space variable: every renormalized solution with the usual inequalities for the energy and the entropy has integrable collision terms, it conserves the energy, it satisfies the theorem of Boltzmann on the entropy with equality, and if its mass is positive, it converges to the Maxwellian with the mass, the momentum and the energy of the initial state. So there neither the conservation laws nor the theorem on the entropy select one of the futures. Nothing is small. With one space variable the convergence holds also between two perfect mirrors, where the limit is at rest in the direction perpendicular to them. For initial states that are bounded with a weight in the velocity the convergence was known. On the other hand, in a periodic box with one space variable an initial state has only one future if it lies below a state F(x) exp(−c|v|²) with finite mass and entropy, where F may be infinite at a point, and so has every state in a set that is large in the sense of Baire. The same three authors also conjectured that there are steady renormalized solutions that are not Maxwellians. For hard spheres in a periodic box with one space variable the only steady renormalized solutions with finite mass, energy and entropy are zero and the Maxwellians, and here we suppose no inequality for the entropy. With more space variables this question is open. The reason for the nonuniqueness is a cascade in a row of smaller and smaller cold drops of gas. A particle that crosses a drop slowly enough collides with a probability near one, however small the mass of the drop is. Two particles come out, and nearly each of them collides in the next larger drop. So a seed whose mass tends to zero has an effect that does not tend to zero. In three space variables the drops are thin layers, and the approximate solutions are enclosed between two functions that we construct with one space variable: one contains only what surely happens, the other one everything that can happen.

## Contents

- `paper/boltzmann_many_futures_one_end_v2.pdf`: the paper (v2, 73 pages).
- `paper/boltzmann_many_futures_one_end_v2.tex`: its LaTeX source.
- `lean/`: placeholder folder (will hold the Lean proof of this paper when available).
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_boltzmann_many_futures_one_end/blob/main/timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](https://github.com/david44hello/paper_boltzmann_many_futures_one_end/blob/main/timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 15:35:07 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982329** (`2026-12-30 16:44:07 UTC`)
- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_boltzmann_many_futures_one_end/blob/main/timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](https://github.com/david44hello/paper_boltzmann_many_futures_one_end/blob/main/timestamps/v2/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 17:55:01 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982337** (`2026-12-30 18:18:21 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
