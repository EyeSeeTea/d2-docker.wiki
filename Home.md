- **INSTALLATION GUIDE**
 
  * [ABOUT d2-docker](#about-d2-docker)
 
  * [TECHNICAL REQUIREMENTS](#technical-requirements)
    * [Ubuntu 18.04](#ubuntu-1804)
    * [Windows 10](#windows-10)
    * [MacOS X 5](#macos-x)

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


## ABOUT d2-docker

_D2-docker_ is a wrapper over _docker_ and _docker-compose_ that manages DHIS2 server instances from the command-line. D2-docker is implemented in Python 3 and provides both an executable and a Python module to extend from.

The CLI (command-line interface) resembles that of _docker-compose_​, with a set of custom command needed to interact with DHIS2 instances. A user familiar with the docker infrastructure can still use _docker_ to interact with the base infrastructure (containers, images, volumes, and so on) should they need to.

License: GNU GPL v3

![imagen](https://user-images.githubusercontent.com/15218936/101502276-0b622080-3971-11eb-92a1-84b86372eb6e.png)

## TECHNICAL REQUIREMENTS

D2-docker has been tested on ​ **GNU/Linux**​ (specifically, Ubuntu 18.04 and Arch Linux), ​ **Windows 10**​ and ​ **MacOS X** (​**10.14, Mojave**). A typical DHIS2 instance takes around 4-8GB of RAM, so make sure you have that free memory for all the servers you are planning to run simultaneously.

External dependencies:

- Python >= 3.5 (with setuptools)
- Docker >= 18
- Docker compose >= 1.17
- RAM memory: At least 4Gb for instance, preferably 8Gb.

### Ubuntu 18.04

`$ sudo apt install docker.io docker-compose python3 python3-setuptools`

### Windows 10

- Install Python: ​ https://www.python.org/downloads

    **NOTE:** Please ensure that while installing, the checkbox asking for adding Python to PATH is checked
- Install Docker Desktop: ​ https://docs.docker.com/docker-for-windows/install
- Configure Docker Desktop to give more memory to instance: _Settings​ -> Advanced​ -> Memory​_: 6400 Mb (modify to meet your needs).
         
    **NOTE:​** If your computer has more than 2 CPUs, we encourage you to increase the CPUs to 4, making DHIS2 dockers run more softly.

### MacOS X

Install ​ Docker Desktop​ .

Once installed, go to Docker Notification icon, option _Preferences​_, tab _File Sharing_​ and add the directory _/usr/local/lib_:

Within tab _​Advanced_, increase the resources to fit your Dhis2 instance requirements:

Now, open a shell terminal. You should be an admin user to proceed. First, make sure your user can write in _/usr/local_​, brew needs write-access to the directory:

`$ sudo chown -R $(whoami):admin /usr/local`

And finally, install _python3_​ using _brew_​:

`$ brew install python3`
`$ brew postinstall python3`

**Important**:​ Once installed, you should run all _d2-docker​_ commands as root, so either start a root session (i.e. _sudo su-_), or prefix all _d2-docker​_ commands with ​**sudo**​.