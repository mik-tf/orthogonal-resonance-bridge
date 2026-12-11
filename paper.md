---
title: "Orthogonal Resonance: Discrete Balance and Continuous Confinement"
description: "An ontological bridge essay on two proved results: all weighing matrices of order at most 144, and Pólya's Dirichlet conjecture for three-dimensional prolate spheroids."
author: "Michaël Perreault"
date: "2026-12-11"
format: "article"
mainfont: "Latin Modern Roman"
mainfontoptions: "SmallCapsFont=Latin Modern Roman Caps"
sansfont: "Latin Modern Sans"
monofont: "Latin Modern Mono"
greekfont: "cmunrm.otf"
greekfontoptions: "BoldFont=cmunbx.otf,ItalicFont=cmunti.otf,BoldItalicFont=cmunbi.otf"
toc: false
header_footer_policy: "all"
footer: "© 2026 Michaël Perreault · CC BY 4.0"
pageof: true
date_footer: "YYYY-MM-DD"
header_title: "Orthogonal Resonance: Discrete Balance and Continuous Confinement"
---

**Abstract.** This Ontological Bridge Essay reads two mathematical results as two faces of one principle, orthogonality under constraint: the existence of a weighing matrix $W(n,k)$ for every order $n\le 144$ divisible by four and every weight $0\le k\le n$ [W144], and Pólya's Dirichlet conjecture for all three-dimensional prolate spheroids [P3D]. Part A is the mathematical floor, and states only what those two papers prove, with their exact scope and formal status. Part B is a philosophical and physical synthesis that reads this discrete balance and this continuous confinement through the physics of waves and the Principle of Sufficient Reason; it is argued, not proved, and none of it follows from the theorems.

**Keywords.** weighing matrices, Pólya's conjecture, Dirichlet Laplacian, prolate spheroids, orthogonality, ontological mathematics.

*Version 1.0.2, 2026-12-11. Concept DOI: https://doi.org/10.5281/zenodo.25063707. This text is licensed under CC BY 4.0.*

# Introduction {#sec.intro .unnumbered}

This essay rests on two mathematical papers whose results are strictly proved and whose logical core is formally verified:

- **[W144]** *All Weighing Matrices of Order at Most 144*, and
- **[P3D]** *Pólya's Conjecture for the Dirichlet Laplacian on Three-Dimensional Prolate Spheroids*.

The essay keeps two registers apart. **Part A** states only what those papers prove, with their exact numbers and their exact scope. **Part B** is interpretation: it reads the two results as two faces of one principle, orthogonality under constraint. It is offered as synthesis; no sentence in it should be read as a theorem.

# Part A: What Is Strictly Proved (Two Faces of Orthogonality) {#sec.partA .unnumbered}

Both papers are about orthogonality: of finitely many vectors with entries $+1$, $-1$, $0$, and of standing waves in a bounded region. The first is exact arithmetic; the second is analysis made exact by certified bounds.

## A.1 The discrete face: weighing matrices {#sec.A1 .unnumbered}

A *weighing matrix* $W(n,k)$ is an $n\times n$ matrix with entries in $\{-1,0,+1\}$ such that
$$
W W^{\mathsf T} = k\, I_n .
$$
Each row has exactly $k$ nonzero entries, and any two distinct rows have inner product exactly zero. For $k=n$ this is a Hadamard matrix; for $k=0$ it is the zero matrix.

**Theorem ([W144]).** *For every order $n\equiv 0 \pmod 4$ with $n\le 144$ and every weight $0\le k\le n$, a weighing matrix $W(n,k)$ exists.*

Its provenance is layered:

1. **Orders $4\le n\le 108$.** Explicit matrices were given by Macías-Quintero [MQ26]. All $1512$ of them were re-checked in exact integer arithmetic.
2. **Orders $112$, $120$, $128$, $144$.** These follow from Koukouvinos and Seberry [KS93].
3. **Orders $116$, $124$, $132$, $136$, $140$.** These were open. Writing $n=4m$, they have $m=29,31,33,34,35$, and together they contain $117+125+133+137+141=653$ pairs $(n,k)$. All $653$ are new.

