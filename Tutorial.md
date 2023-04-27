# Welcome to the tutorial!

Follow this guide to learn how this package can be used. The original purpose was to create a simple package to calculate the spin splitting in altermagnetic materials simulated using VASP, but it has since been extended with more features!

# Import and Load

The first step is to import the main class called `VASP`:

```python
from vasp_analyzer import VASP
```

It is the main object that is supposed to handle all the other classes in a single, unified interface to the user. But it is possible to access the other classes individually to modify their content or use associated functions (covered later).

To get started, defined the path to the `vasprun.xml` file you wish to analyze:

```python
import os

PATH = os.getcwd() + "/"
relative_path = "path/to/calculation/vasprun.xml"
```

And then create a `VASP` object with an associated path:

```python
vasp = VASP(file = PATH + relative_path)
```

Now you are ready to use it! 
> **Note:** The object does not load the `vasprun.xml` at this point yet, but it will load necessary parts of the file once they are needed.

# Basic functionality

The `VASP` function includes many useful functions to get data in a format that can be used directly with the included plotter.

## Density of states

The density of states can now be accessed from the `vasp` object as follow:

```python
total_dos = vasp.get_total_dos()
```

There are further methods to get calculated partial densities of states (make sure your calculation includes partial density of states, otherwise this won't work):

```python
# Density by element present
element_dos = vasp.get_element_dos()
# Density by orbitals
spd_dos = vasp.get_orbital_dos()
# Density by orbitals per element
element_spd_dos = vasp.get_orbital_element_dos()
```

Any of these can be used with the included plotter (explained later) or you can set `..._dos(plot=True)` in the function argument to quickly generate a default plot without much hassle.

## Band Structure


