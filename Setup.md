Web development is fiendishly complex. There is code, tools for managing code, and tools for managing tools.

You have two options to setup your computer to develop on the website: the easy way, or the hard way.

## The Easy Way

You don't know what you are doing, but want to work quickly.

### Dependencies

Install [Git][git] (or the [Github client][github]), [VirtualBox][vbox] and [Vagrant][vagrant].

VirtualBox will allow you to run a *virtual machine* on your computer. We use this to run a
Linux machine, which will allow us to install libraries and tools more easily in a controlled
environment.

Vagrant does this installation: creating a (small) virtual machine with the right version of Linux,
installing the right Python tools, setting up the database, and installing the project libraries.

The current version of this repo uses [Vagrant version 2.2.6](https://releases.hashicorp.com/vagrant/2.2.6/) which requires [VirtualBox version 6.0](https://www.virtualbox.org/wiki/Download_Old_Builds_6_0).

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

### Developing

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

You will need to activate the Python environment, however:

```
pipenv shell
```

During setup, we installed the Python dependencies in a special project-only folder, using [pipenv][pipenv]. To instruct Python to load these libraries, running this will load special environment variables telling Python to search this folder first.

If you get weird errors in development, saying something like:

```
$ python ./manage.py runserver
Traceback (most recent call last):
  File "./manage.py", line 8, in <module>
    from django.core.management import execute_from_command_line
ModuleNotFoundError: No module named 'django'

...

Traceback (most recent call last):
  File "./manage.py", line 17, in <module>
    "Couldn't import Django. Are you sure it's installed and "
ImportError: Couldn't import Django. Are you sure it's installed and available on your PYTHONPATH environment variable? Did you forget to activate a virtual environment?
```

You probably forgot to activate the Python virtual environment with `pipenv shell`.
Otherwise, try `make update` -> `make makemigrations` -> `make migrate`.

### Development

Once you've activated the Python environment, you can start working!

Run the server in the Vagrant environment with
```sh
make dev
```

which is effectively an alias for
```sh
HKNWEB_MODE=dev pipenv run python ./manage.py runserver 0.0.0.0:3000
```

Then the server will make the web site available through your web browser at `localhost:3000`.

Why `0.0.0.0`? If we make the server listen on `localhost:3000` for requests, it will only listen for connections from the virtual machine (itself, localhost), but your browser (Firefox, Chrome, Safari, IE heaven forbid) is not running in your virtual machine, so it will not be allowed to connect.

In order to access the admin interface of your website, run the command 
```sh
make createsuperuser
```

Follow the instructions to make your superuser and then in your browser, enter `localhost:3000/admin`. Log in to the admin page with the superuser you just created. Next, in the admin page, under `Authentication and Authorization/Groups`, add 2 new groups called `candidate` and `officer` (name them exactly as they appear here). Next, go to `Authentication and Authorization/Users`, and add the superuser you just created to both of those groups. Now, if you run the site and log in as your superuser, you should have access to the candidate portal and officer portal pages on the website.

In addition to creating the `candidate` and `officer` groups, they have to be assigned permissions too.

Permissions that are needed for the `candidate` group:
* candidate.view_announcement
* candidate.add_offchallenge
* candidate.view_offchallenge
* candidate.change_offchallenge (optional)
* candidate.add_bitbyteactivity
* auth.view_user
* events.view_event
* events.add_rsvp
* events.remove_rsvp

Permissions needed for `officers` (and `members`) groups:
* candidate.view_announcement
* candidate.add_offchallenge
* candidate.view_offchallenge
* candidate.change_offchallenge
* candidate.add_bitbyteactivity
* auth.view_user
* events.view_event
* events.add_rsvp
* events.remove_rsvp
* events.add_event
* events.change_event


## The Hard Way

You know what you are doing. Alternatively, you are willing to spend some extra time to learn what's going on.

### Dependencies

You will need the following system programs:

- Python 3+
- Sqlite3 (dev database)
- MySQL / MariaDB (production database)
- Optional: GnuPG (encrypted secrets access), only if you want to deploy

In addition, you will need [pipenv][pipenv], which you can install through the Python pip package manager:
```
pip3 install pipenv
```

As for *how* you install these system programs, this is up to you, but here are a few common OSs.

(NOTE: not guaranteed to work.)

#### Windows

Good luck. I'm serious, this is a pain, you're almost better off with the Vagrant (easy way). You'll need to install from the following websites:

- Python 3: https://www.python.org/downloads/windows/
- Sqlite: https://sqlite.org/download.html
- MySQL: https://dev.mysql.com/downloads/mysql/ (also grab the mysql connector)
- GnuPG: https://www.gpg4win.org/

#### Mac

I recommend [Homebrew][https://brew.sh/], a package manager for Mac OS. After installing it, run:

```sh
brew install python sqlite mariadb mariadb-connector-c gnupg pipenv
```

#### Linux

You're on your own. You know what you're doing. I will make one exception for Ubuntu:

```sh
sudo apt install build-essential python3 python3-dev python3-pip sqlite3 mariadb-client mariadb-server libmysqlclient-dev gnupg
```

### Instructions

### Database setup

You will need to manually setup MySQL / MariaDB, by creating a user and database for development.

Log into the SQL shell with:

```sh
mysql -u root -p
```

(My best guess? The root password is probably empty.)

Create the user 'hkn', accessible only from 'localhost':

```sql
MariaDB [(none)]> CREATE DATABASE hkn;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON hkn.* TO 'hkn'@'localhost' IDENTIFIED BY 'hknweb-dev';
```

(Hackers, take note: the production credentials are encrypted.)

Exit the shell with `exit`. (I can't remember.)

### Python setup

Developming hknweb requires pipenv, which will manage the Python virtualenv, selecting the correct Python version, and installing all dependencies.

On systems with sudo (root) privileges, you can run
```sh
pip install pipenv
```

For systems without sudo privileges, the following will work:
```sh
make setup
```

which will also install the Python dev environment (Python dependencies, a virtualenv). Without sudo privileges, you will need to add the binary location to your PATH variable. On Linux, this is ~/.local/bin, and on Windows, this is AppData\Roaming\Python\bin.

```sh
echo 'export PATH="$PATH:$HOME/.local/bin"' >> .bashrc
```

#### I don't trust you

If you're gunning it alone, and won't take no instructions from a Makefile, you can run:
```sh
pipenv --three
```

This will create a virtualenv, specifically with Python 3. If you want to see where it is located, run `pipenv venv`.

Install the Python dependencies (from the Pipfile) with:
```sh
pipenv install
```

Then you can access the virtualenv with:
```sh
pipenv shell
```

### Next steps

You're done! If everything works, you should be able to run
```sh
make dev
```

or even
```sh
make
```

which is effectively an alias for
```sh
HKNWEB_MODE=dev python ./manage.py runserver localhost:3000
```

Then the server will make the web site available through your web browser at `localhost:3000`.

[box-xenial64]: https://app.vagrantup.com/ubuntu/boxes/xenial64
[box-trusty64]: https://app.vagrantup.com/ubuntu/boxes/trusty64
[box-jessie64]: https://app.vagrantup.com/debian/boxes/jessie64
[git]: https://git-scm.com/
[github]: https://desktop.github.com/
[vagrant]: https://www.vagrantup.com/
[vbox]: https://www.virtualbox.org/wiki/Downloads
[pipenv]: https://pipenv.readthedocs.io/en/latest/