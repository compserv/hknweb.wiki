Congratulations! You're now (also) a sysadmin!

## Duties

Sysadmins (system administrators) run computers and servers. Broadly speaking, your tasks are:
- Buy / sell hardware
- Install / update software (operating systems, applications, libraries)
- Server upkeep (keep the website running)
- Account management (add / remove users)
- Email list management (add / remove users from groups)
- Documentation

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

## Managed machines

Currently (Fall 2018), we only administer one computer, code-named *bridge*, the Windows desktop machine in the Soda office. *bridge* was generously donated to us by [Aaron Wong](https://www.linkedin.com/in/aarondanielwong/), an alumni of HKN.

Specs:

Part         | Model
------------ | -----
CPU          | AMD Ryzen 7 2700X
Motherboard  | Asus RoG Crosshair VI Hero
CPU Cooler   | Cooler Master Masterliquid ML240L RGB
RAM          | 2x8GB Corsair Vengeance RGB DDR4-3466 CL16
GPU          | MSI GeForce GTX 980Ti Gaming 6G
Power Supply | Seasonic Focus Plus SSR-850PX (850W, 80+ Platinum)
Case         | Fractal Design Meshify C

 For *bridge*, you need to keep Windows updated on security patches, and install any software requested by officers / members (bridge committee, in particular).

## Relevant documentation

### Linux

![debian logo](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4a/Debian-OpenLogo.svg/182px-Debian-OpenLogo.svg.png)

The OCF runs on [Debian Linux](https://www.debian.org/doc/), a *distribution* of Linux focused on stability (never crashing). It is developed by over [a thousand people distributed across the world](https://www.debian.org/devel/people). Several other derivative distributions depend on its packages, notably [Ubuntu](https://www.ubuntu.com/) and [Kali Linux](https://www.kali.org/) (for security researchers).

For experience with Linux, I recommend installing [Debian](https://www.debian.org/releases/stable/installmanual), [Ubuntu](https://help.ubuntu.com/community/Installation), or [Arch Linux](https://wiki.archlinux.org/index.php/Installation_guide) on your computer and using it for CS work. If you are (wisely) afraid of messing up your system, install it in a virtual machine, using something like [Virtualbox](http://virtualbox.org/).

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

For more information, see the [Debian handbook on Unix services]
(https://www.debian.org/doc/manuals/debian-handbook/unix-services.en.html#sect.systemd).
