## Overview

Restoring a code base is much like restoring an old vehicle. You need a plan, and you need to start from the bare framework and work your way up. This roadmap is my general plan to "Restoring" the stackstorm code base and underlying dependencies to current levels.

## Work Phases
### Update Code to Current Python/Dependencies
#### Tasks
* Update package-dependencies from obsolete-list to latest viable
* Update unit-tests to continue working with updated packages; remove and replace dead-end or abandoned unit-testing tools as needed
#### Expected Outcome
  * Python Interpreter, version 3.9 through 3.11.  (3.12 introduces an extra layer of deprecations I'm not prepared to deal with at this time)
  * Package Dependencies up to latest. I am holding back JsonSchema for the time being.
  * Server Dependencies - releases at current levels should be usable (this outcome should come automatically through updating Package Dependencies)
    * MongoDB
    * RabbitMQ
    * Redis

### Server Enhancements
For now, the only burning issue on my list is adding support for "Multiple Python Versions", via [pyenv](https://github.com/pyenv/pyenv)
