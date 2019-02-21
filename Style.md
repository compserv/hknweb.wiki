## Overview
Web developers have lots of decisions to make, everything from code
formatting to API design to feature scope.

This document attempts to set conventions (sometimes arbitrary) to make
code more readable, by way of consistency. This also includes development
best practices and high-level design that you will encounter repeatedly.

## Python style
### Python 3
We use Python 3, exclusively.

No new projects should be started in Python 2. Major library support for
Python 3 is nearly [universal][readiness].

Python 2 will reach end-of-life in 2020: no new features,
no bugfixes, and no security fixes. Python 2 code should be migrated, using tools
such as [2to3][2to3], [six][six] or [python-future][future]. Porting guides can be found
[here][porting-python3] or on the official [Python documentation][porting-official].

### Basics
- Use four spaces for indentation. No tabs.
- Use `snake_case` for variable (value-level) names, `CamelCase` for class
  (type-level) names, and `SCREAMING_SNAKE_CASE` for constants.
  Avoid `_leading_underscore` names.
- Limit lines to 80 characters (preferably), or 100 characters (almost always).
  Exceptions are allowed.
- Make public names descriptive of the use, not the implementation.
- Files should be in UTF-8 text encoding.

### Style checkers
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

[2to3]: https://docs.python.org/2/library/2to3.html
[autopep8]: https://github.com/hhatto/autopep8
[bandit]: https://github.com/PyCQA/bandit
[pycodestyle]: https://github.com/PyCQA/pycodestyle
[pydocstyle]: http://www.pydocstyle.org/en/stable/
[pylint]: https://www.pylint.org/
[flake8]: https://github.com/PyCQA/flake8
[future]: https://python-future.org/
[pre-commit]: https://pre-commit.com
[pep8]: https://pep8.org/
[pep257]: https://www.python.org/dev/peps/pep-0257/
[pre-commit-config]: https://github.com/compserv/hknweb/blob/master/.pre-commit-config.yaml
[readiness]: http://py3readiness.org/
[six]: https://pythonhosted.org/six/
[porting-python3]: http://python3porting.com/
[porting-official]: https://docs.python.org/3/howto/pyporting.html