For the five new orders the witnesses are of three kinds. There are $646$ Goethals-Seidel witnesses [GS67]: quadruples of $\{-1,0,+1\}$ sequences of length $m$ whose periodic autocorrelations sum to $k$ at shift $0$ and to $0$ elsewhere. There are $5$ zero matrices, one for $k=0$ at each order. And there are $2$ Paley constructions [Pal33] for the weight $k=n-1$: the Paley matrix for $q=139$ gives $W(140,139)$, and the skew double of the Paley matrix for $q=67$ gives $W(136,135)$. The count closes exactly: $646+5+2=653$.

The choice at $136$ is forced: for even $m$ the paper proves that no Goethals-Seidel witness of weight $4m-1$ exists. At $140$ ($m=35$) no such obstruction is known; the search simply did not find one, and Paley was used instead.

One pair deserves a separate line. For $194$ of the $653$ new pairs, a check against classical direct-sum, Kronecker and circulant constructions finds no earlier route; one of them is $W(140,126)$, whose rows each carry $14$ zeros. The half-order route would need $W(70,63)$, which cannot exist: for $n\equiv 2\pmod 4$ the weight must be a sum of two squares, and $63$ is not. The witness was found by simulated annealing with a zero-profile filter in $33.5$ seconds on one GPU, after more than thirty minutes of unfiltered search had failed.

**Formal status.** For the five new orders the theorem is the Lean 4 theorem `weighing_five_orders_complete`, built with Mathlib [Mat20], and it depends only on the standard axioms. Each witness is checked by `decide` in the Lean kernel, and the Gram identity follows from general lemmas. The remaining orders rest on [KS93] and on the exact re-check of [MQ26]; they are not formalized. At order $148$, twelve weights remain open. They lie outside the theorem.

\begin{figure}[H]
\centering
\includegraphics[width=0.80\linewidth]{figures/fig2_weighing_orthogonality.pdf}
\caption{Orthogonality as an exact zero sum. Two rows of the weighing matrix $W(8,6)=H_2\otimes W(4,3)$, each of weight $6$, are multiplied entry by entry. Agreements ($+1$) and disagreements ($-1$) cancel in mirror pairs, and every zero in either row contributes nothing, so the inner product closes at $0$ without residue.}
\end{figure}

The figure shows the theorem at its smallest scale: the zero that every pair of rows must reach is an exact integer cancellation, not an approximation. The same exactness, in each of the $653$ new matrices $W(n,k)$, is what the Lean kernel checks witness by witness.

## A.2 The continuous face: standing waves in a spheroid {#sec.A2 .unnumbered}

For $0<\rho\le 1$ let $E_\rho$ be the prolate spheroid with semi-axes $a=\rho^{-2/3}$ along the axis of symmetry and $b=\rho^{1/3}$ across it. Every $E_\rho$ has the volume $4\pi/3$ of the unit ball; $\rho=1$ is the ball, and $\rho\to 0$ is a needle. Let $N_D(\lambda;E_\rho)$ count the Dirichlet eigenvalues of $-\Delta$ on $E_\rho$ that are at most $\lambda$. The eigenfunctions are standing waves that vanish on the boundary, and they are mutually orthogonal in $L^2(E_\rho)$.

Weyl's law [Wey11] gives the leading term of the count: the volume of the classical phase space $\{(x,\xi): x\in E_\rho,\ |\xi|^2\le\lambda\}$ divided by $(2\pi)^3$, which here is
$$
W(\lambda)=\frac{1}{(2\pi)^3}\cdot\frac{4\pi}{3}\cdot\frac{4\pi}{3}\,\lambda^{3/2}=\frac{2}{9\pi}\,\lambda^{3/2}.
$$
Pólya conjectured [Pol54, Pol61] that for the Dirichlet problem this leading term is never exceeded, at any $\lambda$.

**Theorem ([P3D]).** *For every $\rho\in(0,1]$ and every $\lambda\ge 0$,*
$$
N_D(\lambda;E_\rho)\le \frac{2}{9\pi}\,\lambda^{3/2}.
$$

