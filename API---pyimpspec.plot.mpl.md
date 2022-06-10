**Table of Contents**

- [pyimpspec.plot.mpl](#pyimpspec-plot-mpl)
	- [plot_bode](#pyimpspec-plot-mpl-plot_bode)
	- [plot_circuit](#pyimpspec-plot-mpl-plot_circuit)
	- [plot_data](#pyimpspec-plot-mpl-plot_data)
	- [plot_exploratory_tests](#pyimpspec-plot-mpl-plot_exploratory_tests)
	- [plot_fit](#pyimpspec-plot-mpl-plot_fit)
	- [plot_mu_xps](#pyimpspec-plot-mpl-plot_mu_xps)
	- [plot_nyquist](#pyimpspec-plot-mpl-plot_nyquist)
	- [plot_residual](#pyimpspec-plot-mpl-plot_residual)



# **pyimpspec.plot.mpl**

## **pyimpspec.plot.mpl.plot_bode**


```python
def plot_bode(data: Union[DataSet, KramersKronigResult, FittingResult], color_mag: str = "black", color_phase: str = "black", line: bool = False, fig: Optional[Figure] = None, axes: List[Axes] = [], num_per_decade: int = 100) -> Tuple[Figure, List[Axes]]:
```

_Parameters_
```python
data: Union[DataSet, KramersKronigResult, FittingResult]
```


```python
color_mag: str = "black"
```


```python
color_phase: str = "black"
```


```python
line: bool = False
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


```python
num_per_decade: int = 100
```


_Returns_
```python
Tuple[Figure, List[Axes]]
```
## **pyimpspec.plot.mpl.plot_circuit**


```python
def plot_circuit(circuit: Circuit, f: Union[List[float], ndarray] = [], min_f: float = 0.1, max_f: float = 100000.0, data: Optional[DataSet] = None, visible_data: bool = False, title: Optional[str] = None, fig: Optional[Figure] = None, axes: List[Axes] = []) -> Tuple[Figure, List[Axes]]:
```

_Parameters_
```python
circuit: Circuit
```


```python
f: Union[List[float], ndarray] = []
```


```python
min_f: float = 0.1
```


```python
max_f: float = 100000.0
```


```python
data: Optional[DataSet] = None
```


```python
visible_data: bool = False
```


```python
title: Optional[str] = None
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


_Returns_
```python
Tuple[Figure, List[Axes]]
```
## **pyimpspec.plot.mpl.plot_data**


```python
def plot_data(data: DataSet, title: Optional[str] = None, fig: Optional[Figure] = None, axes: List[Axes] = []) -> Tuple[Figure, List[Axes]]:
```

_Parameters_
```python
data: DataSet
```


```python
title: Optional[str] = None
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


_Returns_
```python
Tuple[Figure, List[Axes]]
```
## **pyimpspec.plot.mpl.plot_exploratory_tests**


```python
def plot_exploratory_tests(scored_tests: List[Tuple[float, KramersKronigResult]], mu_criterion: float, data: DataSet, title: Optional[str] = None, fig: Optional[Figure] = None, axes: List[Axes] = []) -> Tuple[Figure, List[Axes]]:
```

_Parameters_
```python
scored_tests: List[Tuple[float, KramersKronigResult]]
```


```python
mu_criterion: float
```


```python
data: DataSet
```


```python
title: Optional[str] = None
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


_Returns_
```python
Tuple[Figure, List[Axes]]
```
## **pyimpspec.plot.mpl.plot_fit**


```python
def plot_fit(fit: Union[FittingResult, KramersKronigResult], data: Optional[DataSet] = None, title: Optional[str] = None, fig: Optional[Figure] = None, axes: List[Axes] = []) -> Tuple[Figure, List[Tuple[Axes]]]:
```

_Parameters_
```python
fit: Union[FittingResult, KramersKronigResult]
```


```python
data: Optional[DataSet] = None
```


```python
title: Optional[str] = None
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


_Returns_
```python
Tuple[Figure, List[Tuple[Axes]]]
```
## **pyimpspec.plot.mpl.plot_mu_xps**


```python
def plot_mu_xps(scored_tests: List[Tuple[float, KramersKronigResult]], mu_criterion: float, color_mu: str = "black", color_xps: str = "black", color_criterion: str = "black", fig: Optional[Figure] = None, axes: List[Axes] = []) -> Tuple[Figure, List[Axes]]:
```

_Parameters_
```python
scored_tests: List[Tuple[float, KramersKronigResult]]
```


```python
mu_criterion: float
```


```python
color_mu: str = "black"
```


```python
color_xps: str = "black"
```


```python
color_criterion: str = "black"
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


_Returns_
```python
Tuple[Figure, List[Axes]]
```
## **pyimpspec.plot.mpl.plot_nyquist**


```python
def plot_nyquist(data: Union[DataSet, KramersKronigResult, FittingResult], color: str = "black", line: bool = False, fig: Optional[Figure] = None, axis: Optional[Axes] = None, num_per_decade: int = 100) -> Tuple[Figure, Axes]:
```

_Parameters_
```python
data: Union[DataSet, KramersKronigResult, FittingResult]
```


```python
color: str = "black"
```


```python
line: bool = False
```


```python
fig: Optional[Figure] = None
```


```python
axis: Optional[Axes] = None
```


```python
num_per_decade: int = 100
```


_Returns_
```python
Tuple[Figure, Axes]
```
## **pyimpspec.plot.mpl.plot_residual**


```python
def plot_residual(result: Union[KramersKronigResult, FittingResult], color_re: str = "black", color_im: str = "black", fig: Optional[Figure] = None, axes: List[Axes] = []) -> Tuple[Figure, List[Axes]]:
```

_Parameters_
```python
result: Union[KramersKronigResult, FittingResult]
```


```python
color_re: str = "black"
```


```python
color_im: str = "black"
```


```python
fig: Optional[Figure] = None
```


```python
axes: List[Axes] = []
```


_Returns_
```python
Tuple[Figure, List[Axes]]
```
