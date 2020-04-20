# HEPCloud Decision Engine Python Style Guide

The goal of this style guide is to help produce clear, consistent and correct  Python code.
We have based our guidelines on the [Google Python Style Guidelines](https://google.github.io/styleguide/pyguide.html)
which are themselves based on [PEP 8](https://www.python.org/dev/peps/pep-0008).

# Modifications to the Google style guidelines

## 3.9 Classes

In Python 3, classes implicitly inherit from `object`, so there is no need to do this explicitly.

# Additions to the Google style guidelines

In classes that maintain no invariants, use public instance variables, and do not write accessor (getter/setter) methods.

In classes that maintain one or more invariants, use a single underscore to mark data as private.
While this is only a notational indication, not enforced by the Python interpreter, it makes it clear to the user
what is intended for use outside the class, and what is not.