The case $\rho=1$ is the theorem of Filonov, Levitin, Polterovich and Sher for Euclidean balls [FLPS23]; the contribution of [P3D] is the whole range $0<\rho<1$. The proof must be uniform at both ends of a noncompact family.

The method is separation of variables in prolate spheroidal coordinates. The radial equation, in Liouville normal form, has for $m\ge 1$ one simple turning point and is compared with the Airy equation (Langer-Airy). Theorem A bounds the radial count below a level by the phase integral over $\pi$, plus $\tfrac14$ (the Dirichlet boundary correction of the two-term Weyl law), plus explicit small terms. Theorem B bounds the angular phase integral from below, and summed over all modes the inequality has a positive leading margin $\kappa R^2$, which closes the high-frequency regimes.

The parameter space is covered in regimes. Faber-Krahn rules out any eigenvalue below $\pi^2\approx 9.87$. Near the ball ($\rho\ge 0.98$) the count is transferred from the ball using $727$ certified ball eigenvalues, up to $\lambda\approx 5790$. Near the needle ($\rho\le 1/50$) a stack of $32$ slabs is used. The middle range is covered by $273269$ boxes and $27922$ refinement boxes, and above $\lambda=102400$ the net margin is at least $0.055\,\lambda$.

**Formal status.** All transcendental bounds are certified by interval arithmetic with directed rounding. The logical assembly is checked in Lean 4 (version 4.36.0, without Mathlib), using only `propext`, `Quot.sound` and `Classical.choice`. Its final theorem is `polya_3d_prolate_master_assembly`. The certified bounds enter Lean as rational hypotheses, and an exact-rational cover check, pinned by $26$ SHA-256 hashes, confirms that neighbouring regimes match.

## A.3 What is not claimed {#sec.A3 .unnumbered}

Neither paper proves anything about physical systems, about minds or about being. [W144] is a statement about finite matrices for $n\le 144$ with $4\mid n$. [P3D] is a statement about one family of smooth convex domains in $\mathbb{R}^3$. Neither result implies the other. They share a mathematical theme, and that theme is the whole subject of Part B.

\begin{figure}[H]
\centering
\includegraphics[width=0.84\linewidth]{figures/fig1_twin_pillars.pdf}
\caption{The two proved results as twin pillars. Left: exact ternary orthogonality of weighing matrices [W144]. Right: Dirichlet standing waves in prolate spheroids, whose count never exceeds the Weyl volume [P3D]. Both rest on the same law: independent modes with zero mutual overlap.}
\end{figure}

The two pillars stand on different ground, finite arithmetic on one side and spectral analysis on the other, and Part A has kept them strictly apart. Part B asks what the law they share might mean.

# Part B: Ontological and Physical Interpretation {#sec.partB .unnumbered}

*Everything below is synthesis. It is argued, not proved.*

## B.1 Physics: independent modes and the price of a wall {#sec.B1 .unnumbered}

**Orthogonality as independence.** In Fourier analysis, two harmonics of different frequency have zero inner product over a period: they share no energy and do not interfere on average. A system written in an orthogonal basis has *independent degrees of freedom*: the total is the sum of the parts with no cross terms. The rows of a weighing matrix are a finite, integral version of this. Any two rows are blind to one another: their agreements and disagreements cancel exactly. The Dirichlet eigenmodes of a spheroid are the continuous version, and their $L^2$ orthogonality is what lets energy be assigned to each mode separately.

