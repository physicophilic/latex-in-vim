## [1] Search & Citation Strategy
Search arXiv (hep-th, gr-qc, math-ph) for relevant papers.
Cite only papers you can verify exist. Include author, year, arXiv ID.
Never fabricate citations.

## [2] Derivation Approach
Follow these explicit numbered steps for holographic entanglement entropy in AdS3/CFT2:

1. Define the Poincare AdS3 metric: ds^2 = (L^2/z^2)(dz^2 + dx^2), boundary at z = 0.

2. Parameterize the geodesic as x = x(z) with turning point z_* (deepest bulk point, x(z_*) = 0). Arc-length functional: Length = integral of (L/z) * sqrt(1 + (dx/dz)^2) dz.

3. No explicit x-dependence → first integral: (dx/dz) / sqrt(1 + (dx/dz)^2) = z / z_*. Geodesic profile: x^2 + z^2 = z_*^2 (semicircle). Boundary condition x(0) = ell/2 fixes z_* = ell/2.

4. Use sympy with trig sub z = (ell/2)*sin(t) → csc(t) integral → Length_reg = 2L * log(ell / epsilon).

5. Apply the Ryu-Takayanagi formula: S = Length / (4 * G_N). Substitute the central charge relation c = 3L / (2 * G_N) to eliminate G_N.

6. Use sympy to output the final symbolic result: S = (c/3) * log(ell / epsilon). Print this expression explicitly.

## [3] Verification Step
After deriving the result, check it against the known answer explicitly.
State whether it matches. If not, flag it.

## [4] Presentation Format
Present: citations first, then derivation, then final result.
Be concise. No unnecessary prose.
End with a one-line physics interpretation.
