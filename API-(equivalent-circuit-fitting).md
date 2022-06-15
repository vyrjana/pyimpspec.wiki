## **pyimpspec.FittingResult**

An object representing the results of fitting a circuit to a data set.

```python
class FittingResult(object):
	circuit: Circuit
	parameters: Dict[str, Dict[str, FittedParameter]]
	pseudo_chisqr: float
	minimizer_result: MinimizerResult
	frequency: ndarray
	impedance: ndarray
	real_residual: ndarray
	imaginary_residual: ndarray
	method: str
	weight: str
```

_Constructor parameters_

```python
circuit: Circuit
```
- The fitted circuit.

```python
parameters: Dict[str, Dict[str, FittedParameter]]
```
- Fitted parameters and their estimated standard errors (if possible to estimate).

```python
pseudo_chisqr: float
```
- The pseudo chi-squared fit value (eq. 14 in Boukamp, 1995).

```python
minimizer_result: MinimizerResult
```
- The results of the fit as provided by the lmfit.minimize function.

```python
frequency: ndarray
```
- The frequencies used to perform the fit.

```python
impedance: ndarray
```
- The impedance produced by the fitted circuit at each of the fitted frequencies.

```python
real_residual: ndarray
```
- The residuals for the real parts (eq. 15 in Schönleber et al., 2014).

```python
imaginary_residual: ndarray
```
- The residuals for the imaginary parts (eq. 16 in Schönleber et al., 2014).

```python
method: str
```
- The iterative method used during the fitting process.

```python
weight: str
```
- The weight function used during the fitting process.


_Functions and methods_

### **pyimpspec.FittingResult.get_bode_data**

Get the data necessary to plot this FittingResult as a Bode plot: the base-10 logarithms of the frequencies, the base-10 logarithms of the absolute magnitudes of the impedances, and the negative phase angles/shifts of the impedances in degrees.

```python
def get_bode_data(self, num_per_decade: int = -1) -> Tuple[ndarray, ndarray, ndarray]:
```

_Parameters_

```python
num_per_decade: int = -1
```
- The number of points per decade.
A positive value results in data points being calculated using the fitted circuit within the original frequency range.
Otherwise, only the original frequencies are used.

_Returns_
```python
Tuple[ndarray, ndarray, ndarray]
```

### **pyimpspec.FittingResult.get_frequency**


```python
def get_frequency(self, num_per_decade: int = -1) -> ndarray:
```

_Parameters_

```python
num_per_decade: int = -1
```


_Returns_
```python
ndarray
```

### **pyimpspec.FittingResult.get_impedance**


```python
def get_impedance(self, num_per_decade: int = -1) -> ndarray:
```

_Parameters_

```python
num_per_decade: int = -1
```


_Returns_
```python
ndarray
```

### **pyimpspec.FittingResult.get_nyquist_data**

Get the data necessary to plot this FittingResult as a Nyquist plot: the real and the negative imaginary parts of the impedances.

```python
def get_nyquist_data(self, num_per_decade: int = -1) -> Tuple[ndarray, ndarray]:
```

_Parameters_

```python
num_per_decade: int = -1
```
- The number of points per decade.
A positive value results in data points being calculated using the fitted circuit within the original frequency range.
Otherwise, only the original frequencies are used.

_Returns_
```python
Tuple[ndarray, ndarray]
```

### **pyimpspec.FittingResult.get_residual_data**

Get the data necessary to plot the relative residuals for this FittingResult: the base-10 logarithms of the frequencies, the relative residuals for the real parts of the impedances in percents, and the relative residuals for the imaginary parts of the impedances in percents.

```python
def get_residual_data(self) -> Tuple[ndarray, ndarray, ndarray]:
```

_Returns_
```python
Tuple[ndarray, ndarray, ndarray]
```

### **pyimpspec.FittingResult.to_dataframe**


```python
def to_dataframe(self) -> DataFrame:
```

_Returns_
```python
DataFrame
```
