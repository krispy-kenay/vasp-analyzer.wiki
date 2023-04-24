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
> **Note:** The object does not load the `vasprun.xml` at this point yet (to minimize RAM usage), but it will load necessary parts once they are needed.