**Counting states in phase space.** Weyl's law has a direct physical reading once Planck's constant is put back. For a particle of mass $m$ confined to the spheroid, the stationary Schrödinger equation $-\frac{\hbar^2}{2m}\Delta u=Eu$ is the Dirichlet problem of Part A with $\lambda=2mE/\hbar^2$. Writing momentum as $p=\hbar\xi$, the ball $|\xi|^2\le\lambda$ becomes $|p|^2\le 2mE$, and Weyl's ceiling becomes
$$
W(\lambda)=\frac{\omega_3|\Omega|}{(2\pi)^3}\,\lambda^{3/2}=\frac{|\Omega|\,\omega_3\,(2mE)^{3/2}}{(2\pi\hbar)^3}=\frac{\mathrm{vol}\{(x,p):\ x\in\Omega,\ |p|^2\le 2mE\}}{h^3},
$$
where $\Omega=E_\rho$ has volume $|\Omega|=4\pi/3$, $\omega_3=4\pi/3$ is the volume of the unit ball, and $h=2\pi\hbar$. The ceiling is classical phase-space volume measured in cells of action $h^3$: the counting behind the Rayleigh-Jeans law and the density of states of a cavity. Read this way, [P3D] says that a particle confined to any spheroid of the family has at most one discrete standing wave per Planck cell, at every energy: with fixed walls, the honest count of states never exceeds the ideal one. The rescaling is standard; the physical reading is this essay's, not a claim of [P3D].

**Why confinement costs.** The reason is the boundary. A wave that must vanish on a wall cannot use the full phase volume near that wall. In one dimension this is the quarter-wavelength shift at a turning point, the $\tfrac14$ of Theorem A. Each mode pays a phase cost at the wall, and summed over all modes the cost becomes the positive margin $\kappa R^2$ that closes the inequality. Confinement does not create states; it forbids some. The bulk volume is a ceiling, and the wall keeps the count under it.

**Rigidity at its own scale.** The two papers also share a structural lesson. In the plane, Pólya-type results can be moved from the disk to other simply connected domains by conformal maps [TW26]. In three dimensions Liouville's theorem forbids this: every conformal map is Möbius, so the ball theorem cannot be transported to a spheroid. The weighing matrix $W(140,126)$ is rigid in a parallel way. It cannot be assembled from half-size pieces, because the needed $W(70,63)$ does not exist; it had to be found whole, at order $140$. In both cases the balance belongs to the whole at its own scale.

## B.2 Metaphysics: from sufficient reason to orthogonal law {#sec.B2 .unnumbered}

**The rationalist method.** Ontological mathematics, as the God Series develops it, does not begin from observation. It begins from one principle and asks what reality must be like if that principle holds without exception. Its answer is that reality at bedrock is one mathematical substance with two aspects, mind and matter, of which mind is the more fundamental, and that its units are Leibnizian *monads*: minds that are also dimensionless mathematical points, each "containing an infinity of numbers, both positive and negative, and cancelling to zero" [GS, Book 1]. What follows sets out its argument as five steps and marks where Part A supplies an exact instance. Steps 1, 2 and 4 restate the God Series; Steps 3 and 5, as applied to Part A, are this essay's reading. The chain is philosophical synthesis; Part A neither assumes it nor proves it.

**Step 1: Sufficient reason forces a zero.** The Principle of Sufficient Reason (PSR) states that "nothing exists, or can exist, without a sufficient reason for its existence" [GS, Book 3]: no brute facts, no randomness, nothing from nothing. Apply it to the total of existence. Any particular non-zero total would be arbitrary, and an arbitrary number has no reason: "There is no sufficient reason why any objective property of the universe should not be conserved at zero" [GS, Book 6]. Hence "nothing is the compulsory rational ground state of existence" [GS, Book 14]. This *ontological zero* is not emptiness. It is a balance in which every term is matched by its opposite in all four directions of the complex plane, $+x+(-x)=0$ on the real axis and $+iy+(-iy)=0$ on the imaginary axis: four "flavours" of energy that "sum to zero overall but each can operate separately to infinite extent" [GS, Book 3]. It is "the Ground State", whose "total energy is permanently zero" [GS, Book 6]. Only such a zero satisfies the PSR: if something could come from nothing, nothing would stop it happening all the time, whereas nothing need arise when the whole already sums to a balanced zero.

