### Contributing patches

We use github Pull Requests for accepting patches. Keep in mind a couple of rules to be successfully 
merged into mainstream repository.

1. Your Pull Requests should be well documented. Use description field to describe the purpose of the change.
2. Your content should meet coding standards described below.

### Coding standards

* We are pep8 http://www.python.org/dev/peps/pep-0008/ compatible.
* **Indentation: 4 real spaces. No tabs.** Seriously, Matt will lose it.
* Make an effort to keep line width to within 79 characters.
* Although not strictly required, end all groovy script lines with ;
* Where it makes sense, please capture functions in method blocks instead of just having a bunch of lines.
* Be liberal in writing log messages. For groovy, simply call log.error <message>
* Write log messages that are informative.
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
