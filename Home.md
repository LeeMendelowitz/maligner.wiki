Welcome to the maligner wiki!

Here's a brief overview of the source code organization. There are two parts - the C++ code which is built into a Python module using Boost Python, and then the malignpy python package which further wraps the malignpy module by added pure Python functions.

## Src ##

The src directory contains C++ source for the malignpy C++ library. First, the lib/maligner.a is built, which has the C++ classes and functions. Next, the Boost Python module lib/malignpy/malignpy.so is built, which can be imported in Python.

To build the library:

```
make clean
```

## lib/malignpy ##

The BoostPython malignpy.so is moved here. The Python code which wraps the BoostPython module is also here. The directory lib/malignpy acts as a Python package, so provided that this directory is in your `sys.path`:

```python
from malignpy import *
```