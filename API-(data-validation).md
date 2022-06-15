## **pyimpspec.KramersKronigResult**

An object representing the results of a linear Kramers-Kronig test applied to a data set.

```python
class KramersKronigResult(object):
	circuit: Circuit
	num_RC: int
	mu: float
	pseudo_chisqr: float
	frequency: ndarray
	impedance: ndarray
	real_residual: ndarray
	imaginary_residual: ndarray
```

_Constructor parameters_

```python
circuit: Circuit
```
- The fitted circuit.

```python
num_RC: int
```
- The final number of parallel RC circuits in the fitted model (Boukamp, 1995).

```python
mu: float
```
- The mu-value of the final fit (eq. 21 in Schönleber et al., 2014).

```python
pseudo_chisqr: float
```
- The pseudo chi-squared fit value (eq. 14 in Boukamp, 1995).

```python
frequency: ndarray
```
- The frequencies used to perform the test.

```python
impedance: ndarray
```
- The impedance produced by the fitted circuit at each of the tested frequencies.

```python
real_residual: ndarray
```
- The residuals for the real parts (eq. 15 in Schönleber et al., 2014).

```python
imaginary_residual: ndarray
```
- The residuals for the imaginary parts (eq. 16 in Schönleber et al., 2014).


_Functions and methods_

### **pyimpspec.KramersKronigResult.get_bode_data**

Get the data necessary to plot this KramersKronigResult as a Bode plot: the base-10 logarithms of the frequencies, the base-10 logarithms of the absolute magnitudes of the impedances, and the negative phase angles/shifts of the impedances in degrees.

```python
def get_bode_data(self, num_per_decade: int = -1) -> Tuple[ndarray, ndarray, ndarray]:
```

_Parameters_

```python
num_per_decade: int = -1
```


_Returns_
```python
Tuple[ndarray, ndarray, ndarray]
```

### **pyimpspec.KramersKronigResult.get_frequency**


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

### **pyimpspec.KramersKronigResult.get_impedance**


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

### **pyimpspec.KramersKronigResult.get_nyquist_data**

Get the data necessary to plot this KramersKronigResult as a Nyquist plot: the real and the negative imaginary parts of the impedances.

```python
def get_nyquist_data(self, num_per_decade: int = -1) -> Tuple[ndarray, ndarray]:
```

_Parameters_

```python
num_per_decade: int = -1
```


_Returns_
```python
Tuple[ndarray, ndarray]
```

### **pyimpspec.KramersKronigResult.get_residual_data**

Get the data necessary to plot the relative residuals for this KramersKronigResult: the base-10 logarithms of the frequencies, the relative residuals for the real parts of the impedances in percents, and the relative residuals for the imaginary parts of the impedances in percents.

```python
def get_residual_data(self) -> Tuple[ndarray, ndarray, ndarray]:
```

_Returns_
```python
Tuple[ndarray, ndarray, ndarray]
```
