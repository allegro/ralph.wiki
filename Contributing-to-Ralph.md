### Contributing patches

We use github Pull Requests for accepting patches. Keep in mind a couple of rules to be successfully 
merged into mainstream repository.

1. Your Pull Requests should be well documented. Use description field to describe the purpose of the change.
2. Unit tests - if you provide a new functionality, it is required that you deliver unit tests for it. In order to be successfully merged, your pull request must be run and validated in the Travis build system.
3. Your patch should meet coding standards described below.

### Coding standards

* We are pep8 http://www.python.org/dev/peps/pep-0008/ compatible.
* Indentation: 4 real spaces. No tabs.
* For docstrings - we are also http://www.python.org/dev/peps/pep-0257/ compatible.
* Line width must within 79 characters.
* Imports: keep your imports well sorted! If line width exceeds 79 characters, break line using the following notation:
 
BAD:

    from ralph.discovery.models_network import DataCenter, DiscoveryQueue, IPAddress, IPAlias, Network,    NetworkKind, NetworkTerminator  # length > 79

GOOD:

     from ralph.discovery.models_network import (
          DataCenter,
          DiscoveryQueue,
          IPAddress,
          IPAlias,
          Network,
          NetworkKind,
          NetworkTerminator,  # comma here is required!
     )

* Keep the code as simple as possible.
* Don't use backslash to break the line, use "(" and other breaking characters where possible.
* Leave additional comma on the last line in case of the following scenario:

GOOD:

    dict(
        one=1,
        two=2,
    )

BAD:

    dict(
        one=1,
        two=2
    )

* For Javascript linting we use JSHint(not JSLint).