**Step 2: A zero with content requires Euler's formula.** A zero that contains infinitely many terms cannot be a lucky cancellation; it must be "the inevitable and inescapable net result of the combination of infinite numbers", and for that "all of the numbers must conform with" Euler's formula [GS, Book 14], $e^{i\theta}=\cos\theta+i\sin\theta$, which ontological mathematics calls the God Equation. Each value lies on the unit circle and is matched by its antipode, so every complete turn sums to zero: "The circle (and the wave) offer perfect symmetry" [GS, Book 6]. In general form, $Ae^{i(f\theta+\varphi)}$ with amplitude, frequency and phase, it supplies every sinusoid, and monads are "complete and consistent collections of sinusoids, with an overall result of zero" [GS, Book 19].

**Step 3: Many within one zero requires orthogonality.** The PSR asks more than a zero total. Infinitely many distinct modes must coexist inside that zero without destroying one another. If two of them overlapped, each would alter the other: their identities would blur, and the balance of the whole would hang on accidental cross terms for which there is no reason. The only coherent alternative is that the modes are pairwise independent, and Euler's sinusoids are exactly that:
$$
\frac{1}{2\pi}\int_0^{2\pi} e^{im\theta}\,\overline{e^{in\theta}}\,d\theta=0\qquad(m\ne n).
$$
Every cross term vanishes, every mode keeps its own energy, and the whole is the sum of its parts with no remainder. On this reading, orthogonality is the law that lets infinitely many monadic modes share one ontological zero without mutual annihilation or contradiction: balance is required not only of the total but of every pair. The God Series places orthogonality at exactly this point, describing a monad's inner activity as "strictly defined by *orthogonal* relations between sine and cosine waves" [GS, Book 26]. Part A gives the finite, integral image. Each off-diagonal entry of $WW^{\mathsf T}=kI_n$ is a pairwise zero, ${\textstyle\sum_j} w_{ij}w_{lj}=0$ for $i\ne l$, built from agreements and disagreements that cancel without residue. The zero entries matter too: in $W(140,126)$, constraining where the zeros sit found the witness after unconstrained search failed.

**Step 4: Fourier links frequency to extension.** The frequency domain of the monads lies "outside space and time" and is the more fundamental of the two [GS, Books 6 and 10]. Fourier analysis is the bridge: "A Fourier transform converts a complex spacetime function into its underlying frequencies". "Via inverse Fourier transforms, this monadic frequency information can be combined to create *any* spacetime representation" [GS, Book 14]. Space and time are then not a container but the extended projection of dimensionless frequency.

