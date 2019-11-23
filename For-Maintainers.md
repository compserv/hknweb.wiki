## Overview

This project will likely outlive many iterations of lead maintainers. I'd like for this project, and the committee, to implement the best lessons from its predecessors and peers: past HKN practices, OCF practices, and the wider open-source community and its trials.

I will avoid specifying code-of-conduct practices for now, trusting future maintainers to avoid conflict when possible, and to invest in new developers over short-term progress.

[@jameslzhu](https://github.com/jameslzhu)

## Leadership

TODO

## Technical standards

Technical standards hold back *technical debt*: time saved on code now, that we pay in the future with time spent debugging and refactoring.

We can enforce this at various levels:

- **Style**: [PEP8][pep8]
- **Coding**: linters ([pylint][pylint], [pycodestyle][pycodestyle], [pydocstyle][pydocstyle]), tests ([pytest][pytest], [tox][tox])
- **Commit**: [pre-commit][pre-commit]
- **Review**: [pull request reviews](https://github.com/compserv/hknweb/pulls), automated builds ([Travis CI][travis-ci]), automated analyses ([LGTM][lgtm])

At every level we should strive for the following (among others I've forgotten):
- **Readability**: can future maintainers (or you in the near future) understand this? Or will they miss crucial context?
- **Efficiency**: is this time / space efficient (algorithmic, db I/Os, latency)?
- **Usability**: are different use-cases (admins, officers, candidates, students, faculty) easy to use?
- **Accessibility**: can *all* users use our site? (vision-impaired, motor-impaired, limited bandwidth, etc.)
- **Security**: can our data be compromised? Are we vulnerable to DoS?
- **Aesthetics**: will people enjoy using our site? Does our UI support usability?

### Authentication (optional)

[Signing code][signing-code] with [GPG keys][gpg] gives us a (better) guarantee that code is written by contributors, and not by bad actors looking to compromise the site. This should be done for commits altering the encrypted [blackbox][blackbox] secrets.py file, on which rests the runtime security of hknweb.

## Reviewing / merging code

**Have all code pass review.**

There are rare exceptions to this (time-sensitive features which absolutely cannot wait 24 hours), but otherwise all code should have a second glance. Even flawless, tested code should have tradeoffs documented: is efficient code justified if it requires complexity, for our limited demand?

Historical figures of ~500 visitors / day and ~100 officers + candidates / semester are useful for this analysis.

This includes Travis CI tests: if it broke the build, you should probably fix that first.

**Critique the code, not the contributor.**

High-quality code is good. Long-term contributions are better.

HKN, by its nature, has a high turnover rate, and compserv has always been small. Encouraging long-term contributions should be our first priority, over high-quality code. Allow good, but flawed, code to be merged, and teach people to write better code.

Code can be fixed later, but only if someone is around to fix it.

**Don't**:
- Insult code
- Insult people
- Rejection without justification

**Do**:
- Offer alternative implementations / strategies
- Link to *specific* documentation (i.e. [Django API documentation for relevant feature][django-doc-ex])
- Phrase comments as suggestions, with justifications
- Assume basic competency (we are students at Berkeley)
- Act in good faith (unless otherwise [proven beyond a reasonable doubt][reasonable-doubt])

## Future practices

- Implement a bot user like [bors][bors], that tests pull requests immediately after merging, not in isolation, to guarantee master never breaks the build. See [Not Rocket Science][not-rocket-science] by Graydon Hoare for the rationale.

## Sources

- Peter Hintjens, ["Why Optimistic Merging Works Better"][optimistic-merging]
- Graydon Hoare, ["Not Rocket Science"][not-rocket-science]
- [*All-Contributors*][all-contributors]

[all-contributors]: https://allcontributors.org/
[autopep8]: https://github.com/hhatto/autopep8
[blackbox]: https://github.com/StackExchange/blackbox
[bors]: https://bors.tech/
[django-doc-ex]: https://docs.djangoproject.com/en/2.2/ref/models/querysets/#get
[gpg]: https://gnupg.org/
[lgtm]: https://lgtm.com/
[not-rocket-science]: https://graydon.livejournal.com/186550.html
[optimistic-merging]: http://hintjens.com/blog:106
[pep8]: https://pep8.org/
[pycodestyle]: https://github.com/pycqa/pycodestyle
[pydocstyle]: https://github.com/pycqa/pydocstyle
[pylint]: https://www.pylint.org/
[pytest]: https://docs.pytest.org/en/latest/
[pre-commit]: https://pre-commit.com/
[reasonable-doubt]: https://en.wikipedia.org/wiki/Reasonable_doubt
[signing-code]: https://help.github.com/en/github/authenticating-to-github/managing-commit-signature-verification
[travis-ci]: https://travis-ci.com/compserv/hknweb
[tox]: https://tox.readthedocs.io/en/latest/