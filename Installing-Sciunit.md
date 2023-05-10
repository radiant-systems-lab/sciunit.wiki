Sciunit is a command-line tool that answers the call for a reusable research object that containerizes and stores applications simply and efficiently, facilitates sharing and collaboration, and eases the task of executing, understanding, and building on shared work. Following are the requirements to install Sciunit
* pip>=20.x
* glibc>=2.17
* python3.x with headers and compiler

Ensure that `~/.local/bin` is in your PATH environment variable, and then, run:

    pip3 install --user sciunit2

Add `--upgrade` to the command line arguments to upgrade an existing Sciunit installation.
Verify the installation with:
    sciunit --version

In the following per-distro instructions, if you see a command-line in the form of

    export PATH=~/.local/bin:$PATH

it merely means that you will need the aforementioned binary path in `PATH` before proceeding; normally you should adjust it according to your login shell and write it to a shell configuration such as `~/.profile`.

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

