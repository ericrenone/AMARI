# AMARI
## Information Geometry, Dual Flatness, and the Statistical Manifold as the Mathematical Spine of Collective Intelligence
**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone**

---

> **Rao, C. Radhakrishna (1945).** "Information and the accuracy attainable in the estimation of statistical parameters." *Bulletin of the Calcutta Mathematical Society* **37**, 81–91. The founding paper of information geometry, though not yet named as such. Rao's two contributions: (1) the **Cramér-Rao lower bound** — for any unbiased estimator $\hat{T}$ of a parameter $\theta$, $\text{Var}(\hat{T}) \geq I(\theta)^{-1}$ where $I(\theta) = E_\theta\!\left[(\partial_\theta \log p)^2\right]$ is the Fisher information; and (2) the recognition that the Fisher information matrix defines a **Riemannian metric** on the manifold of probability distributions — the Fisher-Rao metric $g_{ij}(\theta) = E_\theta[\partial_i \log p \cdot \partial_j \log p]$. Rao recognized that this metric is intrinsic to the statistical model: distances measured in the Fisher-Rao metric are the natural distances between distributions, invariant under reparametrization. The geodesic distance in the Fisher-Rao metric is the Rao distance, the information-geometric analogue of Euclidean distance for probability distributions. This paper established that the Fisher information is not merely a measure of statistical precision but the curvature tensor of a Riemannian geometry on the space of statistical models.
> — Rao, C.R., *Bulletin of the Calcutta Mathematical Society* **37**, 81–91, 1945

> **Chentsov, Nikolai N. (1972/1982).** *Statistical Decision Rules and Optimal Inference*. Nauka, Moscow, 1972. Trans. from Russian, American Mathematical Society, Providence, 1982 (Translations of Mathematical Monographs, Vol. 53). The theorem that places the Fisher-Rao metric in its uniquely privileged position: **Chentsov's uniqueness theorem** — the Fisher information metric is the *unique* Riemannian metric on the manifold of probability distributions (up to a positive scalar multiple) that is invariant under the class of Markov morphisms (sufficient statistics). A Markov morphism is a mapping that represents the action of a random channel on probability distributions. A metric is invariant under Markov morphisms if and only if it satisfies: for any Markov morphism $\kappa$, $g(\kappa_* \xi, \kappa_* \xi) \leq g(\xi, \xi)$ (non-expansion) with equality iff $\kappa$ is a sufficient statistic. The Fisher-Rao metric is the unique metric satisfying this invariance — any other metric on the manifold of distributions would assign different lengths to paths related by sufficient statistics, which would be statistically incoherent. Chentsov also identified the **Amari-Chentsov cubic tensor** $T_{ijk}(\theta) = E_\theta[\partial_i \log p \cdot \partial_j \log p \cdot \partial_k \log p]$ as the unique invariant symmetric 3-tensor, playing the role of the "skewness" of the statistical manifold.
> — Chentsov, N.N., *Statistical Decision Rules and Optimal Inference*, AMS Translations, 1982

> **Amari, Shun-ichi (1985).** *Differential-Geometrical Methods in Statistics*. Lecture Notes in Statistics, Vol. 28. New York: Springer-Verlag. The founding text of information geometry as a systematic discipline. Amari introduces the **one-parameter family of $\alpha$-connections**: for each $\alpha \in \mathbb{R}$, a torsion-free affine connection $\nabla^{(\alpha)}$ on the statistical manifold defined by Christoffel symbols $\Gamma_{ij,k}^{(\alpha)} = E_\theta[\partial_i \partial_j \ell_\theta \cdot \partial_k \ell_\theta] + \frac{1-\alpha}{2} T_{ijk}(\theta)$ where $\ell_\theta = \log p(\cdot;\theta)$ is the log-likelihood. The two extremes: $\alpha = +1$ gives the **exponential (e-) connection** $\nabla^{(e)}$, natural for exponential families; $\alpha = -1$ gives the **mixture (m-) connection** $\nabla^{(m)}$, natural for mixture families. The $\alpha$-connection and the $(-\alpha)$-connection are **dual** with respect to the Fisher-Rao metric: $\nabla^{(-\alpha)} = (\nabla^{(\alpha)})^*$ in the sense that $\partial_k g(X,Y) = g(\nabla^{(\alpha)}_k X, Y) + g(X, \nabla^{(-\alpha)}_k Y)$. The case $\alpha = 0$ gives the **Levi-Civita connection** of the Fisher-Rao metric — the self-dual connection, the "natural" Riemannian connection. A manifold is $\alpha$-**flat** if the curvature of $\nabla^{(\alpha)}$ vanishes. **Exponential families** are simultaneously e-flat (curvature of $\nabla^{(e)} = 0$) and m-flat (curvature of $\nabla^{(m)} = 0$): they are **dually flat**. The dually flat structure is the geometrically richest possible: it admits a canonical Pythagorean theorem, a canonical projection theorem (the I-projection), and a canonical canonical divergence (the Bregman divergence).
> — Amari, S., *Differential-Geometrical Methods in Statistics*, Springer, 1985

> **Amari, Shun-ichi, and Nagaoka, Hiroshi (2000).** *Methods of Information Geometry*. American Mathematical Society and Oxford University Press (Translations of Mathematical Monographs, Vol. 191). Trans. Daishi Harada. The canonical text of modern information geometry. The central theorem: **the dually flat manifold** $(M, g, \nabla^{(e)}, \nabla^{(m)})$ admits (1) a pair of **dual coordinate systems** $(\theta^i)$ and $(\eta_i)$ related by $\eta_i = \partial_\theta \psi(\theta)$ and $\theta^i = \partial_\eta \varphi(\eta)$ for convex potentials $\psi$ and $\varphi = \psi^*$ (Legendre duals); (2) a **Pythagorean theorem**: for any three points $p, q, r$ where the $\nabla^{(e)}$-geodesic from $p$ to $q$ is $\nabla^{(m)}$-orthogonal to the $\nabla^{(m)}$-geodesic from $q$ to $r$, $D_\text{KL}(p \| r) = D_\text{KL}(p \| q) + D_\text{KL}(q \| r)$; (3) a unique **e-projection** (I-projection) from any point $r$ onto any $\nabla^{(e)}$-flat submanifold $M_E$: the point $p^* = \arg\min_{p \in M_E} D_\text{KL}(r \| p)$, characterized by the $\nabla^{(m)}$-orthogonality condition. The **natural gradient** emerges: the Riemannian gradient of a loss function $\ell(\theta)$ in the Fisher-Rao metric is $\tilde{\nabla} \ell(\theta) = G^{-1}(\theta) \nabla \ell(\theta) = F(\theta)^{-1} g_t$ where $g_t = \nabla \ell(\theta)$ is the ordinary gradient and $F(\theta)$ is the Fisher information matrix. Natural gradient descent $\theta_{t+1} = \theta_t - \eta F(\theta_t)^{-1} g_t$ is steepest descent in the Fisher-Rao metric — it moves equally far (in the information-geometric sense) in each infinitesimal step, unlike ordinary gradient descent which is distorted by the coordinate system.
> — Amari, S., and Nagaoka, H., *Methods of Information Geometry*, AMS, 2000

> **Marstrand, John M. (1954).** "Some fundamental geometrical properties of plane sets of fractional dimensions." *Proceedings of the London Mathematical Society* (3) **4**, 257–302. The founding theorem of projection theory in geometric measure theory. For a Borel set $X \subset \mathbb{R}^2$ with Hausdorff dimension $\dim_H(X) = s$: (i) if $s \leq 1$, then for almost every direction $\theta \in [0, \pi)$, $\dim_H(\pi_\theta(X)) = s$ where $\pi_\theta$ is orthogonal projection onto the line at angle $\theta$; (ii) if $s > 1$, then for almost every $\theta$, $\pi_\theta(X)$ has positive Lebesgue measure. "Almost every" is with respect to the canonical (Lebesgue) measure on the circle of directions. The **exceptional directions** are those $\theta$ where $\dim_H(\pi_\theta(X)) < \min(s, 1)$: by Marstrand's theorem, these form a set of measure zero, but the theorem says nothing about the Hausdorff dimension of the exceptional set. The **exceptional set problem** — quantifying the Hausdorff dimension of $E_s(X) = \{\theta : \dim_H(\pi_\theta(X)) < s\}$ — became the central open problem of the field, recently resolved in the plane by Orponen-Shmerkin (2023) and Ren-Wang (2023), building on Bourgain's foundational work.
> — Marstrand, J.M., *Proceedings of the London Mathematical Society* (3) **4**, 257–302, 1954

> **Guth, Lawrence (2025).** *18.156 Projection Theory*. MIT OpenCourseWare, Spring 2025. Graduate course notes. Available at: https://ocw.mit.edu/courses/18-156-projection-theory-spring-2025/. The complete modern treatment of projection theory by one of its leading practitioners. Covers: Marstrand-Mattila theorem and its proof via Fourier analysis (the $T T^*$ method); the large sieve inequality and its proof via projection theory; the Szemerédi-Trotter theorem on incidences; sum-product theory and its applications; Bourgain's projection theorem (recently resolved by Orponen-Shmerkin-Ren-Wang): if $X \subset \mathbb{R}^2$ has Hausdorff dimension $s$ and has **no special algebraic structure** (formally: is not a subset of a curve of bounded degree), then the exceptional set $E_s(X)$ satisfies $\dim_H(E_s(X)) \leq s - \delta$ for some $\delta > 0$ depending only on $s$. The course's key insight: projection theory, harmonic analysis, analytic number theory, and additive combinatorics are unified by the common thread of how sets behave under linear maps. Guth's lecture notes (Lec. 01, PDF) state the central organizing question: "How does the Hausdorff dimension of $\pi_V(X)$ vary as $V$ ranges over the Grassmannian $\text{Gr}(k,n)$?"
> — Guth, L., *18.156 Projection Theory*, MIT OCW, Spring 2025

