Web development is fiendishly complex. There is code, tools for managing code, and tools for managing tools.

You have two options to setup your computer to develop on the website: the easy way, or the hard way.

## The Easy Way

You don't know what you are doing, but want to work quickly.

### Dependencies

Install Git, VirtualBox (use older version: 6.0.14), and Vagrant.

VirtualBox will allow you to run a *virtual machine* on your computer. We use this to run a
Linux machine, which will allow us to install libraries and tools more easily in a controlled
environment.

Vagrant does this installation: creating a (small) virtual machine with the right version of Linux,
installing the right Python tools, setting up the database, and installing the project libraries.

### Instructions

Once you've installed these two programs, clone the repository to your computer:

```sh
git clone https://github.com/compserv/hknweb
```

Then, with a terminal, `cd` into your newly cloned repository and run Vagrant:

```sh
cd hknweb
vagrant up
```

This will download the virtual machine, turn it on, then set it up. You will only need to
wait for setup once; in the future, you may turn it on with `vagrant up` and it will already
be setup.

Once the machine has booted, it will run in the background on your computer. To access the
machine, you may `ssh` in, just as you might access the Berkeley lab machines:

```
vagrant ssh
```

To turn off the virtual machine, run

```
vagrant halt
```

which will attempt to safely shutdown the virtual machine, or kill it otherwise.

## The Hard Way (Manual)

This approach requires less space, and is faster if your computer already has Python
and GNU Make installed (i.e. most GNU/Linux machines.)

Developing on `hknweb` requires a virtual environment so that every developer has the exact same development environment i.e. any errors that a developer has is not due to difference in configuration. We will be using Python's built-on [`venv`](https://docs.python.org/3/library/venv.html) to make our virtual environment. This command creates our virtual environment.
```sh
$ make venv
```

Next, we need to have our current terminal/shell use the virtual environment we just created. We do this through:
```sh
$ source .venv/bin/activate
```

Finally, we need to install all of our dependencies:
```sh
$ make install
```

In summary, the setup looks like:
```sh
$ vagrant up                    # boot up the vm
$ vagrant ssh                   # enter into our vm
$ cd hknweb                     # enter our main directory
$ make venv                     # create our virtual environment
$ source .venv/bin/activate     # enter our virtual environment
$ make install                  # install our dependencies
$ make migrate                  # apply all database changes
$ make permissions              # initialize our database
$ make dev                      # start local web server
$ vagrant halt                  # after developing, shut down our virtual machine
```

Without sudo privileges, you will need to add the binary location to your `PATH` variable.
On Linux, this is `~/.local/bin`, and on Windows, this is `AppData\Roaming\Python\bin`.

```sh
$ echo "export PATH="$PATH:$HOME/.local/bin" >> .bashrc
```

Django will also require a working copy of MySQL (or MariaDB).


## Development

When you `ssh` into your machine, you may access the files with:
```
cd /home/vagrant/hknweb
```

This folder in the virtual machine is synced with the copy on your computer: edits in one will be instantly transferred to the other. This means you can edit your computer's copy normally with Sublime Text (or some other editor / IDE), and run commands through your terminal's ssh.

>#### Developing on Debian
> Our current Vagrant boxes use Ubuntu (hkn-rails uses [`ubuntu/trusty64`][box-trusty64], hknweb uses [`ubuntu/xenial64`][box-xenial64]), but pending changes will switch them over to [`debian/jessie64`][box-jessie64], and later `debian/stretch64` when the OCF completes its Debian upgrade.
>
> Specifically, Ubuntu has Virtualbox Guest Additions pre-installed, which allows Virtualbox to sync changes.
> Debian does not come with this installed, so it uses [rsync](https://linux.die.net/man/1/rsync) to do so, but by default it only does it once, on boot (`vagrant up`). To make it automatically do so upon file changes, run:
>
> ```sh
> vagrant rsync-auto
> ```
>
> Source: https://wiki.debian.org/Teams/Cloud/VagrantBaseBoxes#Shared_folders


To run the Django development server (which runs a web server locally), run
```sh
$ make
```

In a Vagrant box, run
```sh
$ cd ~/hknweb
$ make
```

which will make the web site available at `http://localhost:3000`.

If you would like to access the admin interface in the local web server, run
```sh
$ make createsuperuser
```

You will be prompted for some login info, after which you should be able to access
the admin interface with your super user credentials at `http://localhost:3000/admin`.