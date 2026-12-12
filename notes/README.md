# Time-scale notes

Each note lives in its own repository, so that the Archive of Formalized Time Scales (AFTS) can verify it and Zenodo can give it a DOI. Each repository also appears as a folder in this directory: a git submodule pinned to the commit that AFTS verified. Clicking a folder on GitHub opens that commit of the note's repository.

To add a note, create its repository, then run

```
git submodule add https://github.com/texasautiger/<repo> notes/<repo>
git -C notes/<repo> checkout <commit>
git add .gitmodules notes/<repo>
```

and add an entry below.

## Trapping solutions between upper and lower solutions on a time scale

John M. Davis · December 10, 2026

A proof note on Bohner and Peterson’s Theorem 6.54. A mixed time scale exposes a discontinuity in the modified forcing in the printed proof. A Green operator with two time arguments gives the existence result. The counterexample and the repaired theorem have been checked in Lean against the Archive of Formalized Time Scales (AFTS).

[Proof repository](https://github.com/texasautiger/upper-lower-solutions-654) · [Read the PDF](https://github.com/texasautiger/upper-lower-solutions-654/blob/7bd138489dd90333b7bbd32f72a0a0209a8aef5b/paper/upper-lower-solutions.pdf) · [Lean verification audit](https://github.com/texasautiger/upper-lower-solutions-654/blob/7bd138489dd90333b7bbd32f72a0a0209a8aef5b/audit.txt)

**Status:** Posted on AFTS as [AFTS-N-2026-003](https://timescales.org/archive.html#AFTS-N-2026-003) · DOI [10.5281/zenodo.25079938](https://doi.org/10.5281/zenodo.25079938).

## Backward jumps in time scale continuation: a finite dimensional estimate and a Banach space counterexample

John M. Davis · December 10, 2026

A small extension of Bohner and Peterson’s Corollary 8.22. The predecessor estimate follows in finite dimension. In a separable infinite dimensional Banach space, a bijective jump map has a unique predecessor of zero of norm 2, exceeding the bound of 3/4. Its solution exists at every integer time.

[Proof repository](https://github.com/texasautiger/backward-jumps-822) · [Read the PDF](https://github.com/texasautiger/backward-jumps-822/blob/87b57b978c8906ef7559830f5b1bb355f900606e/paper/backward-jumps-822.pdf) · [LaTeX source](https://github.com/texasautiger/backward-jumps-822/blob/87b57b978c8906ef7559830f5b1bb355f900606e/paper/backward-jumps-822.tex) · [Lean verification audit](https://github.com/texasautiger/backward-jumps-822/blob/87b57b978c8906ef7559830f5b1bb355f900606e/audit.txt)

**Status:** Posted on AFTS as [AFTS-N-2026-002](https://timescales.org/archive.html#AFTS-N-2026-002) · DOI [10.5281/zenodo.25079934](https://doi.org/10.5281/zenodo.25079934).

## Reid's roundabout theorem on time scales: one-sided dense points matter

John M. Davis · December 10, 2026

A correction note on Bohner and Peterson’s Theorem 7.43 (and Theorem 6.47, whose proof uses it), which the book states without proof. With the book’s definition of a dense point, the implication from disconjugacy to positivity of the quadratic functional fails: on T = [0, 1] ∪ {2}, the equation x^ΔΔ + π² x^σ = 0 is disconjugate, yet the functional vanishes on an admissible pair. The repaired theorem adds invertibility of the principal solution at one-sided dense points. It has been checked in Lean against the Archive of Formalized Time Scales (AFTS).

[Proof repository](https://github.com/texasautiger/lean-reid-roundabout) · [Read the PDF (DOI)](https://doi.org/10.5281/zenodo.25072307) · [PDF on GitHub](https://github.com/texasautiger/lean-reid-roundabout/blob/32550bb6b289af889c7844216e1d1e8b1744959d/paper/reid-roundabout-note.pdf) · [LaTeX source](https://github.com/texasautiger/lean-reid-roundabout/blob/32550bb6b289af889c7844216e1d1e8b1744959d/paper/reid-roundabout-note.tex) · [Lean axiom audit](https://github.com/texasautiger/lean-reid-roundabout/blob/32550bb6b289af889c7844216e1d1e8b1744959d/scripts/audit_axioms.lean)

**Status:** Posted on AFTS as [AFTS-N-2026-001](https://timescales.org/archive.html#AFTS-N-2026-001) · DOI [10.5281/zenodo.25072307](https://doi.org/10.5281/zenodo.25072307).

## A jump-multiplier criterion for Levinson dichotomy on isolated time scales

John M. Davis · December 11, 2026

Example 5.86 already states the limiting multiplier criterion on isolated time scales. The note gives a direct proof on an isolated tail and an example on the dyadic scale where (5.61) holds and (5.75) fails on every tail.

[Pinned proof repository](https://github.com/texasautiger/jump-multiplier-criterion/tree/78f183c48c7998b65d6c9c5c36c51ae95e3ce53b) · [Read the PDF](https://github.com/texasautiger/jump-multiplier-criterion/blob/78f183c48c7998b65d6c9c5c36c51ae95e3ce53b/paper/jump-multiplier-criterion.pdf) · [LaTeX source](https://github.com/texasautiger/jump-multiplier-criterion/blob/78f183c48c7998b65d6c9c5c36c51ae95e3ce53b/paper/jump-multiplier-criterion.tex) · [Lean axiom audit](https://github.com/texasautiger/jump-multiplier-criterion/blob/78f183c48c7998b65d6c9c5c36c51ae95e3ce53b/audit.txt)

**Status:** Submitted to AFTS Tier 3 as a small extension in [issue #35](https://github.com/timescales-lean/TimeScales/issues/35).

## Uniqueness under ordinary nondecrease for a Dirichlet problem on time scales

John M. Davis · December 11, 2026

A small extension of Bohner and Peterson’s Theorem 6.57. Ordinary nondecrease of the forcing yields existence and uniqueness of solution values on the closed boundary interval. A real example has distinct solutions with identical initial data although its Dirichlet solution with zero boundary data is unique.

[Pinned proof repository](https://github.com/texasautiger/nondecreasing-dirichlet-657/tree/f5865bd37d75b0d65c0d4d5308f4280a78ace584) · [Read the PDF](https://github.com/texasautiger/nondecreasing-dirichlet-657/blob/f5865bd37d75b0d65c0d4d5308f4280a78ace584/paper/nondecreasing-dirichlet-657.pdf) · [LaTeX source](https://github.com/texasautiger/nondecreasing-dirichlet-657/blob/f5865bd37d75b0d65c0d4d5308f4280a78ace584/paper/nondecreasing-dirichlet-657.tex) · [Lean axiom audit](https://github.com/texasautiger/nondecreasing-dirichlet-657/blob/f5865bd37d75b0d65c0d4d5308f4280a78ace584/audit.txt)

**Status:** Prepared for AFTS Tier 3. The theorem and example were checked locally with Lean 4.36.0.

## Propagation of contact between lower and upper solutions on time scales

John M. Davis · December 11, 2026

A clarification of the endpoint step in Bohner and Peterson’s Theorem 6.59. On the mixed time scale `[-1,0] ∪ {1,2}`, the double forward jump omits 0 and 1. The note proves how agreement at the available endpoints determines the missing barrier values under the ambient AFTS hypotheses.

[Pinned proof repository](https://github.com/texasautiger/barrier-contact-659/tree/542295a979fb930d331e8eec14e7de176cd5fd12) · [Read the PDF](https://github.com/texasautiger/barrier-contact-659/blob/542295a979fb930d331e8eec14e7de176cd5fd12/paper/barrier-contact.pdf) · [LaTeX source](https://github.com/texasautiger/barrier-contact-659/blob/542295a979fb930d331e8eec14e7de176cd5fd12/paper/barrier-contact.tex) · [Lean axiom audit](https://github.com/texasautiger/barrier-contact-659/blob/542295a979fb930d331e8eec14e7de176cd5fd12/audit.txt)

**Status:** Prepared for AFTS Tier 3. The contact theorem and mixed example were checked locally with Lean 4.36.0.

## Second order initial data at a terminal jump on a time scale

John M. Davis · December 11, 2026

A clarification of the uniqueness conclusion of Bohner and Peterson’s Theorem 3.4. Continuity of the velocity on the first derivative domain suffices for uniqueness on the whole time scale. The textbook’s iterated derivative gives this continuity. An example on `[0,1] ∪ {2}` shows where the original Chapter 3 formulation can lose uniqueness.

[Pinned proof repository](https://github.com/texasautiger/terminal-jump-34/tree/a50c9948daeb7014594b91fef8e0b724325ef24d) · [Read the PDF](https://github.com/texasautiger/terminal-jump-34/blob/a50c9948daeb7014594b91fef8e0b724325ef24d/paper/initial-data-terminal-jump.pdf) · [LaTeX source](https://github.com/texasautiger/terminal-jump-34/blob/a50c9948daeb7014594b91fef8e0b724325ef24d/paper/initial-data-terminal-jump.tex) · [AFTS patch](https://github.com/texasautiger/terminal-jump-34/blob/a50c9948daeb7014594b91fef8e0b724325ef24d/patches/Theorem34-AFTS.patch) · [Lean axiom audit](https://github.com/texasautiger/terminal-jump-34/blob/a50c9948daeb7014594b91fef8e0b724325ef24d/audit.txt)

**Status:** Prepared for AFTS Tier 3. The uniqueness theorem and terminal jump example were checked locally with Lean 4.36.0.

## The sign of the conjugate Green function at a terminal jump

John M. Davis · December 11, 2026

A correction to the strict negativity assertion in Bohner and Peterson’s Theorem 4.80. At an interior pair the canonical conjugate Green function is strictly negative exactly when the forward jump of the source lies before the right boundary. When the jump reaches the boundary, the entire column vanishes. The Lean proof verifies the mixed example on `{0,1} ∪ [2,3]` against the printed hypotheses.

[Pinned proof repository](https://github.com/texasautiger/green-sign-480/tree/180b0a08bc42e9c187b023bb7d49409ade1b030c) · [Read the PDF](https://github.com/texasautiger/green-sign-480/blob/180b0a08bc42e9c187b023bb7d49409ade1b030c/paper/green-sign-480.pdf) · [LaTeX source](https://github.com/texasautiger/green-sign-480/blob/180b0a08bc42e9c187b023bb7d49409ade1b030c/paper/green-sign-480.tex) · [Lean proof](https://github.com/texasautiger/green-sign-480/blob/180b0a08bc42e9c187b023bb7d49409ade1b030c/GreenSign480.lean) · [Lean axiom audit](https://github.com/texasautiger/green-sign-480/blob/180b0a08bc42e9c187b023bb7d49409ade1b030c/audit.txt)

Prepared for AFTS Tier 3. Verified locally with Lean 4.36.0.

## The endpoint in Jacobi’s condition on a time scale

John M. Davis · December 11, 2026

A correction to the necessity direction of Bohner and Peterson’s Theorem 5.57. On [0,1] ∪ {2}, the Dirichlet functional is positive definite and the principal solution is invertible on (0,1], yet the sign test in Definition 5.56 gives D(1) = −1. Lean checks all three claims for the same coefficients.

[Pinned proof repository](https://github.com/texasautiger/jacobi-endpoint-557/tree/266c866ef8319d92955006d58f20f54aa3d8c68a) · [Read the PDF](https://github.com/texasautiger/jacobi-endpoint-557/blob/266c866ef8319d92955006d58f20f54aa3d8c68a/paper/jacobi-endpoint-557.pdf) · [LaTeX source](https://github.com/texasautiger/jacobi-endpoint-557/blob/266c866ef8319d92955006d58f20f54aa3d8c68a/paper/jacobi-endpoint-557.tex) · [Lean proof](https://github.com/texasautiger/jacobi-endpoint-557/blob/266c866ef8319d92955006d58f20f54aa3d8c68a/Jacobi557.lean) · [Lean axiom audit](https://github.com/texasautiger/jacobi-endpoint-557/blob/266c866ef8319d92955006d58f20f54aa3d8c68a/audit.txt)

Prepared for AFTS Tier 3. Verified locally with Lean 4.36.0.

## Endpoint dependence of the spectrum on the integer time scale

John M. Davis · December 12, 2026

A correction to the characteristic divergence assertion of Theorem 4.100. For the same normalized integer example, the right boundary at ρ(b) gives every real parameter as an eigenvalue, while the boundary at b gives an empty spectrum. Lean verifies (4.55) and the vanishing generalized zero count.

[Pinned proof repository](https://github.com/texasautiger/endpoint-spectrum-4100/tree/758dbb304de9abd4c1e84cf2daddda37459c0ed3) · [Read the PDF](https://github.com/texasautiger/endpoint-spectrum-4100/blob/758dbb304de9abd4c1e84cf2daddda37459c0ed3/paper/characteristic-limit-4100.pdf) · [LaTeX source](https://github.com/texasautiger/endpoint-spectrum-4100/blob/758dbb304de9abd4c1e84cf2daddda37459c0ed3/paper/characteristic-limit-4100.tex) · [Lean proof](https://github.com/texasautiger/endpoint-spectrum-4100/blob/758dbb304de9abd4c1e84cf2daddda37459c0ed3/Characteristic4100.lean) · [Lean axiom audit](https://github.com/texasautiger/endpoint-spectrum-4100/blob/758dbb304de9abd4c1e84cf2daddda37459c0ed3/audit.txt)

Prepared for AFTS Tier 3.
