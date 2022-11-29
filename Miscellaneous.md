## Deployment details
Deployment will be run using [fabric][fabric], a Python SSH task runner.

Since the Django `runserver` builtin server isn't actually a very good web server (it's designed
for one user, not hundreds), we use a different web server called [gunicorn][gunicorn] on the OCF.

Our deployment will be to the OCF's apphost server, https://apphost.ocf.berkeley.edu/.
The OCF's documentation for running apps can be found [here][ocf].


### Downloading

We download a *copy* of the code, from the Github master branch. This will allow us to control
which version of code to deploy, and restrict push access to core developers.

We should download a *copy*, and not simply `git pull`. This is because we want to allow rollbacks, and we don't
want rogue files laying around forever, and we want a controlled environment as much as possible.

### Setup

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

`<release symlink>` means that a website code timestamped folder is symlinked (similar to your conventional "shortcuts" or "alias") located inside `releases/`

### Reloading
Our website runs using [gunicorn][gunicorn], and is managed by systemd (see the [Ubuntu][ubuntu-systemd] docs). When we deploy a new version of the website, we have to restart it using systemd:

```sh
systemctl --user restart hknweb.service
```

This also means that when the OCF takes down their servers for maintenance, when they are turned on our website is also
turned on automatically.

This depends on two files, a `run` script in our repo and a systemd unit script on the apphost: `~/.config/systemd/user/hknweb.service`.

- `hknweb.service` describes how to run and restart our server
- `run` describes the actual `gunicorn` command to run an instance of our server

### systemd

`systemd`, short for 'system daemon', is the system and service manager on Debian. It is the first program loaded on startup, and it runs all other programs. Notably, it runs journald (logs), logind (login), networkd (networking), the shell (text-based, like bash, or graphical shells like GNOME / KDE / XFCE), and other background processes (services).

Most `systemd` control happens through `systemctl`, most often enabling / disabling / starting / stopping services:

```sh
sudo systemctl enable mysqld
```

The logs (debugging output) can be accessed through `journalctl`:
```sh
journalctl -e
```

The website is run as a systemd service unit, so that it is started on startup and automatically rebooted on crashes.

