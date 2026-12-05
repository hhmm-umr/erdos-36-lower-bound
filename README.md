# A Certified Lower Bound of 0.380580 for Erdős's Minimum Overlap Problem (Erdős Problem #36)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue)](lean-toolchain)
[![Palomar Registry](https://img.shields.io/badge/Palomar-PALOMAR--2026--12--05--000043-brightgreen)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-05-000043&version=1)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24859697.svg)](https://doi.org/10.5281/zenodo.24859697)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-lightgrey)](LICENSE)

## Abstract & Main Result

In 1955, Paul Erdős posed the **Minimum Overlap Problem** (Erdős Problem #36): given a partition of $`\{1, 2, \dots, 2N\}`$ into two complementary subsets $`A \sqcup B`$ of equal cardinality $`\lvert A \rvert = \lvert B \rvert = N`$, let

```math
\mathrm{Overlap}(A, B, k) := \lvert \{(a, b) \in A \times B : a - b = k\} \rvert, \qquad \mathrm{MaxOverlap}(A, B) := \sup_{k \in \mathbb{Z}} \mathrm{Overlap}(A, B, k),
```

and define $`M(N) := \min_{(A, B)} \mathrm{MaxOverlap}(A, B)`$ over all balanced partitions of $`\{1, \dots, 2N\}`$. The central problem is to determine the asymptotic constant $`c = \lim_{N \to \infty} M(N) / N`$, whose existence was established by Haugland (1996).

We establish and formally verify in Lean 4 a new lower bound of $`38058 / 100000 = 0.380580`$ holding for **every** positive integer $`N \ge 1`$ (with zero asymptotic error term):

> **Theorem 1 (Finite-$`N`$ Minimum Overlap Lower Bound).**
> For every integer $`N \ge 1`$ and every balanced partition $`A \sqcup B = \{1, \dots, 2N\}`$ with $`\lvert A \rvert = \lvert B \rvert = N`$, we have $`M(N) / N \ge 38058 / 100000 = 0.380580`$.

```math
\frac{M(N)}{N} \ge \frac{38058}{100000} = 0.380580 \qquad \text{for every integer } N \ge 1.
```

> **Corollary 2 (Asymptotic Lower Bound).**
> Taking the limit inferior as $`N \to \infty`$ yields $`\liminf_{N \to \infty} M(N) / N \ge 38058 / 100000 = 0.380580`$, strictly improving upon Ethan Patrick White (2022, $`0.379005`$), Kim–Pilanci (2026, $`0.37912`$), and Liam Price (2026, $`0.38055470`$).

This resolves the open lower-bound variant `Erdos36.erdos_36.variants.lower` from `FormalConjectures/ErdosProblems/36.lean` with the explicit rational answer $`c = 38058 / 100000`$.

Every step of the proof — including all discrete-to-continuous embeddings, Fejér–Riesz sum-of-squares positivity, exact rank-40 Chebyshev bilinear factorization, $`L^2`$-square completion, 121-bit fixed-point diagonal dominance, and 36-bit trigonometric interval enclosures — is mechanically verified in **Lean 4 (`v4.36.0`)** with **Mathlib (`v4.36.0`)**, with **zero `sorry`**, **zero `admit`**, **zero `native_decide`**, **zero compiler warnings** (`lake --wfail build`), no heartbeat or recursion-depth overrides, and strictly the three standard axioms `[propext, Classical.choice, Quot.sound]`.

### Headline Formalized Theorems

| Theorem | Module | Mathematical Statement |
| :--- | :--- | :--- |
| `minOverlap_lower_bound` | [`Erdos36LowerBound.lean`](Erdos36LowerBound.lean) | For every integer $`N \ge 1`$, $`\frac{38058}{100000} \le \frac{M(N)}{N}`$. |
| `Erdos36.erdos_36_lower_liminf` | [`Erdos36LowerBound.lean`](Erdos36LowerBound.lean) | $`\frac{38058}{100000} \le \liminf_{N \to \infty} \frac{M(N)}{N}`$. |
| `Erdos36.erdos_36.variants.lower` | [`Erdos36LowerBound.lean`](Erdos36LowerBound.lean) | **Erdős Problem #36 (upstream lower-bound variant):** witnesses $`c = \frac{38058}{100000} > 0.379005`$ with $`c \le \liminf_{N \to \infty} \frac{M(N)}{N}`$. |
| `Erdos36.erdos_36_lower_exists` | [`Erdos36LowerBound.lean`](Erdos36LowerBound.lean) | Explicit witness of strict improvement over $`0.38055470`$: $`\exists c > 0.38055470,\; c \le \liminf_{N \to \infty} \frac{M(N)}{N}`$. |
| `Erdos36.Regime1.regime1_lower_bound` | [`Regime1.lean`](Erdos36LowerBound/Regime1.lean) | **Regime I:** for $`0 \le \mu_f \le \frac{81}{25000}`$, $`\frac{\mathrm{MaxOverlap}(A, B)}{N} \ge \frac{38058}{100000}`$ via a pure-rational $`40 \times 40`$ Chebyshev certificate. |
| `Erdos36.Regime2.regime2_lower_bound` | [`Regime2.lean`](Erdos36LowerBound/Regime2.lean) | **Regime II:** for $`\frac{81}{25000} \le \mu_f \le \frac{11}{50}`$, $`\frac{\mathrm{MaxOverlap}(A, B)}{N} \ge \frac{38058}{100000}`$ via three trigonometric certificates. |
| `Erdos36.regime3_lower_bound` | [`Regime3.lean`](Erdos36LowerBound/Regime3.lean) | **Regime III:** for $`\frac{11}{50} \le \mu_f`$, $`\frac{\mathrm{MaxOverlap}(A, B)}{N} \ge \frac{38058}{100000}`$ via Moser's variance inequality. |

---

## Context & Historical Progression

The following table summarizes lower and upper bounds on the minimum overlap constant $`c = \lim_{N \to \infty} M(N) / N`$:

| Reference | Bound | Direction | Method |
| :--- | :--- | :--- | :--- |
| Erdős (1955) | $`1/4 = 0.25000`$ | Lower | Elementary averaging over differences |
| Scherk (1955) | $`1 - 1/\sqrt{2} \approx 0.29289`$ | Lower | Written communication (reported in Moser 1959) |
| Świerczkowski (1958) | $`(4 - \sqrt{6})/5 \approx 0.31010`$ | Lower | Continuous intersection inequality |
| Moser (1959) | $`\sqrt{4 - \sqrt{15}} \approx 0.35639`$ | Lower | Second-moment / variance method |
| White (2022) | $`0.379005`$ | Lower | Elementary Fourier analysis and convex optimization |
| Kim–Pilanci (2026) | $`0.37912`$ | Lower | Convex duality refinement |
| Liam Price (2026) | $`0.38055470`$ | Lower | Duality certificate optimization |
| **This repository** | **`38058 / 100000 = 0.380580`** | **Lower (all $`N \ge 1`$)** | **Zero-tail rank-40 Chebyshev operator certificate + 3 trig bins + Moser variance (full Lean 4 proof)** |
| Erdős (1955) | $`1/2 = 0.50000`$ | Upper | Block construction $`A = \{N/2 + 1, \dots, 3N/2\}`$ |
| Motzkin–Ralston–Selfridge (1956) | $`2/5 = 0.40000`$ | Upper | Explicit step-function construction |
| Haugland (1996) | $`0.382002988\ldots`$ | Upper | Continuous step-function optimization; proved existence of $`c`$ |
| Haugland (2022) | $`0.380926853\ldots`$ | Upper | Refined piecewise step-function construction |

---

## Mathematical Proof Overview

### 1. Exact Finite-$`N`$ Discrete-to-Continuous Embedding

For any $`N \ge 1`$ and balanced partition $`A \sqcup B = \{1, \dots, 2N\}`$ with $`\lvert A \rvert = \lvert B \rvert = N`$, partition $`(-1, 1]`$ into $`2N`$ cells $`I_j = (-1 + (j - 1)/N, -1 + j/N]`$ ($`1 \le j \le 2N`$) and define step functions

```math
f := \sum_{a \in A} \mathbf{1}_{I_a}, \qquad g := \sum_{b \in B} \mathbf{1}_{I_b}, \qquad h := f - g \in \{-1, +1\} \text{ on } (-1, 1],
```

together with the continuous piecewise-linear tent cross-correlation

```math
\Lambda(t) := \sum_{a \in A} \sum_{b \in B} \frac{1}{N}\,\max\Bigl(1 - \Bigl\lvert N t - (a - b) \Bigr\rvert,\; 0\Bigr) \qquad (t \in \mathbb{R}).
```

In [`Erdos36LowerBound/Embedding.lean`](Erdos36LowerBound/Embedding.lean), all moment, Fourier, and bilinear identities are derived directly from the 1D Fundamental Theorem of Calculus (without Fubini or asymptotic approximation):

1. $`\Lambda(t) \ge 0`$, $`\Lambda(t) = 0`$ for $`\lvert t \rvert \ge 2`$, $`\int_{-2}^2 \Lambda(t)\,dt = 1`$, and $`\Lambda(t) \le \mathrm{MaxOverlap}(A, B) / N`$ for all $`t \in \mathbb{R}`$.
2. Setting $`\mu_f := \int_{-1}^1 x f(x)\,dx = \frac{1}{2}\int_{-1}^1 x h(x)\,dx`$, the discrete reflection $`x \mapsto 2N + 1 - x`$ preserves $`\mathrm{MaxOverlap}(A, B)`$ and negates $`\mu_f`$, reducing without loss of generality to $`\mu_f \ge 0`$.
3. Exact moments: $`\int_{-2}^2 t\,\Lambda(t)\,dt = 2\mu_f`$ and $`\int_{-2}^2 t^2\,\Lambda(t)\,dt = \frac{2}{3} + 2\mu_f^2`$, giving $`\mathrm{Var}\,(\Lambda) = \frac{2}{3} - 2\mu_f^2`$.
4. Exact Fourier inequalities: $`\int_{-2}^2 \sin(m \pi t)\,\Lambda(t)\,dt = 0`$ for every integer $`m \ge 1`$, and for every $`\xi \ne 0`$ and $`\alpha \in \mathbb{R}`$,

```math
\int_{-2}^2 \bigl(\cos(\xi t) - \alpha \sin(\xi t)\bigr)\,\Lambda(t)\,dt \le (1 + \alpha^2)\left(\frac{\sin \xi}{\xi}\right)^2.
```

5. Exact bilinear identity: for every continuous even kernel $`w : \mathbb{R} \to \mathbb{R}`$,

```math
\int_{-2}^2 w(t)\,\Lambda(t)\,dt = \frac{1}{4}\int_{-2}^2 (2 - \lvert t \rvert)\,w(t)\,dt - \frac{1}{4}\int_{-1}^1 \int_{-1}^1 w(x - y)\,h(x) h(y)\,dy\,dx.
```

We partition $`\mu_f \ge 0`$ into three contiguous exact-rational regimes covering all partitions:

- **Regime I** ($`0 \le \mu_f \le \frac{81}{25000} = 0.00324`$): one zero-tail pure-rational $`40 \times 40`$ Chebyshev operator certificate.
- **Regime II** ($`\frac{81}{25000} \le \mu_f \le \frac{11}{50} = 0.22000`$): three elementary trigonometric dual-weight certificates.
- **Regime III** ($`\frac{11}{50} \le \mu_f`$): Moser's variance inequality.

---

### 2. Regime I ($`0 \le \mu_f \le 81 / 25000`$): Pure-Rational Rank-40 Chebyshev Operator Proof

Regime I uses **100% pure rational algebra** — zero $`\pi`$, zero trigonometric functions, zero Sobolev/Poincaré tail estimates, zero matrix inversion, and zero spectral theory.

Let $`K = 40`$ and let $`q_0, \dots, q_{40} \in 10^{-9}\mathbb{Z}`$ be the explicit certificate coefficients in [`Erdos36LowerBound/Regime1Data.lean`](Erdos36LowerBound/Regime1Data.lean). Form the autocorrelation coefficients $`a_0 = \sum_{m=0}^K q_m^2`$ and $`a_d = 2\sum_{m=0}^{K-d} q_m q_{m+d}`$ ($`1 \le d \le K`$), and define the even degree-80 polynomial

```math
w(t) := \sum_{d=0}^K a_d\, T_{2d}(t/2).
```

> **Lemma 1 (Fejér–Riesz Sum-of-Squares Positivity).**
> With $`u := t^2/2 - 1`$, $`P_1(u) := \sum_{m=0}^K q_m T_m(u)`$, and $`P_2(u) := \sum_{m=1}^K q_m U_{m-1}(u)`$, we have the algebraic identity
> $`w(t) = P_1(u)^2 + \frac{t^2(4 - t^2)}{4}\,P_2(u)^2 \ge 0`$ for all $`t \in [-2, 2]`$.

> **Lemma 2 (Exact Rank-$`K`$ Bilinear Factorization — Zero Tail).**
> Running an exact bivariate Chebyshev Clenshaw recurrence yields rational symmetric matrices $`D_e \in \mathbb{Q}^{(K+1) \times (K+1)}`$ and $`D_o \in \mathbb{Q}^{K \times K}`$ such that
> $`w(x - y) = \sum_{j,l=0}^K D_e[j, l]\,T_{2j}(x) T_{2l}(y) + \sum_{j,l=0}^{K-1} D_o[j, l]\,T_{2j+1}(x) T_{2l+1}(y)`$
> identically. Splitting $`h = h_e + h_o`$ into even and odd parts and setting $`z_e = (\langle T_{2j}, h_e \rangle)_{j=1}^K`$ (noting $`\langle T_0, h_e \rangle = \int_{-1}^1 h_e = 0`$) and $`z_o = (\langle T_{2j+1}, h_o \rangle)_{j=0}^{K-1}`$ (with $`z_{o,0} = 2\mu_f`$) gives the exact identity
> $`\langle h, \mathcal{T}_w h \rangle = z_e^\top D_{e,1:,1:} z_e + z_o^\top D_o z_o`$.

> **Lemma 3 (Exact $`L^2`$-Square $`B`$-Completion — Zero Matrix Inversion).**
> Let $`p : [-1, 1] \to \mathbb{Q}_{>0}`$ be the even piecewise-constant weight on $`79`$ dyadic bins of denominator $`256`$ with exact Gram matrices $`G_e, G_o`$ of $`\{T_{2j}\}`$ and $`\{T_{2j+1}\}`$ in $`L^2([-1, 1], p(x)^{-1}\,dx)`$. For any matrices $`B_e \in \mathbb{Q}^{(K+1) \times K}`$ and $`B_o \in \mathbb{Q}^{K \times K}`$, expanding $`\int_{-1}^1 p(x)(h_e(x) - v_e(x))^2\,dx \ge 0`$ and $`\int_{-1}^1 p(x)(h_o(x) - v_o(x))^2\,dx \ge 0`$ yields
> $`\int_{-1}^1 p h_e^2 \ge z_e^\top (B_{e,1:,:} + B_{e,1:,:}^\top - B_e^\top G_e B_e) z_e`$ and $`\int_{-1}^1 p h_o^2 \ge z_o^\top (B_o + B_o^\top - B_o^\top G_o B_o) z_o`$.

> **Lemma 4 (Strictly Diagonally Dominant Cholesky Criterion — Zero Eigenvalues).**
> Define $`M_e := B_{e,1:,:} + B_{e,1:,:}^\top - B_e^\top G_e B_e - \frac{1}{4} D_{e,1:,1:}`$ and $`M_o := B_o + B_o^\top - B_o^\top G_o B_o - \frac{1}{4} D_o + \gamma e_0 e_0^\top`$ with $`\gamma = 83877 / 500000 = 0.167754`$. Given explicit dyadic Cholesky factors $`R_e, R_o \in 2^{-42}\mathbb{Z}^{40 \times 40}`$, both fixed-point remainders $`\tilde{E}_e = \tilde{M}_e - R_e^\top R_e`$ and $`\tilde{E}_o = \tilde{M}_o - R_o^\top R_o`$ are verified at 121-bit integer scale to satisfy the signed diagonal-dominance inequality $`\tilde{E}_{ii} \ge \sum_{j \ne i} \lvert \tilde{E}_{ij} \rvert + \eta`$ with an explicit rounding margin $`\eta > 0`$ absorbing the Frobenius-norm error from the 52-bit dyadic approximations of $`G_e, G_o, D_e, D_o`$. Every symmetric matrix satisfying $`E_{ii} \ge \sum_{j \ne i} \lvert E_{ij} \rvert`$ (with nonnegative diagonal) is positive semidefinite by pure sum-of-squares completion, giving

```math
\frac{\mathrm{MaxOverlap}(A, B)}{N} \ge \frac{I_w - \int_{-1}^1 p(x)\,dx - 4\gamma \mu_1^2}{Z_w} > \frac{38058}{100000} \qquad \left(\mu_1 = \frac{81}{25000}\right).
```

---

### 3. Regime II ($`81 / 25000 \le \mu_f \le 11 / 50`$): Three Trigonometric Dual-Weight Certificates

On each of three contiguous subintervals $`[\mu_{\mathrm{lo}}, \mu_{\mathrm{hi}}]`$, we construct an explicit smooth dual weight

```math
W(t) := c_0 + c_1 t + c_2 t^2 + \sum_m \gamma_m \sin(m \pi t) - \sum_j \lambda_j \bigl(\cos(\xi_j t) - \alpha_j \sin(\xi_j t)\bigr)
```

with $`c_2 \le 0`$, $`\lambda_j \ge 0`$, and closed-form antiderivative $`F(t)`$ ($`F' = W`$). By the moment and Fourier inequalities from `Embedding.lean`, concavity in $`\mu_f`$ gives an explicit lower bound on $`\int_{-2}^2 W(t)\,\Lambda(t)\,dt`$, while $`\Lambda \le M`$ gives $`\int_{-2}^2 W(t)\,\Lambda(t)\,dt \le M \int_{-2}^2 \max(W(t), 0)\,dt`$.

In [`Erdos36LowerBound/TrigBounds.lean`](Erdos36LowerBound/TrigBounds.lean), we build a 36-bit fixed-point (`2^36`) rigorous trigonometric enclosure using degree-11 (`sin`) / degree-10 (`cos`) Taylor polynomials (with degree-13 / degree-12 alternating remainder bounds) on $`[0, 4/5] \supset [0, \pi/4]`$ with range reduction and a second-order linear envelope on each subinterval $`[a, b]`$ where $`\lvert W''(t) \rvert \le B_2`$:

- If $`W(a), W(b) \le -B_2(b - a)^2 / 8`$, then $`W \le 0`$ on $`[a, b]`$ and $`\int_a^b \max(W, 0) = 0`$.
- If $`W(a), W(b) \ge B_2(b - a)^2 / 8`$, then $`W \ge 0`$ on $`[a, b]`$ and $`\int_a^b \max(W, 0) = F(b) - F(a)`$.
- Otherwise, $`\int_a^b \max(W, 0) \le \frac{b - a}{2}\bigl(\max(W(a) + \varepsilon, 0) + \max(W(b) + \varepsilon, 0)\bigr)`$ with $`\varepsilon = B_2(b - a)^2 / 8`$.

| Bin | Exact Interval $`[\mu_{\mathrm{lo}}, \mu_{\mathrm{hi}}]`$ | Frequencies | Segments | Certified Bound |
| :--- | :--- | ---: | ---: | :--- |
| Bin 0 | $`[\frac{81}{25000},\, \frac{149}{20000}] = [0.00324,\, 0.00745]`$ | 18 | 459 | $`> 0.38058879 > 0.380580`$ |
| Bin 1 | $`[\frac{149}{20000},\, \frac{121}{3125}] = [0.00745,\, 0.03872]`$ | 22 | 856 | $`> 0.38058864 > 0.380580`$ |
| Bin 2 | $`[\frac{121}{3125},\, \frac{11}{50}] = [0.03872,\, 0.22000]`$ | 32 | 185 | $`> 0.38220425 > 0.380580`$ |

---

### 4. Regime III ($`11 / 50 \le \mu_f`$): Moser's Variance Bound

In [`Erdos36LowerBound/Regime3.lean`](Erdos36LowerBound/Regime3.lean), for $`M := \mathrm{MaxOverlap}(A, B) / N > 0`$ and $`L := 1 / (2M)`$, integrating the pointwise inequality $`((t - 2\mu_f)^2 - L^2)(\Lambda(t) - M \cdot \mathbf{1}_{[2\mu_f - L, 2\mu_f + L]}(t)) \ge 0`$ over a wider interval $`[-K, K]`$ containing both $`[-2, 2]`$ and $`[2\mu_f - L, 2\mu_f + L]`$ — where the tent integral reduces to $`[-2, 2]`$ by compact support and the indicator integral evaluates in full over $`[2\mu_f - L, 2\mu_f + L]`$ — yields Moser's variance inequality

```math
1 \le M^2\,(8 - 24\mu_f^2).
```

For $`\mu_f \ge \frac{11}{50}`$, $`8 - 24(11/50)^2 = \frac{4274}{625}`$, whence $`M \ge \sqrt{625 / 4274} > 0.3824 > 0.380580`$.

---

## Formalization Architecture & Verification

### Module Dependency Structure

The Mermaid diagram below matches the exact direct `public import` graph of the Lean 4 library:

```mermaid
flowchart LR
    Defs["Erdos36LowerBound.Defs"] --> Embedding["Erdos36LowerBound.Embedding"]
    Defs --> Root["Erdos36LowerBound"]
    Embedding --> Chebyshev["Erdos36LowerBound.Chebyshev"]
    Embedding --> Regime1["Erdos36LowerBound.Regime1"]
    Embedding --> Regime2["Erdos36LowerBound.Regime2"]
    Embedding --> Regime3["Erdos36LowerBound.Regime3"]
    Embedding --> Root
    Chebyshev --> Regime1
    Regime1Data["Erdos36LowerBound.Regime1Data"] --> Regime1Cert["Erdos36LowerBound.Regime1Cert"]
    Regime1ClenshawData["Erdos36LowerBound.Regime1ClenshawData"] --> Regime1Cert
    Regime1Cert --> Regime1
    Regime1 --> Root
    TrigBounds["Erdos36LowerBound.TrigBounds"] --> Regime2Eval["Erdos36LowerBound.Regime2Eval"]
    Regime2Eval --> Regime2Bin0Cert["Erdos36LowerBound.Regime2Bin0Cert"]
    Regime2Eval --> Regime2Bin1Cert["Erdos36LowerBound.Regime2Bin1Cert"]
    Regime2Eval --> Regime2Bin2Cert["Erdos36LowerBound.Regime2Bin2Cert"]
    Regime2Bin0Cert --> Regime2
    Regime2Bin1Cert --> Regime2
    Regime2Bin2Cert --> Regime2
    Regime2 --> Root
    Regime3 --> Root
```

| Module | Lines | Decls | Contents |
| :--- | ---: | ---: | :--- |
| [`Erdos36LowerBound/Defs.lean`](Erdos36LowerBound/Defs.lean) | 67 | 5 | Verbatim upstream definitions `Overlap`, `MaxOverlap`, `M`, `MinOverlapQuotient`, and `erdos_36.variants.lower.answer`. |
| [`Erdos36LowerBound/Embedding.lean`](Erdos36LowerBound/Embedding.lean) | 1,401 | 63 | Discrete reflection symmetry, step functions $`f, g, h`$, tent cross-correlation $`\Lambda`$, exact moments, Fourier identities, and even-kernel bilinear identities. |
| [`Erdos36LowerBound/Chebyshev.lean`](Erdos36LowerBound/Chebyshev.lean) | 1,303 | 51 | Lemmas 1–4: Fejér–Riesz SOS positivity, Chebyshev polynomial integrals, bivariate Clenshaw recurrence soundness, $`L^2`$-square $`B`$-completion, and diagonal dominance / Frobenius lemmas. |
| [`Erdos36LowerBound/Regime1Data.lean`](Erdos36LowerBound/Regime1Data.lean) | 711 | 145 | Exact integer certificate data for Regime I ($`K = 40`$, 79 dyadic bins, $`B_e, B_o, R_e, R_o`$, 52-bit $`\tilde{G}_e, \tilde{G}_o, \tilde{D}_e, \tilde{D}_o`$, precomputed $`Q_e, Q_o`$). |
| [`Erdos36LowerBound/Regime1ClenshawData.lean`](Erdos36LowerBound/Regime1ClenshawData.lean) | 1,422 | 236 | Eight bivariate Clenshaw recurrence checkpoints enabling chunked kernel verification under default recursion depth. |
| [`Erdos36LowerBound/Regime1Cert.lean`](Erdos36LowerBound/Regime1Cert.lean) | 536 | 149 | Pure-kernel `decide` verification of autocorrelation, 60-bit scalar bounds, Chebyshev moments, Clenshaw checkpoints, matrix products, Frobenius norms, and 121-bit diagonal dominance. |
| [`Erdos36LowerBound/Regime1.lean`](Erdos36LowerBound/Regime1.lean) | 2,682 | 29 | Soundness bridge from `Regime1Cert` to `ℝ`, proving `Erdos36.Regime1.regime1_lower_bound`. |
| [`Erdos36LowerBound/TrigBounds.lean`](Erdos36LowerBound/TrigBounds.lean) | 914 | 19 | 36-bit fixed-point $`\pi`$ bounds, degree-11/10 Taylor `sin`/`cos` enclosures with degree-13/12 remainders (`sinCosInt_sound`), and second-order linear envelope integral bound. |
| [`Erdos36LowerBound/Regime2Eval.lean`](Erdos36LowerBound/Regime2Eval.lean) | 233 | 61 | Shared pure-integer evaluator for Regime II node enclosures, segment upper bounds, $`B_2`$ bounds, numerator lower bounds, and chunk chains. |
| [`Erdos36LowerBound/Regime2Bin0Cert.lean`](Erdos36LowerBound/Regime2Bin0Cert.lean) | 368 | 140 | Pure-kernel `decide` certificate for Bin 0 ($`[81/25000, 149/20000]`$, 58 chunks). |
| [`Erdos36LowerBound/Regime2Bin1Cert.lean`](Erdos36LowerBound/Regime2Bin1Cert.lean) | 601 | 250 | Pure-kernel `decide` certificate for Bin 1 ($`[149/20000, 121/3125]`$, 107 chunks). |
| [`Erdos36LowerBound/Regime2Bin2Cert.lean`](Erdos36LowerBound/Regime2Bin2Cert.lean) | 235 | 68 | Pure-kernel `decide` certificate for Bin 2 ($`[121/3125, 11/50]`$, 24 chunks). |
| [`Erdos36LowerBound/Regime2.lean`](Erdos36LowerBound/Regime2.lean) | 1,375 | 24 | Soundness bridge from `Regime2Bin{0,1,2}Cert` to `ℝ`, proving `Erdos36.Regime2.regime2_lower_bound`. |
| [`Erdos36LowerBound/Regime3.lean`](Erdos36LowerBound/Regime3.lean) | 185 | 2 | Moser's variance inequality (`moser_variance_ineq`) and `Erdos36.regime3_lower_bound`. |
| [`Erdos36LowerBound.lean`](Erdos36LowerBound.lean) | 113 | 4 | Root library barrel combining reflection symmetry and Regimes I–III to export all four headline theorems. |
| **Total** | **12,146** | **1,246** | **15 modules, 100% verified, 0 warnings, 0 disallowed axioms.** |

### Lean 4 Verification Guarantees

- **Zero `sorry` / `admit` / `axiom`**: Every definition, lemma, and theorem is completely proved (1,246 non-internal declarations across 15 modules, 12,146 total lines).
- **Zero `native_decide`**: All integer arithmetic checks are verified purely by Lean's kernel `decide` tactic, with no compiler-trust assumptions.
- **Zero option overrides**: Compiles cleanly under default `maxHeartbeats` and `maxRecDepth` with zero linter suppressions; every file uses Lean 4.36's `module` system and `@[expose] public section` with targeted Mathlib submodule imports only.
- **Zero warnings**: Passes `lake --wfail build` cleanly with `autoImplicit = false` and `relaxedAutoImplicit = false`.
- **Standard axioms only**: Programmatically verified across all 1,246 non-internal declarations in `Erdos36LowerBound` (`bad = 0`). Exact `#print axioms` output for the headline theorems:

```text
'minOverlap_lower_bound' depends on axioms: [propext, Classical.choice, Quot.sound]
'Erdos36.erdos_36_lower_liminf' depends on axioms: [propext, Classical.choice, Quot.sound]
'Erdos36.erdos_36.variants.lower' depends on axioms: [propext, Classical.choice, Quot.sound]
'Erdos36.erdos_36_lower_exists' depends on axioms: [propext, Classical.choice, Quot.sound]
'Erdos36.Regime1.regime1_lower_bound' depends on axioms: [propext, Classical.choice, Quot.sound]
'Erdos36.Regime2.regime2_lower_bound' depends on axioms: [propext, Classical.choice, Quot.sound]
'Erdos36.regime3_lower_bound' depends on axioms: [propext, Classical.choice, Quot.sound]
```

### Building & Reproducing Locally

Requires [elan](https://github.com/leanprover/elan) with Lean `v4.36.0` (configured automatically via `lean-toolchain`) and Mathlib `v4.36.0`:

```bash
lake exe cache get
lake --wfail build
```

To verify axioms directly after building:

```bash
lake env lean --stdin <<'EOF'
import Erdos36LowerBound
#print axioms minOverlap_lower_bound
#print axioms Erdos36.erdos_36_lower_liminf
#print axioms Erdos36.erdos_36.variants.lower
#print axioms Erdos36.erdos_36_lower_exists
EOF
```

---

## References

1. P. Erdős, *Some remarks on number theory* (in Hebrew), Riveon Lematematika **9** (1955), 45–48.
2. T. S. Motzkin, K. E. Ralston, and J. L. Selfridge, *Minimal overlapping under translation*, Bull. Amer. Math. Soc. **62** (1956), 558.
3. S. Świerczkowski, *On the intersection of a linear set with the translation of its complement*, Colloq. Math. **5** (1958), 185–197.
4. L. Moser, *On the minimal overlap problem of Erdős*, Acta Arithmetica **5** (1959), 117–119 (also recording P. Scherk's 1955 lower bound).
5. J. K. Haugland, *Advances in the minimum overlap problem*, J. Number Theory **58** (1996), 71–78.
6. J. K. Haugland, *The minimum overlap problem*, 2022 (`https://www.neutreeko.net/mop/index.htm`).
7. E. P. White, *Erdős' minimum overlap problem*, arXiv:2201.05704 (2022).
8. S. Kim and M. Pilanci (2026), convex duality lower bound $`0.37912`$ for Erdős's minimum overlap problem (`arXiv:2606.31182`).
9. L. Price (2026), duality certificate lower bound $`0.38055470`$ for Erdős's minimum overlap problem (`https://github.com/Leeham06972452/erdos-36-lower-bound`).
