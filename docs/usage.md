# Usage

This page collects practical usage patterns for `fit2SM`.

## Installation

```bash
pip install fit2SM
```

The import path is `fit2sm` (lowercase):

```python
from fit2sm.fit2sm import Fit2SMModel
```

## Fit Fit2SM from data

Assume you have:

- node strengths (fitness proxies) $s_i \ge 0$,
- the observed number of links $L = \sum_{i<j} a_{ij}$,
- the observed two-star count $S = \sum_i \binom{k_i}{2}$, where $k_i = \sum_{j\neq i} a_{ij}$.

```python
import numpy as np
from fit2sm.fit2sm import Fit2SMModel

model = Fit2SMModel(strengths=strengths, L=L_obs, S=S_obs)
res = model.fit(outer_max_steps=1, inner_tol=1e-6, inner_max_iter=200)

print(res.z, res.y)
print(res.L_hat, res.S_hat)
```

### Getting the probability matrix

```python
res = model.fit(return_P=True)
P = res.P
```

`P[i, j]` is the fitted link probability $p_{ij}$, and the diagonal is set to zero.

## Optional solver controls

### Outer fixed point iterations

To iterate until $\kappa$ is self-consistent (mean-field degrees):

```python
res = model.fit(
    outer_max_steps=25,
    outer_tol=1e-6,
    inner_tol=1e-8,
    inner_max_iter=200,
)
```

The result includes both the current iterate (`k_hat`) and the fixed point variable (`kappa`).

### Fix $\kappa$ to observed degrees

If you want to bypass the outer iteration and fix $\kappa$:

```python
res = model.fit(
    use_true_degrees=True,
    degrees=k_obs,
    outer_max_steps=1,
)
```

In this mode, the solver calibrates only $(z, y)$ for the supplied degree sequence.

## dcGM and UBCM

### dcGM

```python
from fit2sm.dcgm import DcGMModel

dcgm = DcGMModel(strengths=strengths, L=L_obs)
dcgm_res = dcgm.fit(tol=1e-12, max_iter=5000)

print(dcgm_res.z, dcgm_res.L_hat)
P = dcgm_res.P
```

### UBCM

```python
from fit2sm.ubcm import UBCMModel

ubcm = UBCMModel(degrees=k_obs)
ubcm_res = ubcm.fit(max_steps=2000, tol=1e-10)

print(ubcm_res.converged, ubcm_res.max_abs_error)
P = ubcm.probabilities()
```
