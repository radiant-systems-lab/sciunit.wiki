Sciunit is a command-line tool to create reusable research objects which containerize and store applications in a simple and efficient manner. It facilitates sharing and collaboration and eases the task of execution, understanding, and building on shared work. 

Following are the requirements to install Sciunit:
* pip>=20.x
* glibc>=2.17
* python3.x with headers and compiler

Ensure that `~/.local/bin` is in your PATH environment variable. You can add it as follows:

    export PATH=~/.local/bin:$PATH

You should adjust the above instruction according to your login shell and may write it to a shell configuration file such as `~/.profile`.

If you have an existing Sciunit installation, you can upgrade it by adding `--upgrade` to the command line arguments. 

After installation, verify using this command which should give you the installation version number:

    sciunit --version

Sciunit can be installed as a Linux command-line tool from [here](https://pypi.org/project/sciunit2/).

Here are the instructions for installing Sciunit for different operating system distributions.
## Ubuntu 22.04
    sudo apt update
    sudo apt install python3-dev python3-pip
    pip3 install --upgrade pip
    pip3 install --user sciunit2 --break-system-packages

## Ubuntu 20.04
    sudo apt update
    sudo apt install python3-dev python3-pip
    pip3 install --upgrade pip
    pip3 install --user sciunit2

## Ubuntu 18.04
    sudo apt update
    sudo apt install python3-dev python3-pip
    pip3 install --upgrade pip
    pip3 install --user sciunit2

## Ubuntu 16.04
    sudo apt update
    sudo apt install python3-dev python3-pip
    pip3 install --upgrade pip
    pip3 install --user sciunit2

## Ubuntu 14.04
    sudo apt update
    sudo apt install python3-dev python3-pip
    pip3 install --upgrade pip
    pip3 install --user sciunit2

## Arch Linux
    sudo pacman -S python3-pip
    pip3 install --user sciunit2

## Fedora 26
    sudo dnf install python3-pip python3-devel gcc redhat-rpm-config
    pip3 install --user sciunit2

## CentOS 7
    sudo yum install -y epel-release
    sudo yum install python3-pip python-devel gcc
    pip3 install --user sciunit2

## RHEL 7
    sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    sudo yum install python3-pip python-devel gcc
    pip3 install --user sciunit2

## DEBIAN 9
    sudo apt update
    sudo apt install python3-dev python3-pip
    pip3 install --user sciunit2

## DEBIAN 8
    sudo apt update
    sudo apt install python3-dev python3-pip
    pip3 install --user -U pip
    pip3 install --user sciunit2

## OpenSUSE 42
Note that OpenSUSE defaults user-binary path to ~/bin rather than ~/.local/bin, so you may want to symlink one to the other.
    
    sudo zypper install python3-pip python3-devel gcc
    pip3 install --user -U pip
    pip3 install --user sciunit2

## WSL
This was tested using Ubuntu 22.04. If using another distribution, you need to follow the instructions for that distribution. 

    sudo apt update
    sudo apt install python3-dev python3-pip
    pip3 install --upgrade pip
    pip3 install --user sciunit2 --break-system-packages


## Install with Anaconda
You can install Sciunit with the help of Python package management platform [Anaconda](https://web.archive.org/web/20230323084741/https://www.anaconda.com/), following the [official installation instructions](https://web.archive.org/web/20230323084741/https://docs.anaconda.com/anaconda/install/). After successful installation, create a virtual environment and run one of the commands given above for your operating system:

## Build from Source
Instructions for [custom build](https://github.com/depaul-dice/sciunit/blob/master/docs/build.md) of Sciunit is available in our GitHub repository. You may want to check it out if you are running on a system that is not supported by the binary distribution.

## Post-install

Execute


    sciunit post-install

as a normal user to add command-line completion support for
**Sciunit** to your login shell.  When running this or any other
sciunit command, if your environment is not listed in the
`Installing`_ section, or you missed some prerequisites before
issuing ``pip``, you may observe the following error:

    ImportError: No module named _bsddb

Fortunately, there are more than one ways to fulfill this dependency.
Try to find and install a package often named "python-bsddb" or
"python-bsddb3" with your system package manager.  In Anaconda,
you will need a port called "bsddb."

To make the command-line completion work, if you are a **bash** users,
make sure that you have the "bash-completion" package installed on your
system.  If you are a **tcsh** user, make sure that you have
``source ~/.complete`` in *~/.cshrc* or *~/.tcshrc* as suggested by
the stock `completion script
<https://github.com/tcsh-org/tcsh/blob/master/complete.tcsh>`_.


## Using

Checkout our [documentation](https://github.com/depaul-dice/sciunit/wiki/Documentation) and manpage.
The manpage is available as

    man sciunit

after a successful installation.
