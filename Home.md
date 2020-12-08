* Installation guide

  * ABOUT d2-docker
  * TECHNICAL REQUIREMENTS
    * Ubuntu 18.04
    * Windows 10
    * MacOS X 5

  * PREPARING A DOCKER HUB ORGANIZATION

  * INSTALLING d2-docker

  * COMMAND SYNTAX

  * MAINTAINING d2-docker
    * Setup: create the base images
    * Make an instance backup
    * Backup: export and import to/from a single file
    * Clone one instance
    * Modify and commit changes
    * Alter DHIS2 databases
    * Upgrade a DHIS2 instance in the docker
    * Cleaning-up

* Enduser guide


ABOUT d2-docker

D2-docker is a wrapper over ​ docker and docker-compose that manages DHIS2 server instances from the command-line. D2-docker is implemented in Python 3 and provides both an executable and a Python module to extend from.

The CLI (command-line interface) resembles that of ​ docker-compose​ , with a set of custom command needed to interact with DHIS2 instances. A user familiar with the docker infrastructure can still use docker to interact with the base infrastructure (containers, images, volumes, and so on) should they need to.

License: GNU GPL v3