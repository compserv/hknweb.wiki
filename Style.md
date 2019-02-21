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

If you would like to enforce code style on every commit (recommended), there is
a [pre-commit][pre-commit] config ([.pre-commit-config.yaml][pre-commit-config])
setup in the repo. If you install pre-commit in your git repo, this will
run a series of style checkers and force you to fix your style before it will
allow you to commit.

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
[pre-commit]: https://pre-commit.com
[pep8]: https://pep8.org/
[pep257]: https://www.python.org/dev/peps/pep-0257/
[pre-commit-config]: https://github.com/compserv/hknweb/blob/master/.pre-commit-config.yaml