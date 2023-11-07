## Overview

Restoring a code base is much like restoring an old vehicle. You need a plan, and you need to start from the bare framework and work your way up. This roadmap is my general plan to "Restoring" the stackstorm code base and underlying dependencies to current levels.

## Work Phases
### Update Code to Current Python/Dependencies
#### Tasks
* Update package-dependencies from obsolete-list to latest viable
* Update unit-tests to continue working with updated packages; remove and replace dead-end or abandoned unit-testing tools as needed
  * **unittest2** seems to have been a stop-gap solution for Python2. Reworked code to just point to **unittest** equivalents in Python3.
  * **nose** is no longer maintained; replaced with [pynose](https://github.com/mdmintz/pynose). Stdout capturing is a little different in pynose, which led to much noisier tests. Will clean that up later (capture/nocapture flags in Makefile, probably), but it's a lower-priority task item.
  * Likewise, the corresponding nose-plugins used were internally forked ([rubyjedi/nose-py3-parallel](https://github.com/rubyjedi/nose-py3-parallel) ) and ( [rubyjedi/nose-py3-timer](https://github.com/rubyjedi/nose-py3-timer) ) so they could point to pynose
  * **orquesta** was also internally forked ([rubyjedi/orquesta](https://github.com/rubyjedi/orquesta)) for same reasons as nose-plugins.
  * **stackstorm-flake8** was taken out as a dependency, and (for now) replaced with just flake8. Maybe I'm butchering it, and maybe I'll refactor this back to a fork of stackstorm-flake8 later.

#### Expected Outcome
  * Python Interpreter, version 3.9 through 3.11.  (3.12 introduces an extra layer of deprecations I'm not prepared to deal with at this time)
  * Package Dependencies up to latest. I am holding back JsonSchema for the time being.
  * Server Dependencies - releases at current levels should be usable (this outcome should come automatically through updating Package Dependencies)
    * MongoDB
    * RabbitMQ
    * Redis

### Server Enhancements
For now, the only burning issue on my list is adding support for "Multiple Python Versions", via [pyenv](https://github.com/pyenv/pyenv) This is the [first issue](https://github.com/rubyjedi/stackstorm-st2/issues/2) on my list.
