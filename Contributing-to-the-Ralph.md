### Contributing patches

We use github Pull Requests for accepting patches. Keep in mind couple of rules to be successfully 
merged into mainstream repository.

1. Your Pull Requests should be well documented. Use description field for elaborate what is purpose of this change, and what is the impact of change.
2. Unit tests - if you provide new functionality, it is required to have unit tests for it. You can provide functional tests as well.
3. Your patch should meet coding standards described below.
4. Provide link to CI system passing the tests. We use internally buildbot hooked into the pull requests, but you can use Travis CI as well. 

### Coding standards

1. We are pep8 http://www.python.org/dev/peps/pep-0008/ compatible.
2. Indentation: 4 real spaces. No tabs.
3. For docstrings - we are also http://www.python.org/dev/peps/pep-0257/ compatible
4. Imports: keep imports well sorted! If line width>79 chars, break line using following notation:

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

5. Keep code as simple as possible.
6. Don't use backslash to break the line, use ( and other breaking characters where possible to break line.
7. Leave additional comma on the last line in case of this scenario:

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

8. Line width must be <= 79 chars. 
9. For Javascript linting we use JSHint(not JSLint).