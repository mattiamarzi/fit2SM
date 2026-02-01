# API quick reference

All public objects live under the `fit2sm` import path.

## dcGM

```python
from fit2sm.dcgm import DcGMModel

model = DcGMModel(strengths=strengths, L=L_obs)
res = model.fit(tol=1e-12, max_iter=5000)

print(res.z)
print(res.L_hat, res.L_target)
P = res.P
k_hat = res.expected_degrees
```

`DcGMModel.fit(...)` returns a `DcGMResult` dataclass with:

- `z: float`
- `P: np.ndarray`
- `expected_degrees: np.ndarray`
- `L_target: float`
- `L_hat: float`
- `abs_error_L: float`

## UBCM

```python
from fit2sm.ubcm import UBCMModel

model = UBCMModel(degrees=k_obs)
res = model.fit(max_steps=2000, tol=1e-10, eps=1e-12)

print(res.converged, res.max_abs_error)
eta = res.eta
x = res.x
k_hat = res.expected_degrees

P = model.probabilities()
```

`UBCMModel.fit(...)` returns a `UBCMResult` dataclass with:

- `eta: np.ndarray` (log multipliers)
- `x: np.ndarray` (multipliers)
- `expected_degrees: np.ndarray`
- `max_abs_error: float`
- `n_steps: int`
- `converged: bool`

## Fit2SM

```python
from fit2sm.fit2sm import Fit2SMModel

model = Fit2SMModel(strengths=strengths, L=L_obs, S=S_obs)

res = model.fit(
    outer_max_steps=1,
    inner_tol=1e-6,
    inner_max_iter=200,
    return_P=True,
)

print(res.z, res.y)
print(res.L_hat, res.S_hat)
P = res.P
```

`Fit2SMModel.fit(...)` returns a `Fit2SMResult` dataclass. The most commonly used fields are:

- `z: float`
- `y: float`
- `L_target: float`
- `S_target: float`
- `L_hat: float`
- `S_hat: float`
- `kappa: np.ndarray` (mean-field degrees used by the model)
- `k_hat: np.ndarray` (expected degrees implied by the fitted probabilities)
- `inner_converged: bool`
- `outer_converged: bool`
- `inner_n_iter: int`
- `outer_n_iter: int`

### Legacy dict access

For backwards compatibility with older notebooks, `Fit2SMResult` supports:

- `res["z"]`, `res["L_hat"]`, etc. via `__getitem__`
- `res.to_dict()` to obtain a plain `dict`

### Fixing the degree sequence (for example to the observed one)

To keep $\kappa$ fixed:

```python
res = model.fit(
    use_true_degrees=True,
    degrees=k_obs,
    outer_max_steps=1,
)
```
In this mode, the multiplicative factors are the UBCM Lagrange multipliers `x_i` (computed internally from `degrees`), i.e. Fit2SM uses `x_i x_j` rather than `strengths_i strengths_j` in `p_ij`. The UBCM Lagrange multipliers are treated as fixed node's fitnesses.