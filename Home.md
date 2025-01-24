### Table of Contents
**[OS and software prerequisites](#os-and-software-prerequisites)**<br>
**[1. Basics of Git and Github](#basics-of-git-and-github)**<br>
**[2. Basics of Docker](#basics-of-docker)**<br>
**[3. Basics of Nextflow](#basics-of-nextflow)**<br>

## OS and software pre-requisites <a name="os-and-software-prerequisites"></a><br>
### OS
Make sure your OS fulfills the following requisites:
- Linux (Ubuntu >= 16.04, __64-bit__)
- Mac OS >= 10.14
- Windows 10

### Bash, Docker and Nextflow
#### Linux and Mac
The Bash shell is available on Linux and Mac OS. Read the documentation at Docker website to install [Docker for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/) or [Docker for Mac](https://docs.docker.com/docker-for-mac/install/). Follow these [steps](https://www.nextflow.io/index.html#GetStarted) to install Nextflow.

#### Windows
_Option 1 (highly recommended):_ Install the Windows Subsystem for Linux (WSL 2). This allows to run a GNU/Linux environment, including most command-line tools, utilities, and applications, directly on Windows, without the overhead of a traditional virtual machine or dual-boot setup. Follow the instructions provided [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Choose Ubuntu as Linux distribution. Then, install [Docker for Windows](https://docs.docker.com/docker-for-windows/install/). Make sure that the [Docker WSL 2 backend](https://docs.docker.com/docker-for-windows/wsl/) is active. Finally, install [Nextflow](https://www.nextflow.io/index.html#GetStarted) _within_ Ubuntu (WSL 2). We recommend using the [Windows Terminal](https://apps.microsoft.com/detail/9n0dx20hk701?hl=en-US&gl=US) to interact with WSL.

_Option 2:_ Alternatively, you can use [VirtualBox](https://www.virtualbox.org/) or [VMware Workstation/Fusion](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) to import this [virtual machine](https://public-docs.crg.es/rguigo/Data/dgarrido/Ubuntu20withDocker.ova) with Ubuntu 20.04, Docker and Nextflow pre-installed. Follow the instructions provided [here](https://public-docs.crg.es/rguigo/Data/dgarrido/instructionsUbuntuVMwithDocker.pdf).


## 1. Basics of Git and GitHub<a name="basics-of-git-and-github"></a><br>
Git is a version control system that enables tracking changes in computer files and coordinating the work on these files among multiple collaborators. GitHub is a web-based hosting service for version control using Git. Learn the basics about them on our [slides](https://docs.google.com/presentation/d/1NSdcUfEMoIstWBQibAjilGwoFR3n82w6DtPn-6iJUYk/edit?usp=sharing) and [hands-on](https://github.com/dgarrimar/teaching/wiki/Git-hands%E2%80%90on).

## 2. Basics of Docker<a name="basics-of-docker"></a><br>
Docker is a software that performs operating-system-level virtualization _aka_ containerization. This is an advanced topic and we will only cover the most basic concepts and usage. You can find here our [slides](https://docs.google.com/presentation/d/1w9Qsndskr1ll0YxaWqTcK8a5Qm27CYT_jANipIbgQcg/edit?usp=sharing) and [hands-on](https://github.com/dgarrimar/teaching/wiki/Docker-hands‐on).

## 3. Basics of Nextflow<a name="basics-of-nextflow"></a><br>
[Nextflow](https://www.nextflow.io) is a DSL that allows the adaptation of pipelines written in the most common scripting languages (e.g. bash, python, R) to build scalable and reproducible scientific workflows. It simplifies the implementation of complex parallel and reactive workflows on clouds and clusters. Rather than providing a comprehensive description of the Nextflow DSL and its functionality, we will just give a brief [overview](https://docs.google.com/presentation/d/1mR5gh1L9OcLbcd6bCVavcwYXoRc_ouUUY9BQAeXTQyg/edit?usp=sharing) on how to use it to run publicly available bioinformatics pipelines.



