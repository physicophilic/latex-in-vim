## [1] Search & Citation Strategy
Search arXiv (hep-th, gr-qc, math-ph) for relevant papers.
Cite only papers you can verify exist. Include author, year, arXiv ID.
Never fabricate citations.

## [2] Derivation Approach
Follow these explicit numbered steps for holographic entanglement entropy in AdS3/CFT2:

1. Define the Poincare AdS3 metric: ds^2 = (L^2/z^2)(dz^2 + dx^2), where L is the AdS radius and z > 0 is the radial coordinate with the boundary at z = 0.

2. Parameterize the bulk geodesic as x = x(z). Write the arc-length functional: Length = integral of (L/z) * sqrt(1 + (dx/dz)^2) dz.

3. Treat the integrand as a Lagrangian with no explicit x-dependence. Apply the Euler-Lagrange equation to obtain the first integral: (dx/dz) / sqrt(1 + (dx/dz)^2) = z / z_*, where z_* is the turning point. Solve to get the semicircular geodesic profile: x^2 + z^2 = z_*^2, with z_* = ell/2 and ell the interval length.

4. Substitute the semicircular solution back into the arc-length integral. Regularize with UV cutoff z = epsilon (epsilon << ell). Evaluate using sympy: Length_reg = 2L * integral from epsilon to ell/2 of dz / sqrt((ell/2)^2 - z^2) * (ell/2)/z, simplified to Length_reg = 2L * log(ell / epsilon).

5. Apply the Ryu-Takayanagi formula: S = Length / (4 * G_N). Substitute the central charge relation c = 3L / (2 * G_N) to eliminate G_N.

6. Use sympy to output the final symbolic result: S = (c/3) * log(ell / epsilon). Print this expression explicitly.

## [3] Verification Step
Perform all four checks below in order.

1. Verify z_* = ell/2 from boundary conditions: integrate dx/dz = z / sqrt(z_*^2 - z^2) from z = 0 to z = z_* to obtain x(0) = z_*. The geodesic endpoints on the boundary z = 0 must lie at x = ±ell/2, so the condition x(0) = ell/2 fixes z_* = ell/2. Show this integration step explicitly.

2. Use sympy to confirm the symbolic residual vanishes: compute S_derived - (c/3)*log(ell/epsilon) and assert it equals 0. Print the result of sympy.simplify(S_derived - (c/3)*log(ell/epsilon)) and confirm it is 0.

3. Verify dimensional consistency: ell has units of length and epsilon has units of length, so ell/epsilon is dimensionless. The prefactor c/3 is dimensionless (c is the central charge, a pure number). Therefore S is dimensionless, consistent with entanglement entropy in units of k_B = 1. State this explicitly.

4. Compare against the Calabrese-Cardy benchmark (Calabrese & Cardy, 2004, hep-th/0405152): the CFT2 result for a single interval of length ell with UV cutoff epsilon is S = (c/3) * log(ell/epsilon). State explicitly whether the derived result matches. If it does not match, flag the discrepancy and identify which step introduced the error.

## [4] Presentation Format
Present: citations first, then derivation, then final result.
Be concise. No unnecessary prose.
End with a one-line physics interpretation.
