---
layout: post
title: "How singular is a matrix semicircle at zero?"
math: true
description: "For a matrix semicircle with a full coefficient pencil, the density at zero blows up as |x|^(-l/(l+2)), where l is read off the lattice of tight subspaces of the pencil."
---

Let $$S = A_1 \otimes s_1 + \ldots + A_r \otimes s_r$$, where $$A_i \in M_n(\mathbb C)$$ are Hermitian matrices and $$s_i$$ are free scalar semicircles. When does its distribution have a singularity at zero, and how strong is it?

You can think about free semicircles as large independent GUE matrices $$X_i$$, and then the question is how many eigenvalues of the sum $$A_1 \otimes X_1 + \ldots + A_r \otimes X_r$$ are located close to $$0$$.

<!--more-->

One kind of singularity is well understood. The distribution of $$S$$ can have an atom only at zero, and by a theorem of Hoffmann, Mai and Speicher the atom is absent exactly when the pencil $$\mathcal A = (A_1, \ldots, A_r)$$ is **full**: $$\dim \sum_i A_i V \geq \dim V$$ for every subspace $$V \subseteq \mathbb C^n$$. So let us assume that the pencil is full. Then the distribution has a density $$f$$, and the question is whether $$f$$ blows up at zero and at which rate.

The answer should clearly depend on the properties of the matrix pencil $$\mathcal A$$, but these pencils are notoriously difficult to classify for $$r \geq 3$$. So we can only hope that the problem is simpler than the general classification problem.

Let us call a subspace $$V$$ **tight** if $$\dim \sum_i A_i V = \dim V$$. This is an ersatz for an invariant subspace of a matrix. Often a tight subspace has a tight complement, and then the pencil splits: after independent changes of basis in the source and in the target,

$$
P A_i Q = \begin{bmatrix} C_i & 0 \\ 0 & D_i \end{bmatrix}.
$$

However, sometimes they come alone, and then we get a singularity:

$$
S = \begin{bmatrix} 0 & s_1 \\ s_1 & s_2 \end{bmatrix}
$$

has the density $$f(x) \sim c \vert x\vert ^{-1/3}$$ at $$x = 0$$. Here the only nontrivial tight subspace is $$\langle e_1 \rangle$$.

The tight subspaces form a self-dual lattice (if $$V$$ is tight then $$(\mathcal A V)^\perp$$ is also tight, where $$\mathcal A V = \sum_i A_i V$$). So a natural guess is that the degree of singularity should be somehow related to the length of the longest chain in this lattice.

This is not quite right, since the matrix semicircle

$$
S = \begin{bmatrix} 0 & s_1 \\ s_1 & 0\end{bmatrix}
$$

has a non-trivial lattice of tight subspaces (every line in $$\mathbb C^2$$ is tight) but it is not singular. However, it is almost right. Call an interval $$[U, V]$$ of the lattice **complemented** if every tight subspace $$X$$ between $$U$$ and $$V$$ has a tight complement $$Y$$ in this interval: $$X \cap Y = U$$ and $$X + Y = V$$. The relevant parameter is the smallest number $$m$$ of steps in a filtration

$$
0 = F_0 \subset F_1 \subset \ldots \subset F_m = \mathbb C^n
$$

by tight subspaces in which every interval $$[F_{j-1}, F_j]$$ is complemented. We set $$\ell = m - 1$$.

In the first example the filtration is $$0 \subset \langle e_1 \rangle \subset \mathbb C^2$$. The intervals $$[0, \langle e_1 \rangle]$$ and $$[\langle e_1 \rangle, \mathbb C^2]$$ are complemented but $$[0, \mathbb C^2]$$ is not, so $$m = 2$$ and $$\ell = 1$$. In the second example the interval $$[0, \mathbb C^2]$$ is itself complemented, so $$m = 1$$ and $$\ell = 0$$.

Then the main theorem says that for a full pencil the density at zero is

$$
f(x) \sim c\, \vert x\vert ^{-\ell/(\ell + 2)}, \qquad x \to 0,
$$

with a constant $$c > 0$$.

A few comments. First, $$\ell$$ is an integer between $$0$$ and $$n - 1$$, so the only possible exponents are $$0, 1/3, 1/2, 3/5, \ldots, (n-1)/(n+1)$$. Second, $$\ell$$ depends only on the real span of the matrices $$A_i$$: if we take semicircles $$s_i$$ with any positive definite covariance instead of free ones, the constant $$c$$ changes but the exponent does not. Third, the density is bounded at zero exactly when $$\ell = 0$$, that is, when the whole lattice of tight subspaces is complemented. In terms of eigenvalues, the limiting proportion of eigenvalues in $$[-t, t]$$ is of order $$t^{2/(\ell+2)}$$ instead of $$t$$.

All these exponents do occur. Let $$F_n$$ be the $$n \times n$$ matrix with ones on the anti-diagonal, and $$H_n$$ the matrix with ones on the next anti-diagonal below it, $$(H_n)_{ij} = \delta_{i+j, n+2}$$. Then $$S = F_n \otimes s_1 + H_n \otimes s_2$$ has $$\ell = n - 1$$ and the density $$f(x) \sim c\vert x\vert ^{-(n-1)/(n+1)}$$. For $$n = 2$$ this is our first example. This exponent appeared before in the work of Kolupaiev on staircase variance profiles, and Krüger and Renfrew obtained the exponents $$\ell/(\ell+2)$$ for random matrices with a variance profile, where $$\ell$$ is read off from the zero pattern of the profile. The theorem above covers arbitrary full pencils. (The paper: [*A lattice formula for the singularity exponent of a matrix semicircle*](https://hexagonmath.org/2612.10981v1).)

Naturally, for the proof we need to look at the Dyson equation that determines the Cauchy transform of the spectral measure. It turns out that it is more convenient to look at the Dyson action

$$
\begin{gathered}
F_u(W) = -\log\det W + \frac12 \mathrm{Tr}\big(W \eta(W)\big) + u\, \mathrm{Tr}\, W,\\
\eta(W) = \sum_i A_i W A_i,
\end{gathered}
$$

defined on positive definite matrices $$W$$. The Dyson equation at $$z = i u$$, which is $$W^{-1} = u + \eta(W)$$, is its first order condition. Denote the minimum of the Dyson action by $$\mathcal E(u)$$. Its derivative in $$u$$ is $$\mathrm{Tr}\, W(u)$$ at the minimizer, and this is, up to a constant, the Poisson integral $$P(u)$$ of the spectral measure at height $$u$$:

$$
\mathcal E(u) - \mathcal E(0) = n \pi \int_0^u P(v)\, dv ,
$$

where $$\mathcal E(0)$$ is the limit of $$\mathcal E(u)$$ as $$u \downarrow 0$$. So the exponent of the singularity is determined by the behavior of $$\mathcal E(u)$$ as $$u \downarrow 0$$. Namely,

$$
f(x) \approx \vert x\vert ^{-\gamma} \iff \mathcal E(u) - \mathcal E(0) \approx u^{1 - \gamma}.
$$

(The passage back from the Poisson integral to the density uses the fact that the Cauchy transform is an algebraic function.)

The next interesting thing happens when we look more closely at $$\mathcal E(u)$$.

By definition it is $$\min_{W} F_u(W)$$ over positive definite matrices $$W$$. Writing $$W = c\, g^* g$$, where $$c > 0$$ and $$g \in SL_n(\mathbb C)$$, and optimizing over $$c$$, we come to a simpler optimization problem: $$\mathcal E(u) - \mathcal E(0)$$ is comparable, up to constant factors, to

$$
J(u) = \inf_g \Big(N(g \cdot \mathcal A) - \nu + u \Vert g\Vert ^2_2\Big),
$$

where $$g \cdot \mathcal A$$ denotes the pencil $$(g A_1 g^*, \ldots, g A_r g^*)$$,
$$N(\mathcal B) = \sum_i \Vert B_i\Vert _2^2$$, $$\Vert \cdot\Vert _2$$ is the Hilbert–Schmidt norm, and $$\nu = \inf_g N(g \cdot \mathcal A)$$.

We call this function the **regularized excess energy**. It measures how close we can drive the norm of the pencil to its infimum by congruences from $$SL_n(\mathbb C)$$ if we penalize the size of the congruences with parameter $$u > 0$$.

So we are looking for the most efficient ways to apply congruence transformations to get to the infimum.

Here is how it works in the first example, where $$A_1 = E_{12} + E_{21}$$ and $$A_2 = E_{22}$$. Take $$g = \mathrm{diag}(t, 1/t)$$, which stretches the tight subspace $$\langle e_1 \rangle$$. Then $$g A_1 g^* = A_1$$ and $$g A_2 g^* = t^{-2} E_{22}$$, so that $$N(g \cdot \mathcal A) = 2 + t^{-4}$$ and $$\nu = 2$$. The price is $$u \Vert g\Vert _2^2 \approx u t^2$$. Balancing $$t^{-4}$$ against $$u t^2$$ gives $$t = u^{-1/6}$$ and $$J(u) \leq C u^{2/3}$$, hence $$\gamma \leq 1/3$$. In this example one can also see by hand that nothing does better. If $$g^* g = \begin{bmatrix} p & q \\ \bar q & r \end{bmatrix}$$, then $$N(g \cdot \mathcal A) - \nu = r^2 + 4 (\mathrm{Re}\, q)^2$$, and $$\det g^* g = 1$$ forces $$\Vert g\Vert _2^2 = p + r \geq 1/r$$. So the quantity to minimize is at least $$r^2 + u/r \geq c\, u^{2/3}$$, and $$\gamma = 1/3$$.

Here is where tight subspaces first come into play in general. A filtration by tight subspaces gives congruences that stretch its layers at different rates, as in the example. Every block of the transformed pencil, and the price $$u\Vert g\Vert _2^2$$, then scale as powers of $$u$$. Optimizing over the rates we obtain a tropical linear program that gives us an upper bound on $$J(u)$$ and therefore an upper bound on the exponent $$\gamma$$.

However, the really hard part is obtaining the lower bound and showing that there is no better way to drive the norm of $$g \cdot \mathcal A$$ to its infimum. In the example this was a two-line computation. In general, a family of congruences can change its preferred coordinates with $$u$$, and this is where we need the heavy artillery of geometric invariant theory.

We think about $$g \cdot \mathcal A$$ as an action of the reductive group $$G = SL_n(\mathbb C)$$ on pencils. In the singular case the orbit of $$\mathcal A$$ is not closed, since the infimum of $$N(g \cdot \mathcal A)$$ is not achieved by any $$g$$ (this is Kempf–Ness theory, in the real form due to Richardson and Slodowy). However, the closure of this orbit contains a unique closed orbit! So we can take a representative $$\mathcal B$$ of minimal norm in this closed orbit and create a slice through $$\mathcal B$$: a subspace transversal to the orbit of $$\mathcal B$$ and invariant under the stabilizer $$H$$ of $$\mathcal B$$. Near the closed orbit every pencil is, up to a bounded change of coordinates, of the form $$\mathcal B + s$$ with $$s$$ in the slice, and two such pencils can be congruent only through an element of $$H$$.

So instead of studying how the pencil $$\mathcal A$$ moves under the action of $$g$$, we can write $$\mathcal A = \mathcal B + s_*$$, after a fixed change of coordinates, and study how the residual vector $$s_*$$ moves under the action of the stabilizer $$H$$ and how it approaches zero. The problem becomes

$$
\inf_{h \in H} \Big( \Vert h \cdot s_*\Vert ^2 + u \Vert h\Vert _2^2 \Big).
$$

In the example, $$\mathcal B = (A_1, 0)$$ and $$s_* = (0, E_{22})$$, the stabilizer $$H \cong SU(1,1)$$ is the group of congruences that preserve $$A_1$$, and $$\mathrm{diag}(t, 1/t)$$ is a one-parameter subgroup of $$H$$ that contracts $$s_*$$ to zero.

Changing the setting to that with an explicit limit point makes the problem easier. The group $$H$$ is reductive, so its elements can be written as $$h = k_1 e^{a} k_2$$, where $$k_1, k_2$$ belong to a compact group and $$a$$ to a fixed family of commuting Hermitian matrices. For fixed $$k_2$$, both terms are sums of exponentials of linear functions of $$a$$, and we get a tropical linear program again. The difficulty with the changing directions of approach for different $$u$$ is handled by compactness in $$k_1, k_2$$. Finally, the directions of fastest approach – the destabilizing directions of the stabilizer – give filtrations by tight subspaces of the original pencil, so they coincide with our earlier directions.

This allows us to obtain a matching lower bound.

As a byproduct, in the singular case we get an inequality that does not mention free probability at all:

$$
N(g \cdot \mathcal A) - \nu \geq C \big(\Vert g\Vert _2^2\big)^{-2/\ell} \qquad \text{for all } g \in SL_n(\mathbb C),
$$

and the power $$2/\ell$$ is sharp. It says how large a congruence must be in order to bring the pencil close to its minimal norm.

Now, in the simplest example

$$
S = \begin{bmatrix} 0 & s_1 \\ s_1 & s_2 \end{bmatrix},
$$

where the pencil is $$A_1 = E_{12} + E_{21}$$ and $$A_2 = E_{22}$$,
the tight subspace was related to the existence of the Jordan block $$A_1^{-1} A_2 = E_{12}$$.

Naturally, the question is whether something similar holds in general. Indeed, if $$A_1$$ is invertible, then a subspace is tight exactly when it is invariant under all the matrices $$A_1^{-1} A_i$$. These matrices generate an algebra $$E$$, and the tight subspaces are the submodules of $$\mathbb C^n$$ over this algebra. An interval of the lattice is complemented exactly when the corresponding quotient module is semisimple. Then it turns out that $$\ell + 1$$ is the Loewy length of the module $$\mathbb C^n$$ over $$E$$: the smallest $$q$$ such that $$J^q\, \mathbb C^n = 0$$, where $$J$$ is the radical of $$E$$. For example, for the pencil $$(F_n, H_n)$$ above, $$F_n^{-1} H_n$$ is a single nilpotent Jordan block of size $$n$$, its invariant subspaces form a chain, and the Loewy length is $$n$$.

If $$A_1$$ is not invertible, and moreover there are no invertible elements in the span of the $$A_i$$, we can still use this construction by passing to amplifications of the pencil, in which the matrices $$A_i$$ are replaced by all the matrices $$X \otimes A_i$$ with $$X \in M_d(\mathbb C)$$. As it turns out, amplifications do not change $$\ell$$, and fullness is exactly what guarantees an invertible element in some amplification.

The significance of this is that there are standard methods for calculating the Loewy length, and in particular, if the coefficients are in $$\mathbb Q(i)$$, then $$\ell$$ can be calculated in polynomial time.
