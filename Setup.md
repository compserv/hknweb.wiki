Web development is fiendishly complex. There is code, tools for managing code, and tools for managing tools.

You have two options to setup your computer to develop on the website: the easy way, or the hard way.

### Dependencies

**`Mac M1 users or ARM computers`: VirtualBox will not work on the ARM architecture, including M1. Docker using Vagrant exists but currently is not supported and tested.**

**For now, you can create a venv Virtual Environment without the use of a Virtual Machine. Simply follow all the below instructions and ignore any `vagrant ...` commands.**

Install the following:
* [Git](https://git-scm.com/download/win)
* [Vagrant](https://www.vagrantup.com/)
* [VirtualBox](https://www.virtualbox.org/)

VirtualBox will allow you to run a *virtual machine* on your computer. We use this to run a
Linux machine, which will allow us to install libraries and tools more easily in a controlled
environment.

Vagrant does this installation: creating a (small) virtual machine with the right version of Linux,
installing the right Python tools, setting up the database, and installing the project libraries.

------------------------------
### Windows Users
* **NOTE**: **Windows machine** users MUST open their Terminal as **Administrator**
* We have success of the setup completing on Windows Command Prompt, and Windows Git Bash. Regardless, you must open them as Admin via a right click! Same with Windows Terminal if you use that.
    * Vagrant no longer works on Windows Linux Subsystem (WSL).

* If you forget to turn on Administrator and the Vagrant setup is not successful, you will have to exit the Virtual Machine (with `exit` or `ctrl`+`D` for Windows) and `vagrant destroy` your setup, and try again **as admin**.
------------------------------

### Instructions

Once you've installed the above two programs, clone the repository to your computer:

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

--------
### Aside: Other Vagrant Machine Commands
* To turn off the Virtual Machine, run `vagrant halt` in your machine's terminal (not the Vagrant terminal) which will attempt to safely shutdown the virtual machine, or kill it otherwise.

* To exit your Virtual Machine, you can run:
    * `exit` from the Vagrant Terminal
    * `ctrl` + `D` on Windows and Mac (contrary to "cmd")

* To destroy your Virtual Machine for some reason: `vagrant destroy`, which will destroy your Virtual Machine setup, but not your code and files 
--------

Developing on `hknweb` requires a virtual environment so that every developer has the exact same development environment i.e. any errors that a developer has is not due to difference in configuration. We will be using Python's built-on [`venv`](https://docs.python.org/3/library/venv.html) to make our virtual environment. This command creates our virtual environment.
```sh
$ make venv
```

Next, we need to have our current terminal/shell use the virtual environment we just created. We do this through:
```sh
$ source .venv/bin/activate
```

Because the Virtual Machine is Linux, we use the forward-slash "/" (Windows uses backslash "\").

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

> Below is not used recently, but retained until more info is needed
> 
> Without sudo privileges, you will need to add the binary location to your `PATH` variable.
> On Linux, this is `~/.local/bin`, and on Windows, this is `AppData\Roaming\Python\bin`.
>
> ```sh
> $ echo "export PATH="$PATH:$HOME/.local/bin" >> .bashrc
> ```

Django will also require a working copy of MySQL (or MariaDB) for deployment. Development just needs SQLite3.


## Development

When you `ssh` into your machine, you may access the files with:

(The one below only works if you start from the directory you directly "ssh" to (the "~" directory)
```
cd hknweb
```
OR
```
cd ~/hknweb
```
OR
```
cd /home/vagrant/hknweb
```

This folder in the virtual machine is synced with the copy on your computer: edits in one will be instantly transferred to the other. This means you can edit your computer's copy normally with Sublime Text (or some other editor / IDE), and run commands through your terminal's ssh.


> Below is not used recently, but retained until more info is needed
> 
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

## FAQ
This is a compilation of past errors and how they were solved.

### "[Errno 71] Protocol error 'lib' -> '/home/vagrant/hknweb/.venv/lib64'"
![image](https://user-images.githubusercontent.com/46059916/140850935-fcef93ba-6ad2-4d63-a133-da959d986a70.png)
- https://github.com/pypa/pipenv/issues/2084
- https://stackoverflow.com/questions/24640819/protocol-error-setting-up-virtualenvironment-through-vagrant-on-ubuntu

### "VBoxManage.exe: error: Call to WHvSetupPartition failed: ERROR_SUCCESS"
```
There was an error while executing `VBoxManage`, a CLI used by Vagrant
for controlling VirtualBox. The command and stderr is shown below.

Command: ["startvm", "3e703a10-ae97-4ef6-80fa-bf959a3905dc", "--type", "headless"]

Stderr: VBoxManage.exe: error: Call to WHvSetupPartition failed: ERROR_SUCCESS
```
- Running the Command Prompt as Administrator, and then running: `bcdedit /set hypervisorlaunchtype off`
- https://superuser.com/questions/1502529/call-to-whvsetuppartition-failed-error-success-last-0xc000000d-87-verr-nem-v -> see "Simon"'s response

### M1 Macs
![image (1)](https://user-images.githubusercontent.com/46059916/140851262-e65a481a-9c0a-4e99-b09f-fe0c98f55194.png)