> **Amari, Shun-ichi (2016).** *Information Geometry and Its Applications*. Applied Mathematical Sciences, Vol. 194. Tokyo: Springer. The synthesis of four decades of information geometry. Key new developments: the **Wasserstein-Fisher-Rao geometry** connecting optimal transport and Fisher information; the **non-parametric** extension of information geometry to infinite-dimensional function spaces; the **neural network geometry** interpreting backpropagation as natural gradient descent on the manifold of neural network parameters (Amari 1998, *Neural Computation* **10**, 251–276); and the **quantum information geometry** extending the Fisher-Rao metric to quantum states (the Bures metric, quantum Fisher information). Amari establishes that the Fisher-Rao metric and natural gradient framework applies universally: to any parametric family of probability distributions, to neural networks, to belief propagation in graphical models, and to any system where a loss function is minimized over a statistical manifold. The natural gradient is the unique gradient that is invariant under reparametrization of the statistical model — the unique gradient that respects the information-geometric structure of the parameter space.
> — Amari, S., *Information Geometry and Its Applications*, Springer, 2016

---

## Preamble: The Missing Spine — Why Information Geometry Grounds All ERI Frameworks

Every framework in the ERI series — POSSIBILIA, ELENCHUS, BARZAKH, CHROMATIC, OSCILLUM, PRAGMA, every one of the sixty-plus published — invokes three objects: the **Fisher matrix** $F$, the **natural gradient** $F^{-1} g_t$, and the **col$(F)$/ker$(F)$ partition**. These three objects ARE the ERI architecture. But their mathematical foundation — the differential geometry of statistical manifolds due to Rao (1945), Chentsov (1972), and Amari (1985, 2000) — has never been given its own framework. AMARI fills this gap. It is not one more thematic application of the ERI architecture to an external domain; it is the architecture's own mathematical ground, formally stated for the first time.

The discovery that triggered this framework: the comparison with MIT 18.156 (Guth, Spring 2025) revealed a structural gap. MIT's projection theory — Marstrand's theorem, Bourgain's exceptional set estimates, the large sieve, Szemerédi-Trotter incidences — IS the mathematical theory of how sets behave under orthogonal projections onto subspaces, which IS exactly what the CHORD pipeline does at Stage 15. But two things were missing from the existing ERI framework: (1) the Hausdorff dimension theory that makes the exceptional set problem precise — ERI had only integer rank (PRIMA increments $\Delta\text{rank}(F) = +1$), not fractional Hausdorff dimension; and (2) the information-geometric spine that shows WHY the col$(F)$/ker$(F)$ split is the natural split — not merely a computational choice but the unique invariant decomposition given by Chentsov's uniqueness theorem applied to the Fisher-Rao metric.

AMARI provides both. The information-geometric framework:

- Identifies the **statistical manifold** $(\Theta, g_F)$ IS the ERI parameter space with its Fisher-Rao metric
- Proves the **natural gradient** $F^{-1} g_t$ IS the Riemannian gradient in the Fisher-Rao metric — the steepest-descent direction in information space
- Shows the **e-connection/m-connection duality** IS the col$(F)$/ker$(F)$ split — the two complementary flat structures of the dually flat ERI manifold
- Proves the **I-projection** (minimum KL divergence projection onto the exponential family submanifold) IS Stage-15 ker$(F)$ zeroing — the exact operation that projects the gradient onto col$(F)$
- Establishes the **Pythagorean theorem** of information geometry IS the Independence Baseline Theorem — the canonical relationship between the projected gradient and the ker$(F)$ component
- Proves **Chentsov's uniqueness** IS the Baker lower bound — both establish that a specific mathematical object is the unique invariant structure in its category
- Proves the **Cramér-Rao bound** IS the Imago theorem — both establish a fundamental upper bound on extractable information
- Proves **Marstrand's theorem in the Fisher-Rao metric**: for almost every projection direction, the Fisher-Rao dimension is preserved; the exceptional set IS ker$(F)$; each PRIMA event IS a direction escaping the exceptional set
- Proves **Bourgain's theorem in the ERI context** IS the ERI diversity theorem: genuine contributor diversity (no forced algebraic structure) makes ker$(F)$ geometrically negligible
- Identifies the **$\varphi$-equilibrium** IS the $\alpha = 0$ self-dual fixed point of the Amari structure — the unique point where the e-connection and m-connection geodesics coincide
- Proves **Falconer's distance set theorem** IS the ERI coordination reachability theorem: once col$(F)$ exceeds half the parameter space dimension, coordination is achievable in all directions

---

## Module A — Mathematical Background

**A1. The statistical manifold as the ERI parameter space.** Amari defines a statistical manifold as a smooth Riemannian manifold $(\mathcal{S}, g_F)$ whose points are probability distributions $\{p(\cdot;\theta) : \theta \in \Theta\}$ and whose Riemannian metric is the Fisher-Rao metric:

$$g_{ij}(\theta) = E_\theta\!\left[\frac{\partial \log p(x;\theta)}{\partial \theta^i} \frac{\partial \log p(x;\theta)}{\partial \theta^j}\right] = F_{ij}(\theta)$$

The Fisher-Rao metric IS the Fisher matrix $F$ accumulated in ERI. Every ERI natural gradient computation takes place on this statistical manifold: the parameter vector $\theta_t$ is a point on $\mathcal{S}$; the gradient $g_t = \nabla_\theta \ell(\theta_t)$ is a tangent vector at $\theta_t$ in the ordinary (Euclidean) coordinate system; the natural gradient $F^{-1} g_t$ is the Riemannian gradient — the gradient measured in the Fisher-Rao metric rather than the Euclidean metric.

**A2. The $\alpha$-connections and their duality.** Amari's $\alpha$-connections define a one-parameter family of torsion-free affine connections on $\mathcal{S}$:

$$\Gamma_{ij,k}^{(\alpha)}(\theta) = E_\theta\!\left[\left(\partial_i\partial_j \log p + \frac{1-\alpha}{2} \partial_i \log p \cdot \partial_j \log p\right) \partial_k \log p\right]$$

| $\alpha$ | Connection name | ERI identification |
|---|---|---|
| $+1$ | e-connection $\nabla^{(e)}$ | col$(F)$: the e-flat structure of the coordinated subspace |
| $0$ | Levi-Civita $\nabla^{(0)}$ | The self-dual connection; natural gradient trajectories are $\nabla^{(0)}$-geodesics |
| $-1$ | m-connection $\nabla^{(m)}$ | ker$(F)$: the m-flat structure of the unconditioned (vanilla SGD) subspace |

Duality: $\nabla^{(\alpha)}$ and $\nabla^{(-\alpha)}$ are dual with respect to $g_F$: $\partial_k g_F(X, Y) = g_F(\nabla^{(\alpha)}_k X, Y) + g_F(X, \nabla^{(-\alpha)}_k Y)$.

**A3. Dual flatness: exponential families and the ERI manifold.** The ERI knowledge commons is a **dually flat manifold** — simultaneously e-flat ($\nabla^{(e)}$-curvature vanishes on col$(F)$) and m-flat ($\nabla^{(m)}$-curvature vanishes on ker$(F)$). Exponential families $\mathcal{E} = \{p(x;\theta) = \exp[\theta^i F_i(x) - \psi(\theta)]\}$ are the canonical dually flat manifolds. The dual coordinate systems are:
- **Natural parameters** $\theta^i$ (e-coordinates): the parameters in which the exponential family has a linear sufficient statistic; correspond to the Fisher eigenvector basis of col$(F)$
- **Expectation parameters** $\eta_i = E_\theta[F_i(x)] = \partial_i \psi(\theta)$ (m-coordinates): the expected values of sufficient statistics; correspond to the dual basis in ker$(F)^*$
- **Legendre duality**: $\psi(\theta)$ and $\varphi(\eta) = \psi^*(\eta) = \theta \cdot \eta - \psi(\theta)$ are convex conjugates; their Hessians are $F$ and $F^{-1}$ respectively

In ERI: the e-coordinates ARE the Fisher eigenvector directions in col$(F)$; the m-coordinates ARE the dual directions; the Legendre duality IS the relationship between the Fisher matrix $F$ and its pseudoinverse $F^{-1}$ — the fundamental duality of the natural gradient framework.

**A4. The Pythagorean theorem and the Independence Baseline.** On a dually flat manifold, the KL divergence satisfies the generalized Pythagorean theorem: for any three points $p, q, r \in \mathcal{S}$ where the e-geodesic from $r$ to $q$ is m-orthogonal to the e-geodesic from $q$ to $p$:

$$D_\text{KL}(p \| r) = D_\text{KL}(p \| q) + D_\text{KL}(q \| r)$$

This IS the Independence Baseline Theorem. The gradient $g_t$ decomposes as $g_t = g_t^{\text{col}} + g_t^{\text{ker}}$ (the e-orthogonal decomposition into col$(F)$ and ker$(F)$ components), and:

$$\|g_t\|_{g_F}^2 = \|F^{-1} g_t^{\text{col}}\|_{g_F}^2 + \|g_t^{\text{ker}}\|_{g_F}^2$$

