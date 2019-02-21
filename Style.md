## Overview
Web developers have lots of decisions to make, everything from code
formatting to API design to feature scope.

This document attempts to set conventions (sometimes arbitrary) to make
code more readable, by way of consistency. This also includes development
best practices and high-level design that you will encounter repeatedly.

## Python style
There are many Python style checkers you can use while coding (aka passive-aggressive):
- [pycodestyle][pycodestyle] (formerly pep8): checks against standard Python style [PEP8][pep8].
- [pydocstyle][pydocstyle]: checks doc comments against standard Python style [PEP257][pep257].
- [pylint][pylint]: fancier style checking
- [flake8][flake8]: combines pycodestyle and pyflake to check for actual errors
- [bandit][bandit]: checks for security issues

Some of these will auto-format your code (aka aggressive):
- [autopep8][autopep8]: automatically reformats to pycodestyle (pep8) styles

## Separate app or add into hknweb?

## Model design

## View design

## URL design

## Template design

[autopep8]: https://github.com/hhatto/autopep8
[bandit]: https://github.com/PyCQA/bandit
[pycodestyle]: https://github.com/PyCQA/pycodestyle
[pydocstyle]: http://www.pydocstyle.org/en/stable/
[pylint]: https://www.pylint.org/
[flake8]: https://github.com/PyCQA/flake8
[pep8]: https://pep8.org/
[pep257]: https://www.python.org/dev/peps/pep-0257/