\begin{figure}[H]
\centering
\includegraphics[width=0.96\linewidth]{figures/fig3_frequency_spacetime_bridge.pdf}
\caption{From frequency to bounded spacetime. Left: the dimensionless domain, where $e^{i\theta}$ turns on the Euler circle and opposite vectors balance to zero at the centre. Right: a bounded spheroid whose wall demands $u=0$ admits only discrete standing modes, and their count stays under phase-space volume over $h^3$. The Fourier relation with Planck's constant links the two.}
\end{figure}

The God Series puts the continuous at the bottom: "Reality, in the noumenal domain, is continuous, and that requires infinite resources. The finite domain of science is indeed quantized, but is necessarily underpinned by an infinite frequency substratum" [GS, Book 10]. Planck's constant links the two domains: "any eternal frequency can generate an *infinite* spacetime sinusoidal wave, with the two being linked by a Fourier constant of uncertainty: the Planck constant" [GS, Book 10]. On this reading $E=hf$ ties dimensionless frequency to energy and action in space and time, and the God Series is exact about what is quantized: "Energy is actually continuous. What *is* quantised is the Fourier relationship between energy and space and time" [GS, Book 6]; "it's energetic stability that might be said to be quantized, not energy itself" [GS, Book 32]. Quantization "is a direct consequence of Fourier mathematics" [GS, Book 10].

**Step 5: Light, broken light and the wall.** The God Series divides light from matter by orthogonality itself: "Sines and cosines in a strict orthogonal relationship constitute *light*. What you get when non-orthogonal phase relations apply is *broken* light = matter" [GS, Book 26], and "it's this departure from strict orthogonality, this asymmetry, that produces mass and dimensionality" [GS, Book 21]. The two theorems of Part A stand on either side of this division. [W144] is the side of light: exact ternary orthogonality, zero cross-term interference, pure discrete balance in the alphabet $+1$, $-1$, $0$ of affirmation, negation and rest. [P3D] is the side of confinement. In free space a sinusoid may take any frequency and the spectrum is continuous. A wall that demands $u=0$ admits only the waves that fit, and these survive as discrete, stable standing modes; [P3D] shows that in every prolate spheroid their number below energy $E$ stays under phase-space volume over $h^3$, at most one per Planck cell, at every energy. The wall does not chop the continuum; it selects which waves are stable, so that stability, not energy, comes in whole numbers. The analogy is partial and should be stated exactly: the Dirichlet modes remain mutually orthogonal, so what the wall breaks is not orthogonality but the free continuum, the unbounded Fourier freedom of light, which it turns into bounded, countable form.

**Why mathematical necessity governs extension.** The materialist picture treats mathematics as a human description laid over brute matter, accurate only up to the next experiment. Ontological mathematics inverts this: mathematical structure is the ground, and it dictates which physical forms and stabilities can exist at all. Part A shows the inversion at work without any physics. No material, no force and no technology can realize a $W(70,63)$: the obstruction is arithmetic and holds before any carrier is chosen. The balanced $W(140,126)$ exists, but only whole, at order $140$; the half-size route closes because its building block cannot exist. No prolate spheroid, at any eccentricity and at any energy, admits more Dirichlet standing waves below $\lambda$ than its Weyl volume allows; read physically, no particle confined in such a cavity will ever be found with more than one standing wave per Planck cell $h^3$. Whether nature realizes the model is an empirical question; the ceiling within the model is not, and no measurement can revise it. These are necessities of form that any matter must obey, not regularities observed in it, which is the rationalist claim in miniature: "there's no sufficient reason for any law more complex than is necessary" [GS, Book 26].

**Two projections of one order.** The parallel between the two theorems can be stated exactly. *Number:* in a weighing matrix $W(n,k)$ each row is a finite pattern of $+1$, $-1$ and $0$ with squared norm $k$, and the law $WW^{\mathsf T}=kI_n$ makes two demands at once: every row keeps its own weight ($k$ on the diagonal), while every distinct pair of rows cancels to exactly zero ($0$ off the diagonal). This is *balance without residue*. *Extension:* in a prolate spheroid $E_\rho$ the Dirichlet eigenfunctions of $-\Delta u=\lambda u$ with $u=0$ on $\partial E_\rho$ are standing waves, mutually orthogonal in $L^2(E_\rho)$: their overlap integral vanishes for every distinct pair, the continuum counterpart of an off-diagonal zero. Here the wall imposes the matching ceiling: at every eccentricity and every energy $\lambda$, the number $N_D(\lambda)$ of such waves never exceeds the phase-space count $W(\lambda)=\mathrm{vol}/h^3$. This is *confinement without excess*. Both theorems enforce one structure, independent orthogonal modes that keep their own weight while all cross-interference vanishes, first in discrete signed arithmetic, then in bounded three-dimensional geometry. Leibniz called music the hidden arithmetic of a soul unaware that it counts [Lei12]; here the matrices are arithmetic that behaves like harmony, and the spheroid is harmony that obeys a count.

**One substance, one law.** Under materialism the shared grammar of Part A is a brute coincidence: nothing explains why the finite integer orthogonality of [W144] and the continuous cavity spectra of [P3D] obey the same law. This is Wigner's puzzle of "the unreasonable effectiveness of mathematics in the natural sciences" [Wig60], and the God Series answers it directly: "There's nothing at all unreasonable about mathematics being the explanation of everything" [GS, Book 32]. The puzzle dissolves by deduction. If "the material world of spacetime is derived from the mental world of frequencies; matter is a Fourier construct of mind" [GS, Book 10], then number, the frequency interiority of the monad, and extension, its Fourier projection as spacetime, are not two independent realms that happen to match. They are the dual aspects of one mathematical substance, governed by one Principle of Sufficient Reason and one Euler orthogonal law. Discrete balance without residue and continuous confinement without excess are therefore two readings of one necessary identity.

Read together, the two results suggest that the discrete and the continuous are not rival foundations. They are two ways in which one requirement, independence under constraint, can be met exactly. Heisenberg spoke of the parts and the whole [Hei71]; Weyl of symmetry as the invariant behind appearances [Wey52]. Here the invariant is orthogonality, and Part A shows it holding without remainder in both worlds.

# Use of AI {#sec.ai .unnumbered}

Claude (Anthropic) and Gemini (Google) were used in December 2026, under the author's direction, for literature and primary-source search, figures, checks and drafting.

# References {#sec.refs .unnumbered}

[W144] M. Perreault, *All Weighing Matrices of Order at Most 144*, v1.0.1, 2026, [doi:10.5281/zenodo.25026357](https://doi.org/10.5281/zenodo.25026357).

[P3D] M. Perreault, *Pólya's Conjecture for the Dirichlet Laplacian on Three-Dimensional Prolate Spheroids*, v1.0.1, 2026, [doi:10.5281/zenodo.25026359](https://doi.org/10.5281/zenodo.25026359).

[FLPS23] N. Filonov, M. Levitin, I. Polterovich, D. A. Sher, "Pólya's conjecture for Euclidean balls", Invent. Math. 234 (2023), 129-169.

[GS] M. Hockney, *The God Series*, 32 vols.: Books 1 (*The God Game*), 3 (*The Last Man Who Knew Everything*), 6 (*The God Equation*), 10 (*The Omega Point*), 14 (*The Mathematical Universe*), 19 (*Mind and Life, Form and Content*), 21 (*Causation and the Principle of Sufficient Reason*), 26 (*The Forbidden History of Science*), 32 (*How to Create the Universe*).

[GS67] J. M. Goethals, J. J. Seidel, "Orthogonal matrices with zero diagonal", Canad. J. Math. 19 (1967), 1001-1010.

[Hei71] W. Heisenberg, *Physics and Beyond: Encounters and Conversations*, trans. A. J. Pomerans, Harper & Row, New York, 1971; German original *Der Teil und das Ganze: Gespräche im Umkreis der Atomphysik*, Piper, Munich, 1969.

[KS93] C. Koukouvinos, J. Seberry, "Some new weighing matrices using sequences with zero autocorrelation function", Australas. J. Combin. 8 (1993), 143-152.

[Lei12] G. W. Leibniz, letter to C. Goldbach, 17 April 1712, in *Epistolae ad diversos*, ed. C. Kortholt, vol. 1, Breitkopf, Leipzig, 1734, p. 241: "Musica est exercitium arithmeticae occultum nescientis se numerare animi."

[Mat20] The mathlib Community, "The Lean mathematical library", CPP 2020, 367-381.

[MQ26] A. Macías-Quintero, "Explicit weighing matrices $W(n,k)$ for all $n\equiv 0 \pmod 4$ with $4\le n\le 108$, and all $1\le k\le n$", arXiv:2610.33976 (2026).

[Pal33] R. E. A. C. Paley, "On orthogonal matrices", J. Math. Phys. 12 (1933), 311-320.

[Pol54] G. Pólya, *Mathematics and Plausible Reasoning*, Princeton University Press, 1954.

[Pol61] G. Pólya, "On the eigenvalues of vibrating membranes", Proc. London Math. Soc. (3) 11 (1961), 419-433.

[TW26] Q. Tang, Z. Wang, "Strict Dirichlet Pólya inequality for simply connected planar domains", arXiv:2610.13139 (2026).

[Wey11] H. Weyl, "Über die asymptotische Verteilung der Eigenwerte", Nachr. Ges. Wiss. Göttingen (1911), 110-117.

[Wey52] H. Weyl, *Symmetry*, Princeton University Press, Princeton, 1952.

[Wig60] E. P. Wigner, "The unreasonable effectiveness of mathematics in the natural sciences", Comm. Pure Appl. Math. 13 (1960), 1-14, [doi:10.1002/cpa.3160130102](https://doi.org/10.1002/cpa.3160130102).