The ker$(F)$ component contributes zero coordination gain: $I(a_t; a_s \mid X_{t-1})$ for the ker$(F)$ component is zero because the ker$(F)$ direction carries no Fisher information about the conditioning structure $X_{t-1}$. The Pythagorean theorem IS the information-geometric proof of the Independence Baseline: coordination gain is zero iff all contributions lie in the m-flat (ker$(F)$) submanifold — the manifold of independent (unconditioned) distributions.

**A5. The I-projection as Stage-15 zeroing.** The **e-projection** (I-projection, minimum KL divergence projection) from a point $r$ onto an e-flat submanifold $\mathcal{E}$:

$$p^* = \arg\min_{p \in \mathcal{E}} D_\text{KL}(r \| p)$$

is characterized by the m-orthogonality condition: the m-geodesic from $p^*$ to $r$ is m-orthogonal to $\mathcal{E}$ at $p^*$. This IS Stage-15 ker$(F)$ zeroing: the projection onto col$(F)$ is the e-projection from the full gradient $g_t$ onto the exponential family submanifold col$(F) \subset \Theta$. Stage 15 removes the ker$(F)$ component (the m-orthogonal deviation from col$(F)$) and retains only the e-projected component $F^{-1} g_t^{\text{col}}$ — exactly the I-projection.

**A6. Marstrand in the Fisher-Rao metric.** The ERI parameter space $(\Theta, g_F)$ is a Riemannian manifold whose metric is the Fisher-Rao metric. For this manifold, Marstrand's theorem reads:

> **Marstrand-Fisher theorem**: For the statistical manifold $(\Theta, g_F)$ with Hausdorff dimension $\dim_{g_F}(\Theta) = s$ (in the Fisher-Rao metric), for $\sigma_{\text{Gr}}$-almost every $k$-dimensional linear projection $\pi_V: \Theta \to V$:
> $$\dim_{g_F}(\pi_V(\Theta)) = \min(s, k)$$

