## Quickstart

All of the following commands should be done in the shell (after `pipenv shell`).

This requires **fabric**, a Python SSH task runner, to be installed and accessible.
As it is listed as a dev-dependency in the Pipfile, this can be installed with:
```sh
pipenv install --dev
```

Then, deploy a release with the following command in your Python virtualenv:

```sh
fab deploy
```

If your SSH key to the apphost requires a password to unlock, the `--prompt-for-passphrase` flag will allow you to input it:

```sh
fab --prompt-for-passphrase deploy
```

If you have no SSH key to the apphost (shame on you), and require password authentication, the `--prompt-for-login-password` will allow you input it:

```sh
fab --prompt-for-login-password deploy
```

The `prod` deploy config (in the fabfile) will fetch the `compserv/hknweb` repo's `master` branch over HTTPS, then extract it to a timestamped release folder under `~/hknweb/prod/releases`.

This means that, by default your commits **must be pushed to the compserv repo** before deploying. It does not copy the code from your computer.

> Note: this does not require SSH access to the Github repo, only SSH access to the apphost.

It is *highly recommended* that the [Travis CI job](https://travis-ci.org/compserv/hknweb/) be allowed to complete. This automatically sets up the latest commits on a brand-new Ubuntu 16.04 VM: installing dependencies, running SQL migrations, and running the Django system check (tests WIP). This offers confirmation (but not a guarantee) that the deployed code will run successfully.

## Custom deploys

If you are, for some reason, deploying from a different branch, then you should edit the `fabfile.py` `targets` dict to specify a new deploy target, by overriding the defaults just above it:

```py
targets = {
    'prod': {
        'deploy': {
            'name': 'prod',
            'branch': 'master',
        },
    },
    'custom-target': {
        'deploy': {
            'name': 'custom',
            'branch': 'my-branch',
            'repo_url': 'my-fork-url',
        },
    },
 }
```

Then modify the namespace configuration at the bottom to use your new target:
```py
ns.configure(configs['custom-target'])
```

TODO: make this a command-line selectable target.

## Details

Deployment will be run using [fabric][fabric], a Python SSH task runner.

Since the Django `runserver` builtin server isn't actually a very good web server (it's designed
for one user, not hundreds), we use a different web server called [gunicorn][gunicorn] on the OCF.

Our deployment will be to the OCF's apphost server, https://apphost.ocf.berkeley.edu/.
The OCF's documentation for running apps can be found [here][ocf].

Our public-facing domains are:
- Production: https://hkn.eecs.berkeley.edu
- Test: https://dev-hkn-eecs-berkeley-edu.dev-apphost.ocf.berkeley.edu/.

### Dependencies
Nothing! You should have already installed everything in [[setup|Setup]].

### Instructions
From the pipenv virtual environment, run the command:
```sh
fab -R <environment> -H hkn@apphost.ocf.berkeley.edu deploy
```

We will have two environments:
- `prod`: production, publicly visible, contains important user data
- `test`: testing, publicly visible, but may be wiped

We will push proposed changes to `test`, and finally to `prod` once the changes are confirmed working.

### Tasks
So what do we need to get deployment working?

#### Downloading

We download a *copy* of the code, from the Github master branch. This will allow us to control
which version of code to deploy, and restrict push access to core developers.

We should download a *copy*, and not simply `git pull`. This is because we want to allow rollbacks, and we don't
want rogue files laying around forever, and we want a controlled environment as much as possible.

#### Setup

The [fake][fake] README describes the deploy process in detail, which follows the [Capistrano][cap] model from Ruby:

> 1. Inside a deploy_path, create a releases, shared, and repo directory.
> 2. Clone a repository into the repo directory.
> 3. Extract a configurable branch into a subdirectory of the releases directory.
> 4. Symlink that subdirectory to a current folder in the deploy_path
> 5. Symlink shared files/folders in shared into current.

What this means is that the folder structure in the deploy server (apphost.ocf.berkeley.edu) should look like this:
```
~/hknweb/
    prod/
        current/ -> <release symlink>
        releases/
        shared/
        repo/
    test/
        current/ -> <release symlink>
        releases/
        shared/
        repo/
```

#### Reloading
Our website runs using [gunicorn][gunicorn], and is managed by systemd (see the [Ubuntu][ubuntu-systemd] and [Arch Linux][arch-systemd] docs). When we deploy a new version of the website, we have to restart it using systemd:

```sh
systemctl --user restart hknweb.service
```

This also means that when the OCF takes down their servers for maintenance, when they are turned on our website is also
turned on automatically.

This depends on two files, a `run` script in our repo and a systemd unit script on the apphost: `~/.config/systemd/user/hknweb.service`.

- `hknweb.service` describes how to run and restart our server
- `run` describes the actual `gunicorn` command to run an instance of our server

## Supervisor (Gunicorn)

Gunicorn has a *green-thread worker* model. This means that it controls multiple *worker* processes to handle requests, from a single *master* process which distributes requests.

*Green threads*, or *m-to-n threads*, means that every process has its own *thread scheduler*, instead of using the OS (kernel) thread scheduler. The idea is that since we know what kind of task we need to do, I/O heavy web requests (which the OS can't assume), we can figure out how much CPU% to give to each task ourselves, and do so more efficiently.

More technically, it means that we map any *m* task threads to some *n* OS threads.

[gunicorn]: https://docs.djangoproject.com/en/2.1/howto/deployment/wsgi/gunicorn/
[fabric]: https://www.fabfile.org/
[fake]: https://github.com/bmuller/fake
[cap]: https://capistranorb.com/
[ocf]: https://www.ocf.berkeley.edu/docs/services/webapps/python/
[ubuntu-systemd]: https://wiki.ubuntu.com/systemd
[arch-systemd]: https://wiki.archlinux.org/index.php/Systemd