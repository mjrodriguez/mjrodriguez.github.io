---
title: "PhD Research: Line-Based DG on GPUs"
summary: Preconditioners for high-order, line-based discontinuous Galerkin methods on GPUs. My doctoral research in applied mathematics at UC Santa Cruz.
order: 1
---

My doctoral research at UC Santa Cruz focused on tensor-product preconditioners for line-based discontinuous Galerkin (line DG) methods. I worked with Professor [Dongwook Lee](https://users.soe.ucsc.edu/~dongwook/) and [Will Pazner](https://pazner.github.io/).

## The problem

High-order discontinuous Galerkin (DG) methods suit GPUs well: they do a lot of computation for each byte of memory they move, and each element only needs data from its neighbors.

The difficulty is the time step. With explicit time integration, the largest stable step shrinks quickly as the polynomial order $p$ grows, roughly

$$
\Delta t \lesssim C \frac{h}{p^2},
$$

where $h$ is the element width and $C$ is the Courant constant. Implicit time integration avoids that limit, but every step then requires solving a large sparse linear system. Solving it efficiently takes a good preconditioner, and the Jacobian matrix that preconditioners are usually built from can be too large for GPU memory.

## The approach

Line DG couples each node only to the nodes along the same coordinate lines, so its Jacobian is much sparser than that of standard nodal DG. My work looked at preconditioners that use the tensor-product structure of the elements to keep memory use low on GPUs.

![Stencils and sparsity patterns of line DG, DG-SEM and nodal DG]({{ "/assets/dg-stencil-comparison.png" | relative_url }})

*Stencils and Jacobian sparsity patterns for line DG, DG-SEM and nodal DG. Line DG has the fewest nonzeros. Figure from Persson, "[A sparse and high-order accurate line-based discontinuous Galerkin method for unstructured meshes](https://doi.org/10.1016/j.jcp.2012.09.008)", Journal of Computational Physics 233 (2013).*

## Results

*Coming soon.*

{% comment %} TODO: add results, e.g. plots of solver iterations, runtime and GPU throughput. Put images in assets/. {% endcomment %}

## Learn more

- [Why GPUs? And Why DG?]({% post_url 2020-12-30-Why-DG-Why-GPUs %})
- [Introduction to DG Jargon]({% post_url 2021-02-18-Intro-to-DG-jargon %})
- [Presentations]({{ "/research/" | relative_url }})
