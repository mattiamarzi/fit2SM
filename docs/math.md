# Mathematical overview

This note summarizes the models solved by the package.

Throughout, we consider **undirected binary** networks with $N$ nodes and adjacency matrix
$A=(a_{ij})$, $a_{ij}\in\{0,1\}$, $a_{ij}=a_{ji}$, $a_{ii}=0$.

## Basic quantities

The degree of node $i$ is
$$
k_i = \sum_{j\neq i} a_{ij}.
$$

The number of links is
$$
L = \sum_{i<j} a_{ij}.
$$

The total number of two-stars (wedges) is
$$
S = \sum_i \binom{k_i}{2}
  = \frac{1}{2}\sum_i k_i (k_i - 1).
$$

Matching $S$ corresponds to matching the second moment of the degree distribution.
In particular, one can express the empirical second moment and the sample variance in terms of $(L,S)$
(see the accompanying paper for details).

## UBCM (Undirected Binary Configuration Model)

The UBCM is the canonical maximum-entropy model that matches the expected degree sequence.
It assumes independent edges with probabilities
$$
p^{\mathrm{UBCM}}_{ij} = \frac{x_i x_j}{1 + x_i x_j}, \qquad i\neq j,
$$
where the node parameters $x_i>0$ are chosen so that
$$
\sum_{j\neq i} p^{\mathrm{UBCM}}_{ij} = k_i^{\ast}, \qquad \forall i,
$$
with $k_i^{\ast}$ denoting the target degrees.

## dcGM (density-corrected Gravity Model)

The dcGM is a fitness-based variant of the UBCM used under partial information.
Given nonnegative fitness proxies (strengths) $s_i$, it assumes
$$
p^{\mathrm{dcGM}}_{ij} = \frac{z\, s_i s_j}{1 + z\, s_i s_j}, \qquad i\neq j,
$$
where the single parameter $z>0$ is chosen to match the expected number of links:
$$
\sum_{i<j} p^{\mathrm{dcGM}}_{ij} = L^{\ast}.
$$

## Fit2SM (Fitness-based Two-Star Model)

Fit2SM is a fitness-induced, mean-field variant of the two-star model.
Given fitness proxies $s_i$, it defines independent edges with
$$
p^{\mathrm{fit2SM}}_{ij} = \frac{z\, s_i s_j\, y^{\kappa_i + \kappa_j}}{1 +z\, s_i s_j\, y^{\kappa_i + \kappa_j}}, \qquad i\neq j,
$$
where $z>0$ and $y>0$ are global parameters and $\kappa=(\kappa_i)$ is a vector of mean-field degrees. Here the fitness proxies $s_i$ act as multiplicative factors associated to the degree constraints.

For fixed $\kappa$, the model-implied expected degrees are
$$
\hat k_i = \sum_{j\neq i} p^{\mathrm{fit2SM}}_{ij},
$$
and the fitted moments are
$$
\hat L = \sum_{i<j} p^{\mathrm{fit2SM}}_{ij},\\
\hat S = \sum_i \binom{\hat k_i}{2}
       = \frac{1}{2}\sum_i \hat k_i (\hat k_i - 1).
$$

The parameters $(z,y)$ are determined by matching the targets $(L^{\ast}, S^{\ast})$:
$$
\hat L = L^{\ast}, \qquad \hat S = S^{\ast}.
$$

### Self-consistency on $\kappa$

Fit2SM can enforce a fixed point for the mean-field degrees:
$$
\kappa \leftarrow \hat k,
$$
implemented as an **outer iteration**. Inside each outer iteration, an **inner solver** calibrates $(z,y)$ for the
current $\kappa$ (the implementation uses a damped Newton method in $(\log z, \log y)$ for numerical stability).

A commonly used fast approximation is to stop after one outer step by initializing $\kappa$ from dcGM:
$$
\kappa^{(0)}_i = \sum_{j\neq i} p^{\mathrm{dcGM}}_{ij}.
$$

### Fixed-degree mode

If a target degree sequence is available, one can keep $\kappa$ fixed (often to the observed degrees) and only solve
the inner calibration:
```python
res = model.fit(use_true_degrees=True, degrees=k_obs)
```
In this case, using the strengths as proxies for the Lagrange multipliers associated with the degrees would be inconsistent. What we do is to solve for the UBCM multipliers $x_i$ which reproduce the target degrees. Then, we obtain
$$
p^{\mathrm{fit2SM}}_{ij} = \frac{z\, x_i x_j\, y^{\kappa_i + \kappa_j}}{1 +z\, x_i x_j\, y^{\kappa_i + \kappa_j}}, \qquad i\neq j,
$$
where the parameters $x_i$ are fixed and treated as nodes' fitnesses, while $z$ and $y$ are determined by matching the observed values of $L$ and $S$.
It is important to notice that it is not possible to solve for $x_i$ and $S$ simultaneously (i.e., to reproduce both the degree sequence and the number of two-stars); this is the reason why we chose this approach. Read the linked paper for further details.

## Notes on numerical stability

The implementation evaluates probabilities in log-space to avoid overflow in products such as
$z\, s_i s_j\, y^{\kappa_i + \kappa_j}$, but the mathematical model above is unchanged.