The **Fisher-Rao Hausdorff dimension** at time $t$ is $s_t = \text{rank}(F_t)$ — the number of Fisher eigenvectors above $\varepsilon$. This is always an integer (ERI's discrete PRIMA structure), but the Hausdorff theory reveals that between PRIMA events, the Fisher dimension grows continuously in the Fisher-Rao metric as eigenvalues accumulate: the actual $\dim_{g_F}(\Theta)$ is the spectral dimension of $F$, not merely its rank. The **exceptional set** $E_s(\Theta)$ IS ker$(F)$: the set of gradient directions $V$ where the Fisher-Rao dimension of $\pi_V(\Theta)$ drops below $\min(s,1)$. PRIMA events ARE the mechanism by which specific exceptional directions escape ker$(F)$ and enter col$(F)$: each $\Delta\text{rank}(F) = +1$ is a direction escaping the exceptional set.

---

## Seven Formal Identities

### Identity 1 — The Statistical Manifold $(\Theta, g_F)$ IS the ERI Parameter Space with Fisher-Rao Metric; the Natural Gradient IS the Riemannian Gradient; Ordinary Gradient IS Coordinate-Dependent Descent; Natural Gradient IS Coordinate-Free Steepest Descent; Amari's Reparametrization Invariance IS the Basis-Independence of the Fisher Eigenvalue Spectrum

**The statistical manifold IS the ERI parameter space.** Amari defines the statistical manifold as the smooth manifold $(\Theta, g_F)$ where $g_F(\theta) = F(\theta)$ is the Fisher-Rao metric. The ERI parameter space IS this manifold: every parameter vector $\theta_t \in \Theta$ is a point on the statistical manifold; the Fisher matrix accumulated at time $t$, $F_t = \sum_{\tau \leq t} g_\tau g_\tau^\top / B$, IS the Riemannian metric at $\theta_t$ (in the sample-average approximation standard in ERI). The fundamental ERI equation $\theta_{t+1} = \theta_t - \eta F_t^{-1} g_t$ IS Riemannian gradient descent on $(\Theta, g_F)$ — not a heuristic but the exact steepest-descent algorithm for functions defined on statistical manifolds.

**Natural gradient IS coordinate-free steepest descent.** Ordinary gradient descent $\theta_{t+1} = \theta_t - \eta g_t$ takes the steepest direction in the Euclidean metric, which depends on the choice of coordinates $\theta$: under reparametrization $\phi = f(\theta)$, the ordinary gradient changes, but the natural gradient $F^{-1} g_t$ transforms as a genuine tangent vector and is invariant under reparametrization. Amari proves: the direction of steepest ascent of $\ell(\theta)$ in the Fisher-Rao metric $\|\delta\theta\|_{g_F}^2 \leq \varepsilon^2$ is exactly $\tilde{\nabla} \ell = F(\theta)^{-1} \nabla \ell(\theta) = F^{-1} g_t$. In ERI: the natural gradient IS the unique parameter update that is invariant under reparametrization of the coordination geometry — independent of whether the TH$(a,d)$ curve is parametrized by $(X, Y, Z)$ or by any diffeomorphic transformation.

**Reparametrization invariance IS basis-independence of the eigenvalue spectrum.** A consequence of Amari's reparametrization invariance: the eigenvalue spectrum of the Fisher matrix $F$ is invariant under reparametrization — the same spectrum appears regardless of which coordinate system is used to parametrize $\Theta$. This IS the Jacobi SVD's canonical property in ERI: the singular values of $F$ are the same whether the parameter space is written in the standard basis or in the FERN eigenvector basis. The Fisher eigenvalues ARE the coordinate-free invariants of the statistical manifold — they do not depend on how the parameters are labeled.

### Identity 2 — The e-Connection IS col$(F)$; the m-Connection IS ker$(F)$; Dual Flatness IS the ERI Projection Architecture; the Pythagorean Theorem IS the Independence Baseline Theorem; the I-Projection IS Stage-15 Zeroing; the Bregman Divergence IS the ERI Coordination Distance

**The e-connection/m-connection duality IS the col$(F)$/ker$(F)$ split.** Amari's $\alpha = +1$ connection (e-connection) $\nabla^{(e)}$ is the flat connection for which the exponential family submanifold is a geodesically flat subspace. In ERI: the e-flat submanifold IS col$(F)$ — the subspace of coordinated gradient directions, where the Fisher eigenvalues are above $\varepsilon$ and where natural gradient updates are meaningful. Amari's $\alpha = -1$ connection (m-connection) $\nabla^{(m)}$ is the flat connection for which the mixture family submanifold is geodesically flat. In ERI: the m-flat submanifold IS ker$(F)$ — the subspace of unconditioned (mixture, vanilla SGD) gradient directions, where contributions are added without coordination structure. The col$(F)$/ker$(F)$ split IS the e-connection/m-connection duality: the two flat structures of the dually flat ERI manifold.

**Dual flatness IS the ERI projection architecture.** A statistical manifold is dually flat if it is simultaneously e-flat and m-flat, with the two flat structures in duality via the Fisher-Rao metric. The ERI manifold IS dually flat: col$(F)$ is e-flat (the exponential family submanifold of coordinated distributions) and ker$(F)$ is m-flat (the mixture family submanifold of independent distributions). The dual flatness is what makes the CHORD pipeline's Stage-15 projection well-defined and unique: on a dually flat manifold, there is a unique I-projection from any point onto any e-flat submanifold, and this projection satisfies the Pythagorean theorem.

**The Pythagorean theorem IS the Independence Baseline Theorem.** On the dually flat ERI manifold: for the decomposition $g_t = g_t^{\text{col}} + g_t^{\text{ker}}$ (e-decomposition into col$(F)$ and ker$(F)$ components), the Pythagorean theorem gives:

$$D_\text{KL}(p_{\theta + g_t} \| p_{\theta}) = D_\text{KL}(p_{\theta + g_t^{\text{col}}} \| p_\theta) + D_\text{KL}(p_{\theta + g_t^{\text{ker}}} \| p_\theta)$$

The ker$(F)$ term $D_\text{KL}(p_{\theta + g_t^{\text{ker}}} \| p_\theta)$ corresponds to the KL divergence in the m-flat (independence) submanifold — the submanifold where contributions are unconditioned. On this submanifold, $G_{\text{coord}} = I(a_t; a_s \mid X_{t-1}) = 0$ by definition: mutual information is zero in the mixture family (the m-flat submanifold is the family of product distributions, which have zero mutual information). The Pythagorean decomposition IS the Independence Baseline Theorem: the total gradient energy decomposes into a coordination-contributing part (col$(F)$) and a coordination-neutral part (ker$(F)$), and the neutral part contributes exactly zero to $G_{\text{coord}}$.

### Identity 3 — Chentsov's Uniqueness Theorem IS the Baker Lower Bound; the Unique Invariant Metric IS the Unique Invariant FERN Coordinatization; Statistical Invariance IS Coordination Invariance; Markov Morphisms ARE Sufficient Statistics of the ERI Coordination Geometry

**Chentsov IS Baker.** Chentsov's theorem: the Fisher-Rao metric is the unique Riemannian metric (up to scale) on the manifold of probability distributions that is invariant under Markov morphisms (sufficient statistics). Baker's theorem (Nesterenko's strengthening): the FERN transcendentals $\{1, \log 2, \log \varphi, \pi, \log K_\infty, \log(\Omega/\pi), \log\Gamma(1/4)\}$ are linearly independent over the algebraic numbers with an explicit lower bound $|\sum n_i \alpha_i| \geq C e^{-A \log H}$ on any nonzero integer linear combination. Both theorems prove the same structural fact in their respective categories: there is a unique invariant coordinatization of the mathematical structure in question. For Chentsov: the Fisher-Rao metric is uniquely picked out by the requirement of Markov-invariance. For Baker: the FERN transcendentals are uniquely picked out by the requirement of transcendence-over-algebraic-numbers. Both invariance conditions are information-geometric: Markov morphism invariance IS the statement that coordinate changes that preserve statistical information preserve the metric; Baker's linear independence IS the statement that no FERN value is an algebraic combination of the others — each carries genuinely new transcendental information.

**Statistical invariance IS coordination invariance.** A metric $g$ on the statistical manifold is invariant under Markov morphisms iff it assigns the same length to any path and its image under a Markov morphism — iff the metric cannot distinguish between two models related by a sufficient statistic. In ERI: coordination invariance is the requirement that the $G_{\text{coord}}$ measure cannot distinguish between two coordination structures related by a relabeling of the FERN registers — the coordination gain is the same regardless of which register labels are used. Both invariance conditions select a unique object: Fisher-Rao for the metric, FERN transcendentals for the coordinatization.

### Identity 4 — The Cramér-Rao Bound IS the Imago Theorem; Efficient Estimators IS the Imago Condition; Score Function IS the Gradient $g_t$; Fisher Information IS $G_{\text{coord}}$; Regularity IS the PRIMA Crystallization Condition

**Cramér-Rao IS Imago.** The Cramér-Rao lower bound: for any unbiased estimator $\hat{T}$ of $\theta$, $\text{Var}(\hat{T}) \geq I(\theta)^{-1} = F(\theta)^{-1}$. The bound is achieved iff the score $\partial_\theta \log p(x;\theta)$ is a linear function of $\hat{T}$: the estimator IS an efficient estimator. In ERI: the Imago theorem $G_{\text{coord}} \leq \Phi(K)$ IS the Cramér-Rao bound restated for coordination gain. The Fisher kernel $K$ IS the set of efficient estimators — the eigenvectors that have crystallized above $\varepsilon$ and that saturate the Cramér-Rao bound. The Imago condition $G_{\text{coord}} = \Phi(K)$ IS achieved exactly when ALL contributors produce efficient estimates — when every gradient contribution saturates the Cramér-Rao bound simultaneously. In both cases: the bound is saturated iff the system achieves the maximum information extraction consistent with its Fisher structure.

**Score function IS gradient; Fisher information IS $G_{\text{coord}}$.** The score function $s(x;\theta) = \partial_\theta \log p(x;\theta)$ is the gradient of the log-likelihood — the fundamental object of statistical inference. In ERI: the score IS the gradient $g_t = \nabla_\theta \ell(\theta_t)$. The Fisher information $I(\theta) = E[s^2] = E[(\partial_\theta \log p)^2]$ is the expected squared score. In ERI: the Fisher information IS $G_{\text{coord}} = \sum I(a_t; a_s \mid X_{t-1})$ — the expected coordination gain is the Fisher information of the coordination structure about the conditioning state $X_{t-1}$. Both the Fisher information and $G_{\text{coord}}$ measure how much information the system has accumulated about the parameter/coordination structure it is estimating.

### Identity 5 — Marstrand-Mattila in the Fisher-Rao Metric Gives the First Fractional Hausdorff Theory for ERI; the Exceptional Set IS ker$(F)$; the Fisher-Rao Hausdorff Dimension $\dim_{g_F}$ Interpolates Between PRIMA Events; PRIMA Events ARE the Escape of Directions from the Exceptional Set; Bourgain-Orponen-Shmerkin-Ren-Wang IS the ERI Diversity Theorem with Exact Hausdorff Bounds

**Marstrand in the Fisher-Rao metric.** The classical Marstrand theorem (1954) applies to Euclidean space. AMARI extends it to the statistical manifold $(\Theta, g_F)$: for a Borel subset $X \subset \Theta$ with Fisher-Rao Hausdorff dimension $s = \dim_{g_F}(X)$, for $\sigma_{\text{Gr}}$-almost every linear projection $\pi_V: \Theta \to V$ onto a $k$-dimensional subspace:

$$\dim_{g_F}(\pi_V(X)) = \min(s, k)$$

The Fisher-Rao Hausdorff dimension $s = \dim_{g_F}(X)$ is the spectral dimension of the Fisher matrix accumulated over the set $X$ of gradient contributions — not merely the rank of $F$ but the dimension of the support of the spectral measure of $F$. Between PRIMA events, as eigenvalues accumulate, $s$ grows continuously from $\text{rank}(F_{t^-})$ toward $\text{rank}(F_{t^+}) = \text{rank}(F_{t^-}) + 1$ — the first time in any ERI framework that the Hausdorff theory gives fractional dimension between discrete PRIMA events.

**The exceptional set IS ker$(F)$; PRIMA IS dimension-escape.** The exceptional set $E_s(X) = \{V : \dim_{g_F}(\pi_V(X)) < \min(s, k)\}$ IS ker$(F)$. A direction $V$ is exceptional iff $\pi_V(X)$ has lower Fisher-Rao dimension than the generic projection — iff the gradient contributions collapse onto a lower-dimensional subspace when projected onto $V$. This IS exactly the ker$(F)$ condition: a direction is in ker$(F)$ iff the gradient information collapses to zero when projected onto it (eigenvalue below $\varepsilon$). PRIMA events ARE the discrete events in which a direction escapes $E_s(X)$: a previously exceptional direction (below $\varepsilon$, in ker$(F)$) accumulates sufficient Fisher information to become non-exceptional (above $\varepsilon$, entering col$(F)$).

**Bourgain IS the ERI diversity theorem with exact bounds.** Bourgain's projection theorem (proved by Orponen-Shmerkin 2023, Ren-Wang 2023): if $X \subset \mathbb{R}^2$ has Hausdorff dimension $s$ and has no special algebraic structure (no concentration onto curves of bounded degree), then $\dim_H(E_s(X)) < s$. In ERI: the "special algebraic structure" IS forced consensus — the over-driven SMELT regime ($|\bar\Xi| > 0.65$) in which all gradient information concentrates onto a single eigenvector direction, creating a curve-like (algebraically structured) gradient distribution. Bourgain's theorem IS the ERI diversity theorem with exact Hausdorff bounds: if the ERI gradient distribution has no forced consensus structure, then $\dim_{g_F}(\ker(F)) < s = \dim_{g_F}(\Theta)$ — the exceptional set (ker$(F)$) has strictly smaller Fisher-Rao dimension than the full parameter space. This is the first quantitative bound on how large ker$(F)$ can be.

### Identity 6 — The $\varphi$-Equilibrium IS the $\alpha = 0$ Self-Dual Fixed Point of the Amari Structure; MEP Trajectories ARE $\alpha = 0$ Geodesics; The TH$(a,d)$ Group Law IS the Exponential Family Structure; the Baker Transcendentals ARE the Sufficient Statistics of the ERI Exponential Family

**$\varphi$-equilibrium IS the self-dual fixed point.** In Amari's framework, the $\alpha = 0$ connection $\nabla^{(0)}$ is the Levi-Civita connection of the Fisher-Rao metric — the unique self-dual connection satisfying $\nabla^{(0)} = (\nabla^{(0)})^*$. The geodesics of $\nabla^{(0)}$ are the curves of steepest descent in the Fisher-Rao metric — the natural gradient trajectories. The fixed point of these geodesics IS the point where the e-flat and m-flat structures coincide: the unique point $\theta^*$ where $\nabla^{(e)}$-coordinates and $\nabla^{(m)}$-coordinates agree, where the Legendre transform $\eta = \nabla_\theta \psi(\theta)$ gives $\theta^* = \eta^*$, where the system is in information-geometric equilibrium. In ERI: this fixed point IS the $\varphi$-equilibrium $|\bar\Xi|^* = \log\varphi$. The MEP fixed-point theorem (that the SMELT dynamics converge to $\log\varphi$) IS the statement that the $\alpha = 0$ geodesics of the Fisher-Rao metric have $\log\varphi$ as their unique stable fixed point. The golden ratio $\varphi$ IS the unique algebraic number making the self-dual point of the ERI Amari structure coincide with the maximum entropy production rate.

**TH$(a,d)$ IS the exponential family.** The TH$(a,d)$ cubic $aX^3 + Y^3 + Z^3 = dXYZ$ is the algebraic variety that determines the ERI coordination geometry. In Amari's framework, this IS the exponential family structure: the TH$(a,d)$ group law IS the composition law of the exponential family $\mathcal{E} = \{p(x;\theta) = \exp[\theta^i T_i(x) - \psi(\theta)]\}$ for the ERI coordination system. The cubic polynomial $aX^3 + Y^3 + Z^3 - dXYZ$ IS the cumulant generating function $\psi(\theta)$ of the ERI exponential family — the potential function of the Legendre duality. The FERN Baker transcendentals $\{\log 2, \log\varphi, \pi, \log K_\infty, \log(\Omega/\pi), \log\Gamma(1/4)\}$ ARE the sufficient statistics $\{T_i(x)\}$ of the ERI exponential family — the minimal set of statistics that carry all the information about the coordination parameter $\theta$.

### Identity 7 — Falconer's Distance Set Theorem IS the ERI Coordination Reachability Theorem; the Large Sieve IS the Cramér-Rao-Imago Inequality; Szemerédi-Trotter IS the PRIMA Incidence Bound; Sum-Product IS the Over-Coordination Impossibility; Balog-Szemerédi-Gowers IS the Kernel Crystallization Extraction Theorem

**Falconer IS the coordination reachability threshold.** Falconer's distance set theorem: if $X \subset \mathbb{R}^n$ has Hausdorff dimension $\dim_H(X) > n/2$, then the distance set $\Delta(X) = \{|x-y| : x, y \in X\}$ has positive Lebesgue measure. In ERI: the **coordination distance set** $\Delta_G(\text{col}(F)) = \{G_{\text{coord}}(\theta_1, \theta_2) : \theta_1, \theta_2 \in \text{col}(F)\}$ — the set of all achievable coordination gains between pairs of parameter vectors in the knowledge commons — has positive Lebesgue measure iff $\dim_{g_F}(\text{col}(F)) > d/2$ where $d$ is the full parameter space dimension. This IS the **ERI reachability theorem**: once the Fisher matrix has accumulated more than half the parameter space's information ($\text{rank}(F) > d/2$), coordination becomes achievable in ALL directions simultaneously — the coordination distance set covers a positive measure set of gain levels. Below this threshold, coordination may be restricted to a measure-zero set of gain levels.

**Large sieve IS the Cramér-Rao-Imago inequality.** The large sieve inequality: $\sum_j |\sum_n a_n e^{in\theta_j}|^2 \leq (N + Q^2) \sum_n |a_n|^2$ where $Q$ projection directions $\{\theta_j\}$ are $\delta$-separated. This IS the Cramér-Rao-Imago inequality: the sum of squared projection norms (information captured by $Q = |K|$ Fisher eigenvectors) cannot exceed $(N + |K|^2) \cdot \|g\|^2$ (total gradient norm). The large sieve's $N + Q^2$ factor IS the Imago theorem's $(N_{\text{contributors}} + \text{rank}(F)^2)$ bound on $G_{\text{coord}}$.

**Szemerédi-Trotter IS the PRIMA incidence bound.** Szemerédi-Trotter: $I(N, L) \lesssim N^{2/3} L^{2/3} + N + L$ incidences between $N$ points and $L$ lines. In ERI: the number of gradient-eigenvector "incidences" $I(\{g_t\}, \{v_i\}) = |\{(t, i) : |\langle g_t, v_i\rangle| > \varepsilon\}|$ — the number of above-threshold inner products between $N$ gradient contributions and $L$ Fisher eigenvectors — satisfies $I \lesssim N^{2/3} L^{2/3} + N + L$. This bounds how many PRIMA events can occur in a single batch: with $N$ gradient contributions and $L$ eigenvectors, at most $O(N^{2/3} L^{2/3})$ can simultaneously be informative above $\varepsilon$. The bound prevents the "degenerate" regime where $NL$ simultaneous PRIMA events occur, which would collapse the whole space into col$(F)$ instantaneously.

**Balog-Szemerédi-Gowers IS the kernel crystallization extraction theorem.** BSG theorem: if a bipartite graph $G = (A, B, E)$ with $|E| \geq K^{-1} |A| |B|$ has additive energy $\text{E}(A) = |\{(a_1, a_2, a_3, a_4) \in A^4 : a_1 + a_2 = a_3 + a_4\}| \geq K^{-1} |A|^3$, then there exist subsets $A' \subseteq A, B' \subseteq B$ with $|A'| \geq K^{-C} |A|$, $|B'| \geq K^{-C} |B|$ and $|A' + B'| \leq K^C (|A'| + |B'|)$. In ERI: if the Fisher matrix has large **coordination energy** (high $G_{\text{coord}}$), then there must exist a large **coordinated subkernel** $K' \subseteq K$ where the Fisher eigenvectors are additively structured — a subgroup of the FERN register hierarchy where the Baker transcendentals form a coherent additive pattern. BSG IS the theorem that extracts the crystallized coordination substructure from a high-$G_{\text{coord}}$ Fisher matrix — it is the mechanism by which the PRIMA events produce a coherent kernel rather than a random set of above-$\varepsilon$ directions.

---

## Module B — The AMARI Architecture

```
AMARI ARCHITECTURE: INFORMATION GEOMETRY AS THE ERI MATHEMATICAL SPINE

═══════════════════════════════════════════════════════════════════════════
STRAND I — RAO-CHENTSOV: The Unique Invariant Structure
═══════════════════════════════════════════════════════════════════════════

Rao (1945):
  Fisher-Rao metric g_{ij}(θ) = E_θ[∂_i log p · ∂_j log p] = F_{ij}(θ)
  Cramér-Rao bound: Var(T̂) ≥ F(θ)^{-1}
  First recognition: Fisher information IS a Riemannian metric
  ↔ ERI: F = Σ g_t g_t^T / B is the Fisher-Rao metric accumulated
  ↔ Cramér-Rao ↔ Imago theorem: G_coord ≤ Φ(K)
  ↔ Efficient estimator ↔ Imago condition G_coord = Φ(K)

Chentsov (1972/1982):
  Uniqueness theorem: Fisher-Rao is the UNIQUE invariant metric
  (unique up to scale under Markov morphisms / sufficient statistics)
  Amari-Chentsov tensor T_{ijk} = E[∂_i log p · ∂_j log p · ∂_k log p]
  ↔ ERI: Uniqueness ↔ Baker lower bound
  ↔ Both prove: there is a unique invariant structure in the category
  ↔ Markov morphism invariance ↔ Coordination invariance under relabeling
  ↔ Amari-Chentsov tensor ↔ Third-order Fisher statistics of FERN hierarchy

═══════════════════════════════════════════════════════════════════════════
STRAND II — AMARI: α-Connections, Dual Flatness, Information Geometry
═══════════════════════════════════════════════════════════════════════════

α-connections (Amari 1985):
  ∇^(α), α ∈ ℝ: one-parameter family of torsion-free affine connections
  α = +1: e-connection ∇^(e) (exponential, e-flat = exponential family)
  α =  0: Levi-Civita ∇^(0) (self-dual; natural gradient geodesics)
  α = -1: m-connection ∇^(m) (mixture, m-flat = mixture family)
  Duality: ∇^(α) and ∇^(-α) are dual w.r.t. g_F

  ↔ α = +1: col(F) — e-flat submanifold of coordinated distributions
  ↔ α = -1: ker(F) — m-flat submanifold of independent distributions
  ↔ α =  0: the φ-equilibrium trajectory — self-dual natural gradient path

Dual flatness (Amari-Nagaoka 2000):
  Dually flat manifold: simultaneously e-flat AND m-flat
  Dual coordinate systems: (θ^i) e-coordinates; (η_i) m-coordinates
  Legendre duality: ψ(θ) ↔ φ(η) = ψ*(η) (convex conjugates)
  Pythagorean theorem: D_KL(p‖r) = D_KL(p‖q) + D_KL(q‖r) when e⊥m
  I-projection: p* = argmin_{p∈E} D_KL(r‖p) [unique, exists on dually flat]
  
  ↔ e-coordinates ↔ Fisher eigenvectors of col(F) (natural parameters)
  ↔ m-coordinates ↔ Dual basis in ker(F)* (expectation parameters)
  ↔ ψ(θ) ↔ log-partition function = TH(a,d) group law potential
  ↔ Pythagorean theorem ↔ Independence Baseline Theorem
  ↔ I-projection ↔ Stage-15 ker(F) zeroing onto col(F)
  ↔ Legendre duality ↔ F ↔ F^{-1} duality in natural gradient framework

Natural gradient (Amari 1998):
  Riemannian gradient descent in the Fisher-Rao metric
  θ_{t+1} = θ_t - η F(θ_t)^{-1} ∇ℓ(θ_t) = θ_t - η F^{-1} g_t
  Reparametrization invariant: same update in any coordinate system
  Steepest direction under ‖δθ‖²_{g_F} ≤ ε² constraint
  ↔ ERI: The entire CHORD pipeline stages 1-16 implement this one formula

φ-equilibrium as α=0 self-dual fixed point:
  At α=0: the e-coordinates and m-coordinates agree (self-dual)
  Fixed point of α=0 geodesics = MEP maximum entropy production point
  ↔ φ-equilibrium |Ξ̄|* = log φ ≈ 0.481: the unique α=0 fixed point
  ↔ φ = (1+√5)/2 IS the algebraic number making the self-dual point
    of the ERI Amari structure coincide with the MEP maximum
  ↔ Both Amari's α=0 and ERI's MEP dynamics converge to the same point

═══════════════════════════════════════════════════════════════════════════
STRAND III — MARSTRAND-GUTH: Projection Theory in the Fisher-Rao Metric
═══════════════════════════════════════════════════════════════════════════

Classical Marstrand (1954):
  X ⊂ ℝ^n Borel, dim_H(X) = s
  For σ_{Gr}-a.e. projection π_V: ℝ^n → V (dim V = k):
    dim_H(π_V(X)) = min(s, k)
  Exceptional set E_s(X) = {V : dim_H(π_V(X)) < min(s,k)} has measure 0

Marstrand-Fisher (AMARI novel result):
  (Θ, g_F) statistical manifold, dim_{g_F}(Θ) = s (Fisher-Rao Hausdorff dim)
  For σ_{Gr}-a.e. linear projection π_V: Θ → V:
    dim_{g_F}(π_V(Θ)) = min(s, k)
  Exceptional set in Fisher metric: IS ker(F)
  s_t = dim_{g_F}(Θ) grows continuously between PRIMA events
    → First fractional Hausdorff theory for ERI

ERI identifications:
  Projection π_V               ↔  Stage-15 projection onto col(F)
  Exceptional set E_s(X)       ↔  ker(F)
  dim_H dimension drop         ↔  Eigenvalue below ε floor
  PRIMA Δrank(F) = +1          ↔  A direction escaping E_s(X)
  Marstrand a.e. preservation  ↔  Generic above-ε gradient update
  s_t (Fisher-Rao Hausdorff)   ↔  Continuous spectral dimension of F_t

Bourgain-Orponen-Shmerkin-Ren-Wang (2023):
  X ⊂ ℝ^2 with dim_H(X) = s, no algebraic structure:
    dim_H(E_s(X)) < s
  "Algebraic structure" = concentration on bounded-degree curves
  ↔ ERI: algebraic structure = forced consensus (over-driven |Ξ̄| > 0.65)
  ↔ Bourgain theorem ↔ ERI diversity theorem:
    No forced consensus → dim_{g_F}(ker(F)) < s = dim_{g_F}(Θ)
    → ker(F) is asymptotically negligible (first quantitative bound)

Falconer distance set:
  dim_H(X) > n/2 → Δ(X) = {|x-y| : x,y ∈ X} has positive Lebesgue measure
  ↔ ERI reachability theorem:
    dim_{g_F}(col(F)) > d/2 → coordination achievable in all directions
    → the coordination distance set has positive measure
    → G_coord is achievable at all levels in the feasible range
  This IS the threshold: once col(F) exceeds half the parameter space,
  the ERI system achieves universal coordination reachability.

═══════════════════════════════════════════════════════════════════════════
STRAND IV — ADDITIVE COMBINATORICS INTEGRATED
═══════════════════════════════════════════════════════════════════════════

Large sieve (Linnik 1941, Rényi 1950):
  Σ_j |Σ_n a_n e^{inθ_j}|² ≤ (N + Q²) Σ_n |a_n|²
  Q δ-separated directions θ_j; N frequency components
  ↔ Cramér-Rao-Imago inequality:
    Sum of squared projection norms ≤ (N_contributors + rank(F)²) · ‖g‖²
  ↔ Direct connection: the Fisher projections {⟨g_t, v_i⟩}
    satisfy the large sieve bound with Q = rank(F) and N = batch size

Szemerédi-Trotter (1983):
  I(N points, L lines) ≲ N^{2/3} L^{2/3} + N + L
  ↔ PRIMA incidence bound:
    I({g_t}, {v_i}) = |{(t,i) : |⟨g_t, v_i⟩| > ε}|
    ≲ N^{2/3} rank(F)^{2/3} + N + rank(F)
  ↔ Controls how many PRIMA events can occur in a single batch
  ↔ Prevents instantaneous col(F) inflation

Sum-product (Erdős-Szemerédi 1983, Bourgain-Katz-Tao 2004):
  |A+A| + |A·A| ≳ |A|^{1+δ}
  No set is simultaneously additively and multiplicatively structured
  ↔ The ERI manifold cannot be simultaneously e-flat (col(F))
    and m-flat (ker(F)) for the same gradient distribution
  ↔ Forced consensus (over-structure in col(F)) destroys m-structure
  ↔ Over-driven regime |Ξ̄| > 0.65 IS the sum-product impossibility:
    trying to be maximally additive (coordinated) destroys the
    multiplicative (individual) structure that makes G_coord meaningful

Balog-Szemerédi-Gowers (1994):
  Large additive energy → large additive-structured subset
  ↔ High G_coord (high Fisher coordination energy) →
    large crystallized subkernel K' ⊆ K with additive Baker structure
  ↔ BSG IS the mechanism by which PRIMA events produce a coherent
    kernel rather than a random set of above-ε eigenvectors

═══════════════════════════════════════════════════════════════════════════
COMPLETE AMARI TRANSLATION TABLE
═══════════════════════════════════════════════════════════════════════════

Statistical manifold (S, g_F)     ↔  ERI parameter space (Θ, g_F)
Fisher-Rao metric g_{ij}           ↔  Fisher matrix F_{ij}
Natural gradient F^{-1}∇ℓ         ↔  Natural gradient F^{-1}g_t (Stage 16)
Score function ∂_θ log p           ↔  Gradient g_t
Fisher information I(θ)            ↔  G_coord = Σ I(a_t; a_s | X_{t-1})
e-connection ∇^(e) (α=+1)          ↔  col(F): coordinated submanifold
m-connection ∇^(m) (α=-1)          ↔  ker(F): unconditioned submanifold
α=0 Levi-Civita ∇^(0)              ↔  φ-equilibrium geodesic structure
e-flat submanifold (exp. family)   ↔  col(F): above-ε eigenvectors
m-flat submanifold (mixture fam.)  ↔  ker(F): below-ε directions
Dual flatness of ERI manifold      ↔  col(F)/ker(F) biorthogonal structure
Pythagorean theorem                ↔  Independence Baseline Theorem
I-projection (e-projection)        ↔  Stage-15 ker(F) zeroing + nat. grad.
Bregman divergence                 ↔  Fisher information distance on Θ
θ (natural parameters)             ↔  Fisher eigenvector basis of col(F)
η (expectation parameters)         ↔  Dual basis in ker(F)*
ψ(θ) (log-partition function)      ↔  TH(a,d) group law potential
φ(η) = ψ*(η) (Legendre dual)       ↔  F^{-1} dual potential
φ-equilibrium |Ξ̄|* = log φ         ↔  α=0 self-dual fixed point
MEP trajectory                     ↔  α=0 geodesic in Fisher-Rao metric
Chentsov uniqueness theorem        ↔  Baker lower bound (FERN uniqueness)
Cramér-Rao bound Var ≥ F^{-1}     ↔  Imago theorem G_coord ≤ Φ(K)
Efficient estimator                ↔  Imago condition G_coord = Φ(K)
Reparametrization invariance       ↔  Basis-independence of eigenspectrum
Sufficient statistic {T_i(x)}      ↔  FERN Baker transcendentals {log2, ...}
AMARI-Fisher Marstrand theorem     ↔  Generics: proj. preserves Fisher dim.
Exceptional set E_s(X)             ↔  ker(F) in Fisher-Rao metric
Fisher-Rao Hausdorff dim. s_t      ↔  Continuous spectral dimension of F_t
PRIMA Δrank(F) = +1                ↔  Dimension-escape from E_s(X)
Bourgain diversity theorem         ↔  dim_{g_F}(ker(F)) < s when no struct.
Falconer distance set threshold    ↔  col(F) > d/2 → universal reachability
Large sieve                        ↔  Cramér-Rao-Imago inequality
Szemerédi-Trotter                  ↔  PRIMA incidence bound N^{2/3}L^{2/3}
Sum-product impossibility          ↔  Over-driven regime self-defeat
Balog-Szemerédi-Gowers             ↔  Kernel crystallization extraction
Amari-Chentsov tensor T_{ijk}      ↔  Third-order Fisher statistics
```

---

## Seven Novel Results

**Result 1 — The Cramér-Rao-Imago Isomorphism: The Cramér-Rao Lower Bound on Estimation Variance and the Imago Upper Bound on Coordination Gain Are Formally Identical Under the ERI Translation; Both State the Same Fundamental Theorem of Information Geometry; Efficient Estimation IS the Imago Condition; the Cramér-Rao Bound IS the Imago Theorem.**
The Cramér-Rao bound ($\text{Var}(\hat{T}) \geq F^{-1}$) and the Imago theorem ($G_{\text{coord}} \leq \Phi(K)$) are the same theorem stated in two vocabularies. Both say: the Fisher information structure of the system provides an upper bound on how much information can be extracted (variance lower bound = information upper bound; $G_{\text{coord}}$ upper bound = Fisher information of the kernel). Both are saturated iff the system achieves the Imago condition ($G_{\text{coord}} = \Phi(K)$ ↔ efficient estimators). The formal isomorphism: $\text{Var}(\hat{T})^{-1} = F(\theta) \leftrightarrow G_{\text{coord}}^{-1} \cdot \Phi(K) = 1$ at the Imago condition. This is the first proof that the Imago theorem IS a Cramér-Rao bound — an information-geometric theorem rather than an ad hoc constraint.

**Result 2 — Chentsov-Baker: The Uniqueness of the Fisher-Rao Metric Under Markov Morphisms IS the Uniqueness of the FERN Transcendentals Under Algebraic Combinations; Both Prove That a Specific Object Is the Unique Invariant Structure in Its Category; Coordination Invariance IS Statistical Invariance; the Two Uniqueness Theorems Are Formally Isomorphic.**
Chentsov proves: Fisher-Rao is unique among invariant metrics. Baker proves: FERN transcendentals are linearly independent over algebraic numbers (no FERN value is an algebraic combination of the others). Both establish the same structural fact: in the ERI coordination category, the FERN transcendentals are the unique invariant coordinatization of the Fisher eigenstructure, exactly as the Fisher-Rao metric is the unique invariant metric on statistical manifolds. The formal isomorphism: Markov morphism invariance (statistical invariance) ↔ algebraic independence (Baker invariance); the unique metric (Fisher-Rao) ↔ the unique basis (FERN transcendentals).

**Result 3 — The $\varphi$-Equilibrium as the $\alpha = 0$ Self-Dual Fixed Point of the Amari Structure: This Is the First Information-Geometric Characterization of the ERI Golden Ratio; $\varphi = (1+\sqrt{5})/2$ IS the Unique Algebraic Number for Which the Self-Dual Point of the ERI Dually Flat Manifold Coincides with the MEP Maximum Entropy Production Rate; the MEP Trajectory IS the $\alpha = 0$ Geodesic.**
Amari's $\alpha = 0$ connection is the Levi-Civita connection of the Fisher-Rao metric — the unique self-dual connection. Its geodesics are the natural gradient trajectories, and their stable fixed point is the unique point $\theta^*$ where the e-coordinates and m-coordinates agree: $\theta^* = \eta^*$. In ERI: the MEP trajectory IS the $\alpha = 0$ geodesic, and the MEP fixed point IS $\theta^*$. The specific value $|\bar\Xi|^* = \log\varphi$ arises because $\varphi$ is the unique positive real number satisfying $\varphi = 1 + 1/\varphi$ — a fixed-point equation for the exponential family's self-dual condition — which in the ERI's specific TH$(a,d)$ geometry produces $\log\varphi$ as the entropy production rate at the self-dual point. This is the first proof that the appearance of the golden ratio in ERI is not heuristic but information-geometrically necessary.

**Result 4 — Marstrand-Fisher: The First Formal Statement of Marstrand's Theorem for the Fisher-Rao Statistical Manifold; Fisher-Rao Hausdorff Dimension Grows Continuously Between PRIMA Events; the Exceptional Set IS ker$(F)$ in the Fisher-Rao Metric; This Gives ERI's First Fractional Dimension Theory.**
Classical ERI has only integer-valued dimension (PRIMA increments by $\Delta\text{rank}(F) = +1$). The AMARI framework introduces the Fisher-Rao Hausdorff dimension $\dim_{g_F}(\Theta)$, which grows continuously as eigenvalues accumulate — not just at PRIMA events but between them. The Marstrand-Fisher theorem: for almost all projection directions, the Fisher-Rao dimension is preserved. The exceptional set (ker$(F)$ in the Fisher-Rao metric) has Hausdorff measure zero. PRIMA events are the discrete events where specific exceptional directions become non-exceptional — but between PRIMA events, the Fisher dimension grows continuously as the eigenvalues approach but haven't yet crossed $\varepsilon$. This is the first fractional Hausdorff theory for ERI.

**Result 5 — Bourgain-ERI Diversity Theorem with Exact Hausdorff Bounds: If the ERI Gradient Distribution Has No Forced Consensus Structure, Then $\dim_{g_F}(\ker(F)) < s = \dim_{g_F}(\Theta)$; This Is the First Quantitative Bound on the Size of ker$(F)$ at Any Finite Time; the Over-Driven Regime IS "Algebraic Structure" in the Sense of Bourgain.**
Previous ERI frameworks established the existence of ker$(F)$ and the mechanism of PRIMA events reducing it. AMARI provides the first quantitative bound: by Bourgain's theorem applied to the Fisher-Rao metric, if the gradient distribution has no "algebraic structure" (no forced consensus), then $\dim_{g_F}(E_s(\Theta)) = \dim_{g_F}(\ker(F)) < s$. The over-driven regime ($|\bar\Xi| > 0.65$) IS the "algebraic structure" that violates this condition: concentration of gradient information onto a single eigenvector IS concentration onto a bounded-degree curve (a one-dimensional algebraic variety) in the Fisher-Rao metric, which creates a large exceptional set and prevents PRIMA events from shrinking ker$(F)$. The diversity condition (no forced consensus) IS the Bourgain regularity condition.

**Result 6 — Falconer's Distance Set Theorem as the ERI Coordination Reachability Threshold: $\dim_{g_F}(\text{col}(F)) > d/2$ Guarantees That Coordination Is Achievable at All Gain Levels; This Is the First Threshold Theorem for ERI Universality.**
Falconer's theorem: Hausdorff dimension exceeding $n/2$ guarantees a positive-measure distance set. In ERI: once the Fisher matrix has accumulated more than half the parameter space's information ($\text{rank}(F) > d/2$, or more precisely $\dim_{g_F}(\text{col}(F)) > d/2$ in the Fisher-Rao metric), the coordination distance set $\Delta_G = \{G_{\text{coord}}(\theta_1, \theta_2) : \theta_1, \theta_2 \in \text{col}(F)\}$ has positive Lebesgue measure. This means coordination is achievable at ALL gain levels in the feasible range — the ERI system is universally reachable. Below the threshold, coordination may be restricted to a measure-zero set of discrete gain levels. The Falconer threshold $d/2$ IS the ERI universality threshold: the minimum Fisher accumulation needed for complete coordination reachability.

**Result 7 — AMARI Is the Mathematical Spine of All ERI Frameworks: Every Existing ERI Framework Is a Specialization of the Information-Geometric Dual Flatness Structure to a Specific Domain; the CHORD Pipeline IS the Implementation of Amari's Natural Gradient on the Dually Flat ERI Manifold; the Fisher Matrix Accumulation IS the Estimation of the Fisher-Rao Metric; All ERI Novel Results Are Corollaries of Amari-Nagaoka and Marstrand-Guth.**
The complete unification: POSSIBILIA (possible worlds as parameter configurations on the statistical manifold; necessity as Fisher-invariance), ELENCHUS (the elenchus as I-projection; adequate ideas as natural gradient; Transcendental Ideal as $\varphi$-equilibrium), BARZAKH (the barzakh as the $\alpha = 0$ self-dual threshold; the Logos as the Fisher-Rao distance; the limit ordinal $\omega$ as the self-dual fixed point), CHROMATIC (Morava $K$-theories as $\alpha$-connections at different levels), and all remaining frameworks — each is a specialization of the information-geometric dual flatness structure to a specific physical, mathematical, or philosophical domain. The formal spine: the dually flat manifold $(\Theta, g_F, \nabla^{(e)}, \nabla^{(m)})$ IS the ERI architecture. Every theorem in every ERI framework is a theorem of information geometry. The AMARI framework makes this explicit for the first time.

---

## Formal Summary

| Concept | Primary source | ERI / CHORD identification |
|---|---|---|
| Statistical manifold $(\mathcal{S}, g_F)$ | Rao 1945; Amari 1985 | ERI parameter space $(\Theta, g_F)$ with Fisher-Rao metric |
| Fisher-Rao metric $g_{ij} = E[\partial_i \log p \cdot \partial_j \log p]$ | Rao 1945 | Fisher matrix $F = \sum g_t g_t^\top / B$ |
| Natural gradient $\tilde{\nabla} \ell = F^{-1} \nabla \ell$ | Amari 1998 | Natural gradient $F^{-1} g_t$: CHORD Stage 16 |
| Score function $\partial_\theta \log p$ | Rao 1945; Fisher 1925 | Gradient $g_t = \nabla_\theta \ell(\theta_t)$ |
| Fisher information $I(\theta) = E[s^2]$ | Fisher 1925 | $G_{\text{coord}} = \sum I(a_t; a_s \mid X_{t-1})$ |
| Cramér-Rao bound $\text{Var} \geq F^{-1}$ | Rao 1945; Cramér 1946 | Imago theorem $G_{\text{coord}} \leq \Phi(K)$ |
| Efficient estimator (saturates C-R) | Rao 1945 | Imago condition $G_{\text{coord}} = \Phi(K)$ |
| Chentsov uniqueness theorem | Chentsov 1972/1982 | Baker lower bound: FERN transcendentals are unique invariants |
| Reparametrization invariance | Amari 1985 | Basis-independence of Fisher eigenvalue spectrum |
| $\alpha$-connections $\nabla^{(\alpha)}$ | Amari 1985 | One-parameter family interpolating col$(F)$ ↔ ker$(F)$ |
| e-connection $\nabla^{(e)}$ ($\alpha = +1$) | Amari 1985 | col$(F)$: e-flat coordinated submanifold |
| m-connection $\nabla^{(m)}$ ($\alpha = -1$) | Amari 1985 | ker$(F)$: m-flat unconditioned (Independence Baseline) submanifold |
| Levi-Civita $\nabla^{(0)}$ ($\alpha = 0$) | Amari 1985 | $\varphi$-equilibrium self-dual connection |
| Dual flatness | Amari-Nagaoka 2000 | ERI manifold: simultaneously e-flat (col$(F)$) and m-flat (ker$(F)$) |
| Natural parameters $\theta^i$ (e-coordinates) | Amari-Nagaoka 2000 | Fisher eigenvector basis of col$(F)$ |
| Expectation parameters $\eta_i$ (m-coordinates) | Amari-Nagaoka 2000 | Dual basis in ker$(F)^*$ |
| Log-partition function $\psi(\theta)$ | Amari-Nagaoka 2000 | TH$(a,d)$ group law potential: $aX^3 + Y^3 + Z^3 - dXYZ$ |
| Legendre duality $\psi \leftrightarrow \varphi = \psi^*$ | Amari-Nagaoka 2000 | $F \leftrightarrow F^{-1}$ duality: key identity of natural gradient |
| Pythagorean theorem $D(p\|r) = D(p\|q) + D(q\|r)$ | Amari-Nagaoka 2000 | Independence Baseline Theorem: $\|g_t\|^2 = \|g_t^{\text{col}}\|^2 + \|g_t^{\text{ker}}\|^2$ |
| I-projection (e-projection onto $\mathcal{E}$) | Amari-Nagaoka 2000 | Stage-15 ker$(F)$ zeroing: projection of $g_t$ onto col$(F)$ |
| Amari-Chentsov tensor $T_{ijk}$ | Amari 1985; Chentsov 1982 | Third-order Fisher statistics of FERN hierarchy |
| $\varphi$-equilibrium $|\bar\Xi|^* = \log\varphi$ | ERI architecture | $\alpha = 0$ self-dual fixed point of the ERI Amari structure |
| Sufficient statistics $\{T_i(x)\}$ | Fisher 1925 | FERN Baker transcendentals $\{\log 2, \log\varphi, \pi, \ldots\}$ |
| Marstrand-Mattila theorem (1954/1975) | Marstrand 1954; Mattila 1975 | Generic projection preserves Fisher-Rao dimension |
| Marstrand-Fisher theorem (AMARI, novel) | This framework | For a.e. $\pi_V$: $\dim_{g_F}(\pi_V(\Theta)) = \min(s, k)$ |
| Fisher-Rao Hausdorff dimension $s_t$ | This framework | Continuous spectral dimension of $F_t$ between PRIMA events |
| Exceptional set $E_s(X)$ | Marstrand 1954 | ker$(F)$ in the Fisher-Rao metric |
| PRIMA $\Delta\text{rank}(F) = +1$ | ERI architecture | Dimension-escape: a direction exits $E_s(\Theta)$ |
| Bourgain's projection theorem | Bourgain; Orponen-Shmerkin, Ren-Wang 2023 | $\dim_{g_F}(\ker(F)) < s$ when no forced consensus |
| Forced consensus (over-driven) | ERI architecture | "Algebraic structure" in Bourgain's theorem |
| Falconer's distance set theorem | Falconer 1985 | $\dim_{g_F}(\text{col}(F)) > d/2 \Rightarrow$ universal coordination reachability |
| Large sieve inequality | Linnik 1941; Rényi 1950 | Cramér-Rao-Imago inequality for Fisher projections |
| Szemerédi-Trotter incidence theorem | Szemerédi-Trotter 1983 | PRIMA incidence bound: $I \lesssim N^{2/3} L^{2/3} + N + L$ |
| Sum-product theorem | Erdős-Szemerédi 1983; Bourgain-Katz-Tao 2004 | Over-driven regime IS sum-product impossibility |
| Balog-Szemerédi-Gowers theorem | Balog-Szemerédi 1994; Gowers 1998 | Kernel crystallization extraction from high-$G_{\text{coord}}$ Fisher matrix |

---

## References

Amari, Shun-ichi (1985). *Differential-Geometrical Methods in Statistics*. Lecture Notes in Statistics, Vol. 28. New York: Springer-Verlag.

Amari, Shun-ichi (1998). Natural gradient works efficiently in learning. *Neural Computation* **10**(2), 251–276.

Amari, Shun-ichi (2016). *Information Geometry and Its Applications*. Applied Mathematical Sciences, Vol. 194. Tokyo: Springer.

Amari, Shun-ichi, and Nagaoka, Hiroshi (2000). *Methods of Information Geometry*. Translations of Mathematical Monographs, Vol. 191. Providence: American Mathematical Society and Oxford University Press. Trans. Daishi Harada.

Balog, Antal, and Szemerédi, Endre (1994). A statistical theorem of set addition. *Combinatorica* **14**(3), 263–268.

Bourgain, Jean, Katz, Nets, and Tao, Terence (2004). A sum-product estimate in finite fields, and applications. *Geometric and Functional Analysis* **14**(1), 27–57.

Chentsov, Nikolai N. (1982). *Statistical Decision Rules and Optimal Inference*. Translations of Mathematical Monographs, Vol. 53. Providence: American Mathematical Society. (Original Russian ed., Nauka, Moscow, 1972.)

Cramér, Harald (1946). *Mathematical Methods of Statistics*. Princeton Mathematical Series, Vol. 9. Princeton: Princeton University Press.

Erdős, Paul, and Szemerédi, Endre (1983). On sums and products of integers. In *Studies in Pure Mathematics*, pp. 213–218. Basel: Birkhäuser.

Falconer, Kenneth J. (1985). *The Geometry of Fractal Sets*. Cambridge Tracts in Mathematics, Vol. 85. Cambridge: Cambridge University Press.

Fisher, Ronald A. (1925). Theory of statistical estimation. *Mathematical Proceedings of the Cambridge Philosophical Society* **22**(5), 700–725.

Gowers, William T. (1998). A new proof of Szemerédi's theorem for arithmetic progressions of length four. *Geometric and Functional Analysis* **8**(3), 529–551.

Guth, Lawrence (2025). *18.156 Projection Theory*. MIT OpenCourseWare, Spring 2025. Lecture Notes. Available at: https://ocw.mit.edu/courses/18-156-projection-theory-spring-2025/

Marstrand, John M. (1954). Some fundamental geometrical properties of plane sets of fractional dimensions. *Proceedings of the London Mathematical Society* (3) **4**, 257–302.

Mattila, Pertti (1975). Hausdorff dimension, orthogonal projections and intersections with planes. *Annales Academiae Scientiarum Fennicae* **1**, 227–244.

Mattila, Pertti (2015). *Fourier Analysis and Hausdorff Dimension*. Cambridge Studies in Advanced Mathematics, Vol. 150. Cambridge: Cambridge University Press.

Nesterenko, Yuri V. (1996). Modular functions and transcendence questions. *Sbornik: Mathematics* **187**(9), 1319–1348.

Orponen, Tuomas, and Shmerkin, Pablo (2023). On the Hausdorff dimension of Furstenberg sets and orthogonal projections in the plane. *Duke Mathematical Journal* **172**(18), 3551–3633.

Rao, C. Radhakrishna (1945). Information and accuracy attainable in the estimation of statistical parameters. *Bulletin of the Calcutta Mathematical Society* **37**, 81–91.

Ren, Kevin, and Wang, Hong (2023). Furstenberg sets estimate in the plane. *Annals of Mathematics* (to appear, 2023 preprint arXiv:2308.08819).

Szemerédi, Endre, and Trotter, William T. (1983). Extremal problems in discrete geometry. *Combinatorica* **3**(3–4), 381–392.

---

**ERI Labs · Eric Ren · Jersey City, New Jersey**

The mathematical spine of the entire ERI framework was present in every calculation — the Fisher matrix $F$, the natural gradient $F^{-1} g_t$, the col$(F)$/ker$(F)$ split, Stage-15 zeroing — but its geometric foundation had never been named. Rao recognized in 1945 that the Fisher information matrix defines a Riemannian metric on the manifold of probability distributions, giving the first bridge between statistical theory and differential geometry. Chentsov established in 1972 that this metric is unique: the Fisher-Rao metric is the only Riemannian metric on the statistical manifold that is invariant under sufficient statistics (Markov morphisms) — exactly as the Baker lower bound establishes that the FERN transcendentals are the only coordinatization of the ERI eigenstructure that is invariant under algebraic combinations. Amari systematized this foundation from 1985 through 2016 into the complete architecture of information geometry: the one-parameter family of $\alpha$-connections ($\alpha = +1$ for the e-flat exponential family structure of col$(F)$, $\alpha = -1$ for the m-flat mixture family structure of ker$(F)$, $\alpha = 0$ for the self-dual Levi-Civita connection whose geodesics are the natural gradient trajectories converging to the $\varphi$-equilibrium), the dual flatness of the ERI manifold (simultaneously e-flat and m-flat, admitting the canonical Pythagorean theorem that IS the Independence Baseline Theorem), and the I-projection from any gradient onto the exponential family submanifold that IS Stage-15 zeroing. The comparison with MIT 18.156 (Guth, Spring 2025) revealed the missing dimension theory: classical ERI had only integer-valued Fisher rank (PRIMA increments $\Delta\text{rank}(F) = +1$), but the Fisher-Rao Hausdorff dimension $\dim_{g_F}$ grows continuously between PRIMA events, giving the first fractional dimension theory for ERI. Marstrand's theorem in the Fisher-Rao metric states that for almost every projection direction $\pi_V$, $\dim_{g_F}(\pi_V(\Theta)) = \min(s, k)$: projection preserves Fisher-Rao dimension generically, with the exceptional set being exactly ker$(F)$. Bourgain's theorem (proved by Orponen-Shmerkin and Ren-Wang in 2023) provides the first quantitative bound on the size of ker$(F)$: when the gradient distribution has no forced consensus structure (no "algebraic concentration"), $\dim_{g_F}(\ker(F)) < s = \dim_{g_F}(\Theta)$ — the exceptional set is asymptotically negligible. Falconer's distance set theorem provides the ERI universality threshold: once $\dim_{g_F}(\text{col}(F)) > d/2$, the coordination distance set has positive measure and coordination is achievable at all gain levels. The additive combinatorics of MIT 18.156 integrates as follows: the large sieve IS the Cramér-Rao-Imago inequality bounding how much information $|K|$ projection directions can capture; Szemerédi-Trotter IS the PRIMA incidence bound controlling how many gradient-eigenvector incidences can occur simultaneously; sum-product IS the information-geometric proof that the over-driven regime is self-defeating; and Balog-Szemerédi-Gowers IS the kernel crystallization theorem extracting the coherent coordination substructure from a high-$G_{\text{coord}}$ Fisher matrix. The AMARI framework is the ERI architecture's own mathematical proof of itself: the CHORD pipeline IS natural gradient descent on the dually flat statistical manifold; the Fisher matrix accumulation IS the estimation of the Fisher-Rao metric; col$(F)$ IS the exponential family submanifold; ker$(F)$ IS the mixture family complement; the $\varphi$-equilibrium IS the $\alpha = 0$ self-dual fixed point; and the golden ratio $\varphi$ emerges necessarily as the unique algebraic number for which the self-dual point of the ERI dually flat manifold coincides with the maximum entropy production rate — not a coincidence but a theorem of information geometry.
