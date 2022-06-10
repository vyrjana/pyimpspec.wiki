# pyimpspec API

Check the documentation for the `Element` and `Connection` classes for information about the methods available to classes such as `Capacitor` and `Series`, respectively.

**Table of Contents**

- [pyimpspec](#pyimpspec)
	- [Capacitor](#pyimpspec-capacitor)
	- [Circuit](#pyimpspec-circuit)
		- [get_element](#pyimpspec-circuit-get_element)
		- [get_elements](#pyimpspec-circuit-get_elements)
		- [get_label](#pyimpspec-circuit-get_label)
		- [get_parameters](#pyimpspec-circuit-get_parameters)
		- [impedance](#pyimpspec-circuit-impedance)
		- [impedances](#pyimpspec-circuit-impedances)
		- [set_label](#pyimpspec-circuit-set_label)
		- [set_parameters](#pyimpspec-circuit-set_parameters)
		- [to_circuitikz](#pyimpspec-circuit-to_circuitikz)
		- [to_latex](#pyimpspec-circuit-to_latex)
		- [to_stack](#pyimpspec-circuit-to_stack)
		- [to_string](#pyimpspec-circuit-to_string)
		- [to_sympy](#pyimpspec-circuit-to_sympy)
	- [Connection](#pyimpspec-connection)
		- [contains](#pyimpspec-connection-contains)
		- [get_element](#pyimpspec-connection-get_element)
		- [get_elements](#pyimpspec-connection-get_elements)
		- [get_label](#pyimpspec-connection-get_label)
		- [get_parameters](#pyimpspec-connection-get_parameters)
		- [impedance](#pyimpspec-connection-impedance)
		- [impedances](#pyimpspec-connection-impedances)
		- [set_parameters](#pyimpspec-connection-set_parameters)
		- [to_latex](#pyimpspec-connection-to_latex)
		- [to_stack](#pyimpspec-connection-to_stack)
		- [to_string](#pyimpspec-connection-to_string)
		- [to_sympy](#pyimpspec-connection-to_sympy)
	- [ConstantPhaseElement](#pyimpspec-constantphaseelement)
	- [DataSet](#pyimpspec-dataset)
		- [average](#pyimpspec-dataset-average)
		- [copy](#pyimpspec-dataset-copy)
		- [from_dict](#pyimpspec-dataset-from_dict)
		- [get_bode_data](#pyimpspec-dataset-get_bode_data)
		- [get_frequency](#pyimpspec-dataset-get_frequency)
		- [get_imaginary](#pyimpspec-dataset-get_imaginary)
		- [get_impedance](#pyimpspec-dataset-get_impedance)
		- [get_label](#pyimpspec-dataset-get_label)
		- [get_magnitude](#pyimpspec-dataset-get_magnitude)
		- [get_mask](#pyimpspec-dataset-get_mask)
		- [get_num_points](#pyimpspec-dataset-get_num_points)
		- [get_nyquist_data](#pyimpspec-dataset-get_nyquist_data)
		- [get_path](#pyimpspec-dataset-get_path)
		- [get_phase](#pyimpspec-dataset-get_phase)
		- [get_real](#pyimpspec-dataset-get_real)
		- [set_label](#pyimpspec-dataset-set_label)
		- [set_mask](#pyimpspec-dataset-set_mask)
		- [set_path](#pyimpspec-dataset-set_path)
		- [subtract_impedance](#pyimpspec-dataset-subtract_impedance)
		- [to_dataframe](#pyimpspec-dataset-to_dataframe)
		- [to_dict](#pyimpspec-dataset-to_dict)
	- [DeLevieFiniteLength](#pyimpspec-deleviefinitelength)
	- [Element](#pyimpspec-element)
		- [get_default_fixed](#pyimpspec-element-get_default_fixed)
		- [get_default_label](#pyimpspec-element-get_default_label)
		- [get_default_lower_limits](#pyimpspec-element-get_default_lower_limits)
		- [get_default_upper_limits](#pyimpspec-element-get_default_upper_limits)
		- [get_defaults](#pyimpspec-element-get_defaults)
		- [get_description](#pyimpspec-element-get_description)
		- [get_extended_description](#pyimpspec-element-get_extended_description)
		- [get_identifier](#pyimpspec-element-get_identifier)
		- [get_label](#pyimpspec-element-get_label)
		- [get_lower_limit](#pyimpspec-element-get_lower_limit)
		- [get_parameters](#pyimpspec-element-get_parameters)
		- [get_symbol](#pyimpspec-element-get_symbol)
		- [get_upper_limit](#pyimpspec-element-get_upper_limit)
		- [impedance](#pyimpspec-element-impedance)
		- [impedances](#pyimpspec-element-impedances)
		- [is_fixed](#pyimpspec-element-is_fixed)
		- [reset_parameters](#pyimpspec-element-reset_parameters)
		- [set_fixed](#pyimpspec-element-set_fixed)
		- [set_label](#pyimpspec-element-set_label)
		- [set_lower_limit](#pyimpspec-element-set_lower_limit)
		- [set_parameters](#pyimpspec-element-set_parameters)
		- [set_upper_limit](#pyimpspec-element-set_upper_limit)
		- [to_latex](#pyimpspec-element-to_latex)
		- [to_string](#pyimpspec-element-to_string)
		- [to_sympy](#pyimpspec-element-to_sympy)
	- [FittedParameter](#pyimpspec-fittedparameter)
		- [from_dict](#pyimpspec-fittedparameter-from_dict)
		- [to_dict](#pyimpspec-fittedparameter-to_dict)
	- [FittingError](#pyimpspec-fittingerror)
	- [FittingResult](#pyimpspec-fittingresult)
		- [get_bode_data](#pyimpspec-fittingresult-get_bode_data)
		- [get_frequency](#pyimpspec-fittingresult-get_frequency)
		- [get_impedance](#pyimpspec-fittingresult-get_impedance)
		- [get_nyquist_data](#pyimpspec-fittingresult-get_nyquist_data)
		- [get_residual_data](#pyimpspec-fittingresult-get_residual_data)
		- [to_dataframe](#pyimpspec-fittingresult-to_dataframe)
	- [Gerischer](#pyimpspec-gerischer)
	- [HavriliakNegami](#pyimpspec-havriliaknegami)
	- [Inductor](#pyimpspec-inductor)
	- [KramersKronigResult](#pyimpspec-kramerskronigresult)
		- [get_bode_data](#pyimpspec-kramerskronigresult-get_bode_data)
		- [get_frequency](#pyimpspec-kramerskronigresult-get_frequency)
		- [get_impedance](#pyimpspec-kramerskronigresult-get_impedance)
		- [get_nyquist_data](#pyimpspec-kramerskronigresult-get_nyquist_data)
		- [get_residual_data](#pyimpspec-kramerskronigresult-get_residual_data)
	- [Parallel](#pyimpspec-parallel)
	- [ParsingError](#pyimpspec-parsingerror)
	- [Resistor](#pyimpspec-resistor)
	- [Series](#pyimpspec-series)
	- [UnexpectedCharacter](#pyimpspec-unexpectedcharacter)
	- [Warburg](#pyimpspec-warburg)
	- [WarburgOpen](#pyimpspec-warburgopen)
	- [WarburgShort](#pyimpspec-warburgshort)
	- [fit_circuit_to_data](#pyimpspec-fit_circuit_to_data)
	- [get_elements](#pyimpspec-get_elements)
	- [parse_data](#pyimpspec-parse_data)
	- [perform_exploratory_tests](#pyimpspec-perform_exploratory_tests)
	- [perform_test](#pyimpspec-perform_test)
	- [score_test_results](#pyimpspec-score_test_results)
	- [simulate_spectrum](#pyimpspec-simulate_spectrum)
	- [string_to_circuit](#pyimpspec-string_to_circuit)
- [pyimpspec.plot.mpl](#pyimpspec-plot-mpl)
	- [plot_bode](#pyimpspec-plot-mpl-plot_bode)
	- [plot_circuit](#pyimpspec-plot-mpl-plot_circuit)
	- [plot_data](#pyimpspec-plot-mpl-plot_data)
	- [plot_exploratory_tests](#pyimpspec-plot-mpl-plot_exploratory_tests)
	- [plot_fit](#pyimpspec-plot-mpl-plot_fit)
	- [plot_mu_xps](#pyimpspec-plot-mpl-plot_mu_xps)
	- [plot_nyquist](#pyimpspec-plot-mpl-plot_nyquist)
	- [plot_residual](#pyimpspec-plot-mpl-plot_residual)



# **pyimpspec**

## **pyimpspec.Capacitor**

Capacitor

    Symbol: C

    Z = 1/(j*2*pi*f*C)

    Variables
    ---------
    C: float = 1E-6 (F)

```python
class Capacitor(Element):
	kwargs
```

_Constructor parameters_

```python
kwargs
```





## **pyimpspec.Circuit**

A class that represents an equivalent circuit.

```python
class Circuit(object):
	elements: Series
	label: str = ""
```

_Constructor parameters_

```python
elements: Series
```
- The elements of the circuit wrapped in a Series connection.

```python
label: str = ""
```
- The label assigned to the circuit.


_Functions and methods_

### **pyimpspec.Circuit.get_element**

Get the circuit element with a given integer identifier.

```python
def get_element(self, ident: int) -> Optional[Element]:
```

_Parameters_

```python
ident: int
```
- The integer identifier corresponding to an element in the circuit.

_Returns_
```python
Optional[Element]
```

### **pyimpspec.Circuit.get_elements**

Get the elements in this circuit.

```python
def get_elements(self, flattened: bool = True) -> List[Union[Element, Connection]]:
```

_Parameters_

```python
flattened: bool = True
```
- Whether or not the elements should be returned as a list of only elements or as a list of elements and connections.

_Returns_
```python
List[Union[Element, Connection]]
```

### **pyimpspec.Circuit.get_label**

Get the label assigned to this circuit.

```python
def get_label(self) -> str:
```

_Returns_
```python
str
```

### **pyimpspec.Circuit.get_parameters**

Get a mapping of each circuit element's integer identifier to an OrderedDict representing that element's parameters.

```python
def get_parameters(self) -> Dict[int, OrderedDict[str, float]]:
```

_Returns_
```python
Dict[int, OrderedDict[str, float]]
```

### **pyimpspec.Circuit.impedance**

Calculate the impedance of this circuit at a single frequency.

```python
def impedance(self, f: float) -> complex:
```

_Parameters_

```python
f: float
```
- The frequency in hertz.

_Returns_
```python
complex
```

### **pyimpspec.Circuit.impedances**

Calculate the impedance of this circuit at multiple frequencies.

```python
def impedances(self, f: Union[list, ndarray]) -> ndarray:
```

_Parameters_

```python
f: Union[list, ndarray]
```


_Returns_
```python
ndarray
```

### **pyimpspec.Circuit.set_label**

Set the label assigned to this circuit.

```python
def set_label(self, label: str):
```

_Parameters_

```python
label: str
```
- The new label.

### **pyimpspec.Circuit.set_parameters**

Assign new parameters to the circuit elements.

```python
def set_parameters(self, parameters: Dict[int, Dict[str, float]]):
```

_Parameters_

```python
parameters: Dict[int, Dict[str, float]]
```
- A mapping of circuit element integer identifiers to an OrderedDict mapping the parameter symbol to the new value.

### **pyimpspec.Circuit.to_circuitikz**

Get the LaTeX source needed to draw a circuit diagram for this circuit using the circuitikz package.

```python
def to_circuitikz(self, node_width: float = 3.0, node_height: float = 1.5, working_label: str = "WE+WS", counter_label: str = "CE+RE", hide_labels: bool = False) -> str:
```

_Parameters_

```python
node_width: float = 3.0
```
- The width of each node.

```python
node_height: float = 1.5
```
- The height of each node.

```python
working_label: str = "WE+WS"
```
- The label assigned to the terminal representing the working and working sense electrodes.

```python
counter_label: str = "CE+RE"
```
- The label assigned to the terminal representing the counter and reference electrodes.

```python
hide_labels: bool = False
```
- Whether or not to hide element and terminal labels.

_Returns_
```python
str
```

### **pyimpspec.Circuit.to_latex**

Get the LaTeX math expression corresponding to this circuit's impedance.

```python
def to_latex(self) -> str:
```

_Returns_
```python
str
```

### **pyimpspec.Circuit.to_stack**


```python
def to_stack(self) -> List[Tuple[str, Union[Element, Connection]]]:
```

_Returns_
```python
List[Tuple[str, Union[Element, Connection]]]
```

### **pyimpspec.Circuit.to_string**

Generate the circuit description code (CDC) that represents this circuit.

```python
def to_string(self, decimals: int = -1) -> str:
```

_Parameters_

```python
decimals: int = -1
```
- The number of decimals to include for the current element parameter values and limits.
-1 means that the CDC is generated using the basic syntax, which omits element labels, parameter values, and parameter limits.

_Returns_
```python
str
```

### **pyimpspec.Circuit.to_sympy**

Get the SymPy expression corresponding to this circuit's impedance.

```python
def to_sympy(self, substitute: bool = False) -> Expr:
```

_Parameters_

```python
substitute: bool = False
```
- Whether or not the variables should be substituted with the current values.

_Returns_
```python
Expr
```




## **pyimpspec.Connection**

```python
class Connection(object):
	elements: List[Union[Element, Connection]]
```

_Constructor parameters_

```python
elements: List[Union[Element, Connection]]
```



_Functions and methods_

### **pyimpspec.Connection.contains**

Check if this connection contains a specific Element or Connection instance.

```python
def contains(self, element: Union[Element, Connection], top_level: bool = False) -> bool:
```

_Parameters_

```python
element: Union[Element, Connection]
```
- The Element or Connection instance to check for.

```python
top_level: bool = False
```
- Whether to only check in the current Connection instance instead of also checking in any nested Connection instances.

_Returns_
```python
bool
```

### **pyimpspec.Connection.get_element**

Get a specific element based on its unique identifier.

```python
def get_element(self, ident: int) -> Optional[Element]:
```

_Parameters_

```python
ident: int
```
- The integer identifier that should be unique in the context of the circuit.

_Returns_
```python
Optional[Element]
```

### **pyimpspec.Connection.get_elements**

Get a list of elements and connections nested inside this connection.

```python
def get_elements(self, flattened: bool = True) -> List[Union[Element, Connection]]:
```

_Parameters_

```python
flattened: bool = True
```
- Whether the returned list should only contain elements or a combination of elements and connections.

_Returns_
```python
List[Union[Element, Connection]]
```

### **pyimpspec.Connection.get_label**


```python
def get_label(self) -> str:
```

_Returns_
```python
str
```

### **pyimpspec.Connection.get_parameters**

Get the current element parameters of all elements nested inside this connection.
The outer key is the unique identifier assigned to an element.
The inner key is the symbol corresponding to an element parameter.

```python
def get_parameters(self) -> Dict[int, OrderedDict[str, float]]:
```

_Returns_
```python
Dict[int, OrderedDict[str, float]]
```

### **pyimpspec.Connection.impedance**

Calculates the impedance of the connection at a single frequency.

```python
def impedance(self, f: float) -> complex:
```

_Parameters_

```python
f: float
```
- Frequency in Hz

_Returns_
```python
complex
```

### **pyimpspec.Connection.impedances**

Calculates the impedance of the element at multiple frequencies.

```python
def impedances(self, freq: Union[list, ndarray]) -> ndarray:
```

_Parameters_

```python
freq: Union[list, ndarray]
```
- Frequencies in Hz

_Returns_
```python
ndarray
```

### **pyimpspec.Connection.set_parameters**

Set new element parameters to some/all elements nested inside this connection.

```python
def set_parameters(self, parameters: Dict[int, Dict[str, float]]):
```

_Parameters_

```python
parameters: Dict[int, Dict[str, float]]
```
- The outer key is the unique identifier assigned to an element.
The inner key is the symbol corresponding to an element parameter.

### **pyimpspec.Connection.to_latex**


```python
def to_latex(self) -> str:
```

_Returns_
```python
str
```

### **pyimpspec.Connection.to_stack**


```python
def to_stack(self, stack: List[Tuple[str, Union[Element, Connection]]]):
```

_Parameters_

```python
stack: List[Tuple[str, Union[Element, Connection]]]
```


### **pyimpspec.Connection.to_string**


```python
def to_string(self, decimals: int = -1) -> str:
```

_Parameters_

```python
decimals: int = -1
```


_Returns_
```python
str
```

### **pyimpspec.Connection.to_sympy**


```python
def to_sympy(self, substitute: bool = False) -> Expr:
```

_Parameters_

```python
substitute: bool = False
```


_Returns_
```python
Expr
```




## **pyimpspec.ConstantPhaseElement**

Constant phase element.

    Symbol: Q

    Z = 1/(Y*(j*2*pi*f)^n)

    Variables
    ---------
    Y: float = 1E-6 (F*s^(n-1))
    n: float = 0.95

```python
class ConstantPhaseElement(Element):
	kwargs
```

_Constructor parameters_

```python
kwargs
```





## **pyimpspec.DataSet**

A class that represents an impedance spectrum.
The data points can be masked, which results in those data points being omitted from any analyses and visualization.

```python
class DataSet(object):
	frequency: ndarray
	impedance: ndarray
	mask: Dict[int, bool] = {}
	path: str = ""
	label: str = ""
	uuid: str = ""
```

_Constructor parameters_

```python
frequency: ndarray
```
- A 1-dimensional array of frequencies in hertz.

```python
impedance: ndarray
```
- A 1-dimensional array of complex impedances in ohms.

```python
mask: Dict[int, bool] = {}
```
- A mapping of integer indices to boolean values where a value of True means that the data point is to be omitted.

```python
path: str = ""
```
- The path to the file that has been parsed to generate this DataSet instance.

```python
label: str = ""
```
- The label assigned to this DataSet instance.

```python
uuid: str = ""
```
- The universivally unique identifier assigned to this DataSet instance.
If empty, then one will be automatically assigned.


_Functions and methods_

### **pyimpspec.DataSet.average**

Create a DataSet by averaging the impedances of multiple DataSet instances.

```python
def average(data_sets: List[DataSet], label: str = "Average") -> DataSet:
```

_Parameters_

```python
data_sets: List[DataSet]
```
- The DataSet instances to average.

```python
label: str = "Average"
```
- The label that the new DataSet should have.

_Returns_
```python
DataSet
```

### **pyimpspec.DataSet.copy**

Create a copy of an existing DataSet.

```python
def copy(data: DataSet, label: Optional[str] = None) -> DataSet:
```

_Parameters_

```python
data: DataSet
```
- The existing DataSet to make a copy of.

```python
label: Optional[str] = None
```
- The label that the copy should have.

_Returns_
```python
DataSet
```

### **pyimpspec.DataSet.from_dict**

Create a DataSet from a dictionary.

```python
def from_dict(dictionary: dict) -> DataSet:
```

_Parameters_

```python
dictionary: dict
```
- A dictionary containing at least the frequencies, and the real and the imaginary parts of the impedances.

_Returns_
```python
DataSet
```

### **pyimpspec.DataSet.get_bode_data**

Get the data necessary to plot this DataSet as a Bode plot: the base-10 logarithms of the frequencies, the base-10 logarithms of the absolute magnitudes of the impedances, and the negative phase angles/shifts of the impedances in degrees.

```python
def get_bode_data(self, masked: Optional[bool] = False) -> Tuple[ndarray, ndarray, ndarray]:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
Tuple[ndarray, ndarray, ndarray]
```

### **pyimpspec.DataSet.get_frequency**

Get the frequencies in this DataSet.

```python
def get_frequency(self, masked: Optional[bool] = False) -> ndarray:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all frequencies are returned.
True means that only frequencies that are to be omitted are returned.
False means that only frequencies that are to be included are returned.

_Returns_
```python
ndarray
```

### **pyimpspec.DataSet.get_imaginary**

Get the imaginary parts of the impedances in this DataSet.

```python
def get_imaginary(self, masked: Optional[bool] = False) -> ndarray:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
ndarray
```

### **pyimpspec.DataSet.get_impedance**

Get the complex impedances in this DataSet.

```python
def get_impedance(self, masked: Optional[bool] = False) -> ndarray:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
ndarray
```

### **pyimpspec.DataSet.get_label**

Get the label assigned to this DataSet.

```python
def get_label(self) -> str:
```

_Returns_
```python
str
```

### **pyimpspec.DataSet.get_magnitude**

Get the absolute magnitudes of the impedances in this DataSet.

```python
def get_magnitude(self, masked: Optional[bool] = False) -> ndarray:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
ndarray
```

### **pyimpspec.DataSet.get_mask**

Get the mask for this DataSet.
The keys are zero-based indices and the values are booleans.
True means that the data point is to be omitted and False means that the data point is to be included.

```python
def get_mask(self) -> Dict[int, bool]:
```

_Returns_
```python
Dict[int, bool]
```

### **pyimpspec.DataSet.get_num_points**

Get the number of data points in this DataSet

```python
def get_num_points(self, masked: Optional[bool] = False) -> int:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
int
```

### **pyimpspec.DataSet.get_nyquist_data**

Get the data necessary to plot this DataSet as a Nyquist plot: the real and the negative imaginary parts of the impedances.

```python
def get_nyquist_data(self, masked: Optional[bool] = False) -> Tuple[ndarray, ndarray]:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
Tuple[ndarray, ndarray]
```

### **pyimpspec.DataSet.get_path**

Get the path to the file that was parsed to generate this DataSet.

```python
def get_path(self) -> str:
```

_Returns_
```python
str
```

### **pyimpspec.DataSet.get_phase**

Get the phase angles/shifts of the impedances in this DataSet in degrees.

```python
def get_phase(self, masked: Optional[bool] = False) -> ndarray:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
ndarray
```

### **pyimpspec.DataSet.get_real**

Get the real parts of the impedances in this DataSet.

```python
def get_real(self, masked: Optional[bool] = False) -> ndarray:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

_Returns_
```python
ndarray
```

### **pyimpspec.DataSet.set_label**

Set the label assigned to this DataSet.

```python
def set_label(self, label: str):
```

_Parameters_

```python
label: str
```
- The new label.

### **pyimpspec.DataSet.set_mask**

Set the mask for this DataSet.

```python
def set_mask(self, mask: Dict[int, bool]):
```

_Parameters_

```python
mask: Dict[int, bool]
```
- The new mask.
The keys must be zero-based indices and the values must be boolean values.
True means that the data point is to be omitted and False means that the data point is to be included.

### **pyimpspec.DataSet.set_path**

Set the path to the file that was parsed to generate this DataSet.

```python
def set_path(self, path: str):
```

_Parameters_

```python
path: str
```
- The path.

### **pyimpspec.DataSet.subtract_impedance**

Subtract either the same complex value from all data points or a unique complex value for each data point in this DataSet.

```python
def subtract_impedance(self, Z: Union[complex, List[complex], ndarray]):
```

_Parameters_

```python
Z: Union[complex, List[complex], ndarray]
```
- The complex value(s) to subtract from this DataSet's impedances.

### **pyimpspec.DataSet.to_dataframe**

Create a pandas.DataFrame instance from this DataSet.

```python
def to_dataframe(self, masked: Optional[bool] = False, frequency_label: str = "f (Hz)", real_label: Optional[str] = "Zre (ohm)", imaginary_label: Optional[str] = "Zim (ohm)", magnitude_label: Optional[str] = "|Z| (ohm)", phase_label: Optional[str] = "phase angle (deg.)", negative_imaginary: bool = False, negative_phase: bool = False) -> DataFrame:
```

_Parameters_

```python
masked: Optional[bool] = False
```
- None means that all impedances are returned.
True means that only impedances that are to be omitted are returned.
False means that only impedances that are to be included are returned.

```python
frequency_label: str = "f (Hz)"
```
- The label assigned to the frequency data.

```python
real_label: Optional[str] = "Zre (ohm)"
```
- The label assigned to the real part of the impedance data.

```python
imaginary_label: Optional[str] = "Zim (ohm)"
```
- The label assigned to the imaginary part of the impedance data.

```python
magnitude_label: Optional[str] = "|Z| (ohm)"
```
- The label assigned to the magnitude of the impedance data.

```python
phase_label: Optional[str] = "phase angle (deg.)"
```
- The label assigned to the phase of the imedance data.

```python
negative_imaginary: bool = False
```
- Whether or not the sign of the imaginary part of the impedance data should be inverted.

```python
negative_phase: bool = False
```
- Whether or not the sign of the phase of the impedance data should be inverted.

_Returns_
```python
DataFrame
```

### **pyimpspec.DataSet.to_dict**

Get a dictionary that represents this DataSet, can be used to serialize the DataSet (e.g. as a JSON file), and then used to recreate this DataSet.

```python
def to_dict(self) -> dict:
```

_Returns_
```python
dict
```




## **pyimpspec.DeLevieFiniteLength**

de Levie pore (finite length)

    Symbol: Ls

    Z = (Ri*Rr)^(1/2)*coth(d*(Ri/Rr)^(1/2)*(1+Y*(2*pi*f*j)^n)^(1/2))/(1+Y*(2*pi*f*j)^n)^(1/2)

    Variables
    ---------
    Ri: float = 10.0 (ohm/cm)
    Rr: float = 1.0 (ohm*cm)
    Y: float = 0.01 (F*s^(n-1)/cm)
    n: float = 0.8
    d: float = 0.2 (cm)

```python
class DeLevieFiniteLength(Element):
	kwargs
```

_Constructor parameters_

```python
kwargs
```





## **pyimpspec.Element**

```python
class Element(object):
	keys: List[str]
```

_Constructor parameters_

```python
keys: List[str]
```



_Functions and methods_

### **pyimpspec.Element.get_default_fixed**

Get whether or not the element's parameters are fixed by default.

```python
def get_default_fixed() -> Dict[str, bool]:
```

_Returns_
```python
Dict[str, bool]
```

### **pyimpspec.Element.get_default_label**

Get the default label for this element.

```python
def get_default_label(self) -> str:
```

_Returns_
```python
str
```

### **pyimpspec.Element.get_default_lower_limits**

Get the default lower limits for the element's parameters.

```python
def get_default_lower_limits() -> Dict[str, float]:
```

_Returns_
```python
Dict[str, float]
```

### **pyimpspec.Element.get_default_upper_limits**

Get the default upper limits for the element's parameters.

```python
def get_default_upper_limits() -> Dict[str, float]:
```

_Returns_
```python
Dict[str, float]
```

### **pyimpspec.Element.get_defaults**

Get the default values for the element's parameters.

```python
def get_defaults() -> Dict[str, float]:
```

_Returns_
```python
Dict[str, float]
```

### **pyimpspec.Element.get_description**

Get a brief description of the element and its symbol.

```python
def get_description() -> str:
```

_Returns_
```python
str
```

### **pyimpspec.Element.get_extended_description**


```python
def get_extended_description() -> str:
```

_Returns_
```python
str
```

### **pyimpspec.Element.get_identifier**

Get the internal identifier that is unique in the context of a circuit.
Used internally when generating unique names for parameters when fitting a circuit to a
data set.

```python
def get_identifier(self) -> int:
```

_Returns_
```python
int
```

### **pyimpspec.Element.get_label**

Get the label assigned to a specific instance of the element.

```python
def get_label(self) -> str:
```

_Returns_
```python
str
```

### **pyimpspec.Element.get_lower_limit**

Get the lower limit for the value of an element parameter when fitting a circuit to a data
set.
The absence of a limit is represented by -numpy.inf.

```python
def get_lower_limit(self, key: str) -> float:
```

_Parameters_

```python
key: str
```
- A key corresponding to an element parameter.

_Returns_
```python
float
```

### **pyimpspec.Element.get_parameters**

Get the current parameters of the element.

```python
def get_parameters(self) -> OrderedDict[str, float]:
```

_Returns_
```python
OrderedDict[str, float]
```

### **pyimpspec.Element.get_symbol**

Get the symbol representing the element.

```python
def get_symbol() -> str:
```

_Returns_
```python
str
```

### **pyimpspec.Element.get_upper_limit**

Get the upper limit for the value of an element parameter when fitting a circuit to a data
set.
The absence of a limit is represented by numpy.inf.

```python
def get_upper_limit(self, key: str) -> float:
```

_Parameters_

```python
key: str
```
- A key corresponding to an element parameter.

_Returns_
```python
float
```

### **pyimpspec.Element.impedance**

Calculates the complex impedance of the element at a specific frequency.

```python
def impedance(self, f: float) -> complex:
```

_Parameters_

```python
f: float
```
- Frequency in hertz.

_Returns_
```python
complex
```

### **pyimpspec.Element.impedances**

Calculates the complex impedance of the element at specific frequencies.

```python
def impedances(self, freq: Union[list, ndarray]) -> ndarray:
```

_Parameters_

```python
freq: Union[list, ndarray]
```
- Frequencies in hertz.

_Returns_
```python
ndarray
```

### **pyimpspec.Element.is_fixed**

Check if an element parameter should have a fixed value when fitting a circuit to a data
set.
True if fixed and False if not fixed.

```python
def is_fixed(self, key: str) -> bool:
```

_Parameters_

```python
key: str
```
- A key corresponding to an element parameter.

_Returns_
```python
bool
```

### **pyimpspec.Element.reset_parameters**

Resets the value, lower limit, upper limit, and fixed state of one or more parameters.

```python
def reset_parameters(self, keys: List[str]):
```

_Parameters_

```python
keys: List[str]
```
- Names of the parameters to reset.

### **pyimpspec.Element.set_fixed**

Set whether or not an element parameter should have a fixed value when fitting a circuit
to a data set.

```python
def set_fixed(self, key: str, value: bool):
```

_Parameters_

```python
key: str
```
- A key corresponding to an element parameter.

```python
value: bool
```
- True if the value should be fixed.

### **pyimpspec.Element.set_label**

Set the label assigned to a specific instance of the element.

```python
def set_label(self, label: str):
```

_Parameters_

```python
label: str
```
- The new label.

### **pyimpspec.Element.set_lower_limit**

Set the upper limit for the value of an element parameter when fitting a circuit to a data
set.

```python
def set_lower_limit(self, key: str, value: float):
```

_Parameters_

```python
key: str
```
- A key corresponding to an element parameter.

```python
value: float
```
- The new limit for the element parameter. The limit can be removed by setting the limit
to be -numpy.inf.

### **pyimpspec.Element.set_parameters**

Set new values for the parameters of the element.

```python
def set_parameters(self, parameters: Dict[str, float]):
```

_Parameters_

```python
parameters: Dict[str, float]
```


### **pyimpspec.Element.set_upper_limit**

Set the upper limit for the value of an element parameter when fitting a circuit to a data
set.

```python
def set_upper_limit(self, key: str, value: float):
```

_Parameters_

```python
key: str
```
- A key corresponding to an element parameter.

```python
value: float
```
- The new limit for the element parameter. The limit can be removed by setting the limit
to be numpy.inf.

### **pyimpspec.Element.to_latex**


```python
def to_latex(self) -> str:
```

_Returns_
```python
str
```

### **pyimpspec.Element.to_string**

Generates a string representation of the element.

```python
def to_string(self, decimals: int = -1) -> str:
```

_Parameters_

```python
decimals: int = -1
```
- The number of decimals used when formatting the current value and the limits for the
element's parameters. -1 corresponds to no values being included in the output.

_Returns_
```python
str
```

### **pyimpspec.Element.to_sympy**


```python
def to_sympy(self, substitute: bool = False) -> Expr:
```

_Parameters_

```python
substitute: bool = False
```


_Returns_
```python
Expr
```




## **pyimpspec.FittedParameter**

An object representing a fitted parameter.

```python
class FittedParameter(object):
	value: float
	stderr: Optional[float] = None
	fixed: bool = False
```

_Constructor parameters_

```python
value: float
```
- The fitted value.

```python
stderr: Optional[float] = None
```
- The estimated standard error of the fitted value.

```python
fixed: bool = False
```
- Whether or not this parameter had a fixed value during the circuit fitting.


_Functions and methods_

### **pyimpspec.FittedParameter.from_dict**


```python
def from_dict(dictionary: dict) -> FittedParameter:
```

_Parameters_

```python
dictionary: dict
```


_Returns_
```python
FittedParameter
```

### **pyimpspec.FittedParameter.to_dict**


```python
def to_dict(self) -> dict:
```

_Returns_
```python
dict
```




## **pyimpspec.FittingError**

```python
class FittingError(Exception):
	args
	kwargs
```

_Constructor parameters_

```python
args
```


```python
kwargs
```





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




## **pyimpspec.Gerischer**

Gerischer

    Symbol: G

    Z = 1/(Y*(k+j*2*pi*f)^n)

    Variables
    ---------
    Y: float = 1.0 (S*s^n)
    k: float = 1.0 (s^-1)
    n: float = 0.5

```python
class Gerischer(Element):
	kwargs
```

_Constructor parameters_

```python
kwargs
```





## **pyimpspec.HavriliakNegami**

Havriliak-Negami relaxation

    Symbol: H

    Z = (((1+(j*2*pi*f*t)^a)^b)/(j*2*pi*f*dC))

    Variables
    ---------
    dC: float = 1E-6 (F)
    t: float = 1.0 (s)
    a: float = 0.9
    b: float = 0.9

```python
class HavriliakNegami(Element):
	kwargs
```

_Constructor parameters_

```python
kwargs
```





## **pyimpspec.Inductor**

Inductor
    
    Symbol: L

    Z = j*2*pi*f*L

    Variables
    ---------
    L: float = 1E-6 (H)

```python
class Inductor(Element):
	kwargs
```

_Constructor parameters_

```python
kwargs
```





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




## **pyimpspec.Parallel**

Elements connected in parallel.

```python
class Parallel(Connection):
	elements: List[Union[Element, Connection]]
```

_Constructor parameters_

```python
elements: List[Union[Element, Connection]]
```
- List of elements (and connections) that are connected in parallel.




## **pyimpspec.ParsingError**

```python
class ParsingError(Exception):
	msg: str
```

_Constructor parameters_

```python
msg: str
```





## **pyimpspec.Resistor**

Resistor

    Symbol: R

    Z = R

    Variables
    ---------
    R: float = 1E+3 (ohm)

```python
class Resistor(Element):
	kwargs
```

_Constructor parameters_

```python
kwargs
```





## **pyimpspec.Series**

Elements connected in series.

```python
class Series(Connection):
	elements: List[Union[Element, Connection]]
```

_Constructor parameters_

```python
elements: List[Union[Element, Connection]]
```
- List of elements (and connections) that are connected in series.




## **pyimpspec.UnexpectedCharacter**

```python
class UnexpectedCharacter(Exception):
	args
	kwargs
```

_Constructor parameters_

```python
args
```


```python
kwargs
```





## **pyimpspec.Warburg**

Warburg (semi-infinite diffusion)

    Symbol: W

    Z = 1/(Y*(2*pi*f*j)^(1/2))

    Variables
    ---------
    Y: float = 1.0 (S*s^(1/2))

```python
class Warburg(Element):
	kwargs
```

_Constructor parameters_

```python
kwargs
```





## **pyimpspec.WarburgOpen**

Warburg, finite space or open (finite length diffusion with reflective boundary)

    Symbol: Wo

    Z = coth((B*j*2*pi*f)^n)/((Y*j*2*pi*f)^n)

    Variables
    ---------
    Y: float = 1.0 (S)
    B: float = 1.0 (s^n)
    n: float = 0.5

```python
class WarburgOpen(Element):
	kwargs
```

_Constructor parameters_

```python
kwargs
```





## **pyimpspec.WarburgShort**

Warburg, finite length or short (finite length diffusion with transmissive boundary)

    Symbol: Ws

    Z = tanh((B*j*2*pi*f)^n)/((Y*j*2*pi*f)^n)

    Variables
    ---------
    Y: float = 1.0 (S)
    B: float = 1.0 (s^n)
    n: float = 0.5

```python
class WarburgShort(Element):
	kwargs
```

_Constructor parameters_

```python
kwargs
```





## **pyimpspec.fit_circuit_to_data**

Fit a circuit to a data set.

```python
def fit_circuit_to_data(circuit: Circuit, data: DataSet, method: str = "auto", weight: str = "auto", max_nfev: int = -1, num_procs: int = -1) -> FittingResult:
```

_Parameters_
```python
circuit: Circuit
```
- The circuit to fit to a data set.

```python
data: DataSet
```
- The data set that the circuit will be fitted to.

```python
method: str = "auto"
```
- The iteration method used during fitting.
See lmfit's documentation for valid method names.
Note that not all methods supported by lmfit are possible in the current implementation (e.g. some methods may require a function that calculates a Jacobian).
The "auto" value results in multiple methods being tested in parallel and the best result being returned based on the chi-squared values.

```python
weight: str = "auto"
```
- The weight function to use when calculating residuals.
Currently supported values: "modulus", "proportional", "unity", "boukamp", and "auto".
The "auto" value results in multiple weights being tested in parallel and the best result being returned based on the chi-squared values.

```python
max_nfev: int = -1
```
- The maximum number of function evaluations when fitting.
A value less than one equals no limit.

```python
num_procs: int = -1
```
- The maximum number of parallel processes to use when method and/or weight is "auto".

_Returns_
```python
FittingResult
```
## **pyimpspec.get_elements**

Returns a mapping of element symbols to the element class.

```python
def get_elements() -> Dict[str, Element]:
```

_Returns_
```python
Dict[str, Element]
```
## **pyimpspec.parse_data**

Parse experimental data and return a list of DataSet instances.
One or more specific sheets can be specified by name when parsing spreadsheets (e.g. .xlsx or .ods) to only return DataSet instances for those sheets.
If no sheets are specified, then all sheets will be processed and the data from successfully parsed sheets will be returned as DataSet instances.

```python
def parse_data(path: str, file_format: Optional[str] = None, kwargs) -> List[DataSet]:
```

_Parameters_
```python
path: str
```
- The path to a file containing experimental data that is to be parsed.

```python
file_format: Optional[str] = None
```
- The file format (or extension) that should be assumed when parsing the data.
If no file format is specified, then the file format will be determined based on the file extension.
If there is no file extension, then attempts will be made to parse the file as if it was one of the supported file formats.

```python
kwargs
```
- Keyword arguments are passed to the parser.

_Returns_
```python
List[DataSet]
```
## **pyimpspec.perform_exploratory_tests**

Performs a batch of linear Kramers-Kronig tests.

```python
def perform_exploratory_tests(data: DataSet, test: str = "complex", num_RCs: List[int] = [], mu_criterion: float = 0.85, add_capacitance: bool = False, add_inductance: bool = False, method: str = "leastsq", max_nfev: int = -1, num_procs: int = -1) -> List[KramersKronigResult]:
```

_Parameters_
```python
data: DataSet
```
- The data set to be tested.

```python
test: str = "complex"
```
- See perform_test for details.

```python
num_RCs: List[int] = []
```
- A list of integers representing the various number of parallel RC circuits to test.
An empty list results in all possible numbers of parallel RC circuits up to the total number of frequencies being tested.

```python
mu_criterion: float = 0.85
```
- See perform_test for details.

```python
add_capacitance: bool = False
```
- See perform_test for details.

```python
add_inductance: bool = False
```
- See perform_test for details.

```python
method: str = "leastsq"
```
- See perform_test for details.

```python
max_nfev: int = -1
```
- See perform_test for details.

```python
num_procs: int = -1
```
- See perform_test for details.

_Returns_
```python
List[KramersKronigResult]
```
## **pyimpspec.perform_test**

Performs a linear Kramers-Kronig test as described by Boukamp (1995).
The results can be used to check the validity of an impedance spectrum before performing equivalent circuit fitting.
If the number of (RC) circuits is less than two, then a suitable number of (RC) circuits is determined using the procedure described by Schönleber et al.(2014) based on a criterion for the calculated mu-value (zero to one).
A mu-value of one represents underfitting and a mu-value of zero represents overfitting.

References:

- B.A. Boukamp, 1995, J. Electrochem. Soc., 142, 1885-1894 (https://doi.org/10.1149/1.2044210)
- M. Schönleber, D. Klotz, and E. Ivers-Tiffée, 2014, Electrochim. Acta, 131, 20-27 (https://doi.org/10.1016/j.electacta.2014.01.034)

```python
def perform_test(data: DataSet, test: str = "complex", num_RC: int = 0, mu_criterion: float = 0.85, add_capacitance: bool = False, add_inductance: bool = False, method: str = "leastsq", max_nfev: int = -1, num_procs: int = -1) -> KramersKronigResult:
```

_Parameters_
```python
data: DataSet
```
- The data set to be tested.

```python
test: str = "complex"
```
- Supported values include "cnls", "complex", "imaginary", and "real". The "cnls" test performs a complex non-linear least squares fit using lmfit.minimize, which usually provides a good fit but is also quite slow.
The "complex", "imaginary", and "real" tests perform the complex, imaginary, and real tests, respectively, according to Boukamp (1995).

```python
num_RC: int = 0
```
- The number of parallel RC circuits to use.
A value less than one results in the use of the procedure described by Schönleber et al. (2014) based on the chosen mu-criterion.

```python
mu_criterion: float = 0.85
```
- The chosen mu-criterion. See Schönleber et al. (2014) for more information.

```python
add_capacitance: bool = False
```
- Add an additional capacitance in series with the rest of the circuit.

```python
add_inductance: bool = False
```
- Add an additional inductance in series with the rest of the circuit.
Applies only to the "cnls" test.

```python
method: str = "leastsq"
```
- The fitting method to use when performing a "cnls" test.
See the list of methods that are listed in the documentation for the lmfit package.
Methods that do not require providing bounds for all parameters or a function to calculate the Jacobian should work.

```python
max_nfev: int = -1
```
- The maximum number of function evaluations when fitting.
A value less than one equals no limit.
Applies only to the "cnls" test.

```python
num_procs: int = -1
```
- The maximum number of parallel processes to use when performing a test.
A value less than one results in using the number of cores returned by multiprocessing.cpu_count.
Applies only to the "cnls" test.

_Returns_
```python
KramersKronigResult
```
## **pyimpspec.score_test_results**

Assign scores to test results as an alternative to just using the mu-value generated when using the procedure described by Schönleber et al. (2014).
The mu-value can in some cases fluctuate wildly at low numbers of parallel RC circuits and result in false positives (i.e. the mu-value briefly dips below the mu-criterion only to rises above it again).
The score is equal to -numpy.inf for results with mu-values greater than or equal to the mu-criterion.
For results with mu-values below the mu-criterion, the score is calculated based on the pseudo chi-squared value of the result and on the difference between the mu-criterion and the result's mu-value.
The results and their corresponding scores are returned as a list of tuples.
The list is sorted from the highest score to the lowest score.
The result with the highest score should be a good initial guess for a suitable candidate.

```python
def score_test_results(results: List[KramersKronigResult], mu_criterion: float) -> List[Tuple[float, KramersKronigResult]]:
```

_Parameters_
```python
results: List[KramersKronigResult]
```
- The result to score.

```python
mu_criterion: float
```
- The mu_criterion to use.

_Returns_
```python
List[Tuple[float, KramersKronigResult]]
```
## **pyimpspec.simulate_spectrum**

Simulate the impedance spectrum generated by a circuit in a certain frequency range.

```python
def simulate_spectrum(circuit: Circuit, frequencies: Union[List[float], ndarray] = [], label: str = "") -> DataSet:
```

_Parameters_
```python
circuit: Circuit
```
- The circuit to use when calculating impedances at various frequencies.

```python
frequencies: Union[List[float], ndarray] = []
```
- A list of floats representing frequencies in Hz.
If no frequencies are provided, then a frequency range of 10 mHz to 100 kHz with 10 points per decade will be used.

```python
label: str = ""
```
- The label for the DataSet that is returned.

_Returns_
```python
DataSet
```
## **pyimpspec.string_to_circuit**

Generate a Circuit instance from a string that contains a circuit description code (CDC).

```python
def string_to_circuit(cdc: str) -> Circuit:
```

_Parameters_
```python
cdc: str
```
- A circuit description code (CDC) corresponding to an equivalent circuit.

_Returns_
```python
Circuit
```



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