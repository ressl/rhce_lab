# RHCSA and RHCE lab

A 2018 Vagrant lab for the EX200 and EX300 exams with three VirtualBox guests.

> **Archived.** This project is preserved for reference and is no longer maintained.

The exam objectives and software versions have changed since 2018. The instructions below describe the original environment.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

For the lab you should install the following software:

* [Git](https://git-scm.com/downloads)
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Vagrant](https://www.vagrantup.com/downloads.html)

### Installing

The first step is to clone the project and jump into:

```
git clone git@github.com:ressl/rhce_lab.git
```

## Starting the lab

Start the lab with the following commands:

```
cd rhce_lab
vagrant up
```

Connect to the virtual machines individually.

```
vagrant ssh server1
vagrant ssh tester1
vagrant ssh outsider1
```

## Stopping the lab

Stop the lab with the following commands:

```
vagrant destroy --force
```

## Built With

* [Vagrant](https://www.vagrantup.com) - HashiCorp, Inc.
* [VirtualBox](https://www.virtualbox.org) - Oracle

Created by [Robert Ressl](https://github.com/ressl). See the [project license](LICENSE).
