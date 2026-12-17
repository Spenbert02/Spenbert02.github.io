---
title: "Discrete Laplace-Beltrami operator via piecewise linear Galerkin projection"
header:
  teaser: "posts/laplacian_normals.png"
---

Given a closed, manifold piecewise linear surface mesh $$S$$, we want to compute a discrete approximation of the Laplace-Beltrami operator. With a proper per-triangle euclidean metric this is equivalent to the normal Laplace operator. Consider the piecewise linear representation of a scalar function on the surface $$u = \sum_j u_j \phi_j$$, where $$\phi_j$$ are the standard per-vertex linear hat functions. We can derive a piecewise linear approximation of the Laplace-Beltrami operator $$\Delta u$$ by projecting it into the same function space $$\{\phi_j\}_{j=1\ldots N}$$, with $$N$$ vertices. So we have the approximate representation:

$$\Delta u_h = \sum_j v_j \phi_j \tag{1}$$

Using galerkin projection, we enforce $$\langle \Delta u - \Delta u_h, \phi_i \rangle = 0$$ for all $$\phi_i$$ in the test(=trial) space:

$$\int_{S} \Delta u_h \phi_i dS = \int_{S} \Delta u \phi_i dS \tag{2}$$

Using integration by parts, with no boundary term as $$S$$ is closed:

$$\int_S \Delta u \phi_i dS = -\int_S \nabla u \cdot \nabla \phi_i dS \tag{3}$$

Subbing (1) and (3) into (2):

$$\int_S \phi_i \left( \sum_j v_j \phi_j \right) dS = -\int_S \nabla \phi_i \cdot \nabla \left( \sum_j u_j \phi_j \right) dS \tag{4}$$

$$\sum_j v_j \int_S \phi_i \phi_j dS = -\sum_j u_j \int_S \nabla \phi_i \cdot \nabla \phi_j dS$$

Or in matrix form, with $$M_{ij} = \int_S \phi_i \phi_j dS$$ and $$C_{ij} = - \int_S \nabla \phi_i \cdot \nabla \phi_j dS$$, and $$u$$, $$v$$ in column vector form:

$$Mv=Cu \Rightarrow v=M^{-1}Cu \tag{5}$$

Explicitly computing the entries of $$M$$ and $$C$$:

$$
M_{ij} = \int_S \phi_i \phi_j dS =
\begin{cases}
\sum_{T \ni i} A_T / 6 & \text{if } i = j \\
(A_{T_1} + A_{T_2})/12 & \text{if } i \neq j \text{ and edge } ij \text{ exists} \\
0 & \text{else}
\end{cases}
$$

$$
C_{ij} = \int_S \nabla \phi_i \cdot \nabla \phi_j dS =
\begin{cases}
\frac{1}{2}(\cot \alpha_{ij} + \cot \beta_{ij}) & \text{if } i \neq j \text{ and edge } ij \text{ exists} \\
-\sum_{j \neq i} C_{ij} & \text{if } i = j \\
0 & \text{else}
\end{cases}
$$

Which is the familiar cotangent Laplacian matrix $$L = M^{-1} C$$. Below are the laplacian normals computed for a manifold surface (magnitudes shown at log scale):

<figure>
  <img src="/images/posts/laplacian_normals.png" alt="Laplacian normals drawn as pink arrows on a blue triangle mesh surface">
</figure>