For more information, see the [Debian handbook on Unix services](https://www.debian.org/doc/manuals/debian-handbook/unix-services.en.html#sect.systemd).

### Supervisor (Gunicorn)

Gunicorn has a *green-thread worker* model. This means that it controls multiple *worker* processes to handle requests, from a single *master* process which distributes requests.

*Green threads*, or *m-to-n threads*, means that every process has its own *thread scheduler*, instead of using the OS (kernel) thread scheduler. The idea is that since we know what kind of task we need to do, I/O heavy web requests (which the OS can't assume), we can figure out how much CPU% to give to each task ourselves, and do so more efficiently.

More technically, it means that we map any *m* task threads to some *n* OS threads.

[gunicorn]: https://docs.djangoproject.com/en/2.1/howto/deployment/wsgi/gunicorn/
[fabric]: https://www.fabfile.org/
[fake]: https://github.com/bmuller/fake
[cap]: https://capistranorb.com/
[ocf]: https://www.ocf.berkeley.edu/docs/services/webapps/python/
[ubuntu-systemd]: https://wiki.ubuntu.com/systemd


## UI Design
Credits for the videos and slides go to Eric Paulos' Fall 2020 CS 160

Access CS 160 Lectures 2 and 7 here: https://drive.google.com/drive/folders/1F7Hp89Kc48oAi7vOcr8JPZPJ-GMJ2wkm 

### The Design Cycle
* Lecture 2: Start to 46:16, skip “Announcements” at the beginning
* Slides link: http://teaching.paulos.net/cs160_FL2020/lectures/cs160-fl20-02.pdf 

### Heuristic (Design Severity) Evaluation
* Lecture 7: 22:30 to end, but ignore User Testing
* Slides link: http://teaching.paulos.net/cs160_FL2020/lectures/cs160-fl20-07.pdf 

## Good SWE Practices

### Rubber Ducky Debugging
* Wikipedia Article Link: https://en.wikipedia.org/wiki/Rubber_duck_debugging
* Purpose: Force yourself to explain your code and why it works
* You don’t need a Rubber Duck
    * Any inanimate object

### Planning out your code
* Remember: Code is just a formalized language of Logic!
* Move away from code, make sure the Logic is right first!
* Use Paper Brainstorming (inspiration from writers)

    <img src="https://edm.com/.image/t_share/MTUzMjI3NDg5MjA2ODcxMDQ3/writers-block.jpg" width="300" />

#### Memory is Volatile
* **short-term memory** - process that involves remembering bits of data for just a few seconds
* More here: https://bebrainfit.com/short-term-memory-loss/

![](https://bebrainfit.com/wp-content/uploads/2020/03/memory-process.png)

#### Documenting your Code
* Inspiration from History:
    * We only remember the history written on paper
* Oral history is a game of telephone (e.g. lost languages)
* Helps with future officer cores iterations to know what has been done
* Helps you to know what needs to be done in English first before formal (Django) code

#### Consult with Others
* You are not alone!!!!!!
* There are other people to help you and talk to
* Do not be shy to reach out!

    <img src="https://sp-ao.shortpixel.ai/client/to_webp,q_glossy,ret_img,w_1080,h_675/https://loopward.com/wp-content/uploads/2021/06/socialize-with-the-right-people-1080x675.png" width="300" />

## Tools for Database Management
* PlantUML
    * Can make a link to different PlantUML cells to create flow charts / database relation diagrams
    * [Link here to a Coursey Survey PlantUML][cousesurvey-plantuml-example] (example only, potentially outdated)

[cousesurvey-plantuml-example]: http://www.plantuml.com/plantuml/uml/fLPVRzis47_dfpXuBwrHOSsmjQYH10tI10Yw3LlITuCMppPH_b79KsB3o7UVJc8fMLNWONk9nVjplxlVtP7v64a6ggqHMwqGIXrAWo9-rQwIGLemsY7jAmGVQEk584q6uThN8IB4EZpYFeAI95UI1UKMhHG2NMEtXzbD-pi36I693kBA6B1UeMbaEqAdWBOwGklVsOkY4FCoe2HKIqcmO00aRL7CwqfDY9-5g6JvLMuGPbUbL6Xr2SPlT2HTnXaSSaOFQ34IXZQdYBPHpVSeGnCjKj1k8m9-gtL0TV4brDWfbn5BqjwzPFJSLzmnSuz6iaEBSYnYm8x476okC9P1LySGyvBzsEmFwVO5-O9_uKdJ5bhL12xZ9INZT5zBhN9KEF_hywMuhYDv2njq69XDkFiavf-mae4iEcPsS3Y_RJou8wdfVqhBIPq_j04lUtbjLnY6cfkTj9N11RmwUtVr1ixUVU2_xz--WLy-_5gS_VRszR22EnSfr2NvhZSw7xcI_ZIiPheG7PTLq8-IECsLzmQb4mhNiZPqCGZKZhLsS9vqtxsQabGk_rLyFTc1FjkMcxKEaPPEsc5RhLRAu5XgvDXoF11jn4gNL0SMtbcvmLkDHdMAhNTDqCHsSe6VePL3agzRypbQgSq0vmbNbToCaFnwhSlJu-WyOUpFjpx0gjavNk1EjVPXGCkmjVqqjQtjsUNM9Ygcjq-kLk5VRztHRfT78ZWCzYaDx3bFzkKOCIQFnYuxZonFm3zWcNU_dDBqoMI4nSWoGGu7FvwOGtZKSd2yzmP76NDnRGBTw4_JcZVboFRY0cQ_trpF-X1fq4xtPf2XT0euBwPcbEhnaiEYL_TSJ9Evc2OvUmMElcXnisohbKANhWSER7aQ-sAUHPz_JZXqQQPRBKNqQvXzkPf17Hk_9cc5ExPjjWFrni5dx5upzkMbFxLcZColKg6AmwWkCNf71YOYZNOHVlJgbwrJzoIBOyjEFSdbA4Y67RMmg5yCa54Jp7XEMtSpLXm_x0_jVnkJpthITOzwPtRuR_CoccFkdQljCbAjq17le7OqlZC2nigxYCicigDfc___AWrswkyQOxvZlgK3b_pz-zGhEGnsBwcnwaQy_UH0YSK59DOdsSbmZLrAwMKU-zm8T_JInS6tm2C6GZL1qwqqaUcMReDBAtSTqrdzll5E5InWRRoa7s-bL5UX_9Ch3gbWaRoUYw0tMoeofO9TfiSbcLv2YlZJoZG87z6fsff_0000

## Servers

In the past we used our own server infrastructure, but currently the [OCF](https://ocf.berkeley.edu) hosts our website(s).
In particular, we manage three websites:
- https://hkn.eecs.berkeley.edu (the HKN website)
- https://prot-hkn.eecs.berkeley.edu (the HKN prot wiki)
- https://hivemind.eecs.berkeley.edu (an EECS lab computer status page)

We also have control of two domains for testing:
- https://hkn-eecs-berkeley-edu.dev-apphost.ocf.berkeley.edu (the Rails website)
- https://dev-hkn-eecs-berkeley-edu.dev-apphost.ocf.berkeley.edu (the Django website)

The OCF has excellent [staff documentation](https://www.ocf.berkeley.edu/docs/staff/) for their operations. Historically, some compserv officers have served as OCF staff, so we have close relations with the OCF.

The OCF handles server upkeep for our website. They install security updates, upgrade hardware, run backups (we make database backups as well), and keep the servers running, so we only have to make sure our website keeps running.


## Linux

![debian logo](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4a/Debian-OpenLogo.svg/182px-Debian-OpenLogo.svg.png)

The OCF runs on [Debian Linux](https://www.debian.org/doc/), a *distribution* of Linux focused on stability (never crashing). It is developed by over [a thousand people distributed across the world](https://www.debian.org/devel/people). Several other derivative distributions depend on its packages, notably [Ubuntu](https://www.ubuntu.com/) and [Kali Linux](https://www.kali.org/) (for security researchers).
