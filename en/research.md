---
lang: en
key: research
title: Research
permalink: /en/research/
---
<p class="lead">My research focuses on how to build prior knowledge into machine learning models, with mathematical guarantees. This knowledge may come from a mechanistic model, such as population balances in epidemiology; from operators that encode a reduced or approximate physical model, in kernel methods; from the structure of an evolution equation; or from expert opinion, such as Black–Litterman views in online portfolio selection.</p>

## Thesis topics

My thesis, *Informed Machine Learning with Guarantees: Prior Structure in Prediction, Identification and Decision*, studies models in which a known structure is completed by a learned part. It is organized around four problems.

### Prediction: neural operator splitting

Many evolution equations combine a linear operator with a nonlinear term. In the model, the nonlinear term is learned by a neural network $$N_\theta$$, and the linear operator $$L_\phi$$ may be known or depend on parameters $$\phi$$ to be identified:

$$
\widehat U' = L_\phi \widehat U + N_\theta(\widehat U).
$$

Operator splitting then treats each part with the numerical method that suits it. The focus is on the stability of these models.

### Identification: functional rates in epidemiology

In compartmental models the population balance is known, but rates such as transmission change with time and with the state of the epidemic. The problem is to recover the rates $$u_\ell$$ from partial, noisy observations of the compartments $$\mathbf{x}$$:

$$
\mathbf{x}' = f_0(\mathbf{x}) + \sum_{\ell} u_\ell(t, \mathbf{x})\, f_\ell(\mathbf{x}).
$$

This is an inverse problem in which prior knowledge enters both through the structure of the compartmental model and through regularization.

### Identification in a kernel space: physics-informed kernels

A function $$h^*$$ is estimated from noisy samples, with the help of a reduced or approximate physical model, given in advance (for example, a differential equation with its boundary conditions) and written with known linear operators $$\mathbf{A}_j$$:

$$
y_i = h^*(x_i) + \varepsilon_i, \qquad \mathbf{A}_j h^* \approx b_j.
$$

The problem is formulated in reproducing kernel Hilbert spaces, where kernel methods meet inverse problems.

### Decision: Black–Litterman views in online portfolio selection

In online portfolio selection, an investor chooses a portfolio $$\mathbf{w}_t$$ in each period and then observes the price relatives $$\mathbf{x}_t$$. The loss is the negative log-wealth of the period:

$$
f_t(\mathbf{w}) = -\log \langle \mathbf{w}, \mathbf{x}_t \rangle.
$$

The Black–Litterman model combines a market equilibrium with the views of experts. The goal is to understand the use of these views in online learning.

## Other topics

### Seismic inversion and physics-informed networks

In the IMPA–Petrobras project, the subsurface propagation velocity $$c$$ is recovered from seismograms $$r$$ by solving

$$
\min_c \tfrac12 \lVert G(c) - r \rVert^2 + \alpha R(c),
$$

where $$G$$ is given by a wave equation. The publications on this topic include coauthored neuro-spectral architectures, in which the evolution equation is projected onto a spectral basis and the coefficients are integrated by a neural ODE, which enforces causality in time.

### Flows in river networks

A river network is modeled as a directed graph: each channel is an edge, with its own equations, and each junction is a vertex. In a channel, the shallow-water equations for the velocity $$u$$ and the depth $$h$$, linearized around a uniform steady flow $$(U, H)$$, form a hyperbolic system:

$$
\frac{\partial \mathbf{w}}{\partial t} + \mathbf{A} \frac{\partial \mathbf{w}}{\partial x} = 0, \qquad \mathbf{w} = \begin{pmatrix} u \\ h \end{pmatrix}, \qquad \mathbf{A} = \begin{pmatrix} U & g \\ H & U \end{pmatrix}, \qquad \lambda = U \pm \sqrt{gH}.
$$

Well-posedness depends on the number of compatibility conditions at each junction and the number of boundary conditions at each open end. The count comes from the waves that leave the point. If $$\mathbf{A}$$ has $$n$$ eigenvalues, $$r$$ of them negative, a confluence of two channels into one needs $$n + r$$ conditions, and a bifurcation needs $$2n - r$$. In subcritical flow, $$n = 2$$ and $$r = 1$$, so both need three. They come from the balances of mass and momentum at the junction of channels $$i$$, $$j$$ and $$k$$, with widths $$B_i$$, $$B_j$$ and $$B_k$$:

$$
B_i\, u(t, x_i) \pm B_j\, u(t, x_j) = B_k\, u(t, x_k), \qquad h(t, x_i) = h(t, x_j) = h(t, x_k),
$$

where the sign depends on the type of junction. The same count applies to a movable bed, whose level $$e$$ changes as the flow carries sediment. In Gradowczyk's model, with solid discharge $$Q_s(u, h)$$ per unit width,

$$
\frac{\partial u}{\partial t} + u \frac{\partial u}{\partial x} + g \frac{\partial (h + e)}{\partial x} = 0, \qquad \frac{\partial h}{\partial t} + \frac{\partial (uh)}{\partial x} = 0, \qquad \frac{\partial e}{\partial t} + \frac{\partial Q_s}{\partial x} = 0.
$$

The linearized system has a third eigenvalue, close to zero when sediment transport is weak. When it is positive and the flow is subcritical, a confluence needs four conditions, and the additional one is the balance of solid mass.

## Publications

{% include publications.html %}

## Projects

<ul class="dated">
<li><span class="when">2023–2026</span><span class="what"><strong>IMPA – Petrobras</strong> (IMPA Center for Projects and Innovation). Seismic inversion with physics-informed neural networks and uncertainty quantification. Project fellow.</span></li>
<li><span class="when">2023</span><span class="what"><strong>IMPA – Hurb.</strong> Demand estimation and pricing of travel packages.</span></li>
</ul>
