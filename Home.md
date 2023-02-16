Welcome! This is the *in-progress website redesign* for the [IEEE-Eta Kappa Nu (HKN)](https://hkn.ieee.org/) [University of California, Berkeley Mu Chapter](https://dev-hkn.eecs.berkeley.edu/), built with [Django](https://www.djangoproject.com/), [Django REST framework](https://www.django-rest-framework.org/), and [Vue.js](https://vuejs.org/).

- If you are **new to development**, check out the [Git tutorial](https://git-scm.com/docs/gittutorial).
- If you are **new to web development**, check out the [HTML](https://www.w3schools.com/html/) and [CSS](https://www.w3schools.com/css/) tutorials.
- If you are **new to Django**, check out the [Django tutorial](https://www.djangoproject.com/start/).
- If you are **new to hknweb**, check out the [Setup](#setup), [Development](#development), and [Layout](#layout) sections and the [[Contribution Procedure]] page.
- If you are **maintaining hknweb**, check out the [Deployment](#deployment) and [Production maintenance](#production-maintenance) sections and the [[Miscellaneous]] page.

For more information, contact compserv@hkn.eecs.berkeley.edu.


<details>
<summary><h3>Setup</h3></summary>

We use any `sh` shell e.g. `bash`, `zsh`, etc.

If `conda` is not already available, install [conda](https://docs.conda.io/projects/conda/en/stable/user-guide/install/index.html). If you're installing `conda` for the first time, we recommend `Miniconda` over `Anaconda`. If you want to keep your default version of python, run `conda config --set auto_activate_base false`.

```sh
# Once `conda` is installed
$ conda env create -f config/hknweb-dev.yml         # Create dev environment
$ conda activate hknweb-dev                         # Activate dev environment
$ python manage.py migrate                          # Initialize database
$ python manage.py init_permissions                 # Provision database with default permissions
```

</details>

<details>
<summary><h3>Development</h3></summary>

All commands we use are native to Django [link to available Django commands](https://docs.djangoproject.com/en/4.1/django-admin/#available-commands). If you haven't worked with Django before, checkout the [Django tutorial](https://docs.djangoproject.com/start/).

A few frequently used commands:
```sh
$ python manage.py makemigrations       # Create migrations files
$ python manage.py migrate              # Apply migrations files to database
$ python manage.py createsuperuser      # Create an admin super user to login as 
$ python manage.py runserver            # Run development server
$ coverage run                          # Run tests
$ coverage report                       # Report test coverage
$ black .                               # Apply file formatting
```

</details>

<details>
<summary><h3>Layout</h3></summary>

Where can I find what I'm looking for?

Path             | Description
---------------  | ------------
.github/workflows| Github actions config
config           | General non-python hknweb config files
keyrings/live    | [GPG](https://gnupg.org/) keyring, for authorizing access to encrypted secrets (Production Server Only)
LICENSE          | Legal license: open source, enforced by law
bbtest.txt.gpg 	 | [blackbox](https://github.com/StackExchange/blackbox) test file
fabfile.py       | Fabric deployment scripts
manage.py        | Django task runner
pyproject.toml   | Project maintenance config
run              | The production run script

</details>

<details>
<summary><h3>Production maintenance</h3></summary>

Here are a few handy commands for maintainers:
```bash
# SSH into prod
ssh hkn@apphost.ocf.berkeley.edu

# cd into hknweb production
cd hknweb/prod/current

# Activate prod environment
conda activate hknweb-prod

# Open a Django shell
python manage.py shell

# Open a Django direct SQL database interface
python manage.py dbshell

```

</details>

<details>
<summary><h3>Deployment</h3></summary>

Our deployment pipeline deploys from `compserv/master` to OCF servers using `fabfile.py`.

```bash
# Activate our dev environment
conda activate hknweb-dev

# Depending on your ssh setup, this may or may not work for you:
HKNWEB_MODE="prod" fab deploy

# If your SSH key to the apphost requires a password to unlock:
HKNWEB_MODE="prod" fab --prompt-for-passphrase deploy

# If you have no SSH key to the apphost (shame on you), and require password authentication:
HKNWEB_MODE="prod" fab --prompt-for-login-password deploy
```

## Rollback to Past Version
```bash
HKNWEB_MODE="prod" fab rollback --release <Timestamp of Folder>
```

where the `<Timestamp of Folder>` is the timestamp folder you want to rollback to in `~/hknweb/prod/releases/` (you don't need the full path, just the name of the specific folder inside the "releases" folder). 

</details>

# Credits
The documentation on this wiki is largely written by @jameszhu and @ochan1. Thanks for their efforts at making compserv renewable!
