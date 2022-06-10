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
