# AltimatOS - Design and Features

This wiki page covers the design and features of the AltimatOS Linux-based operating system.

### Table of Contents:
1. [Principles](#principles)
   1. [Desktop Focused](#desktop-focused)
   1. [Ease of Use](#ease-of-use)
   1. [Breaking with Tradition](#breaking-with-tradition-where-it-makes-sense)
1. [Features](#features)

## Principles

AltimatOS is a non-traditional Linux-based operating system that adheres to the following design principles:

1. Desktop Focused (for now)
1. Ease of Use
1. Breaking With Tradition, Where it Makes Sense

### Desktop Focused

The **"Desktop Focused"** principle means that AltimatOS is not intended, for now, as a server or mobile operating system. The design of AltimatOS heavily favours support for desktop computing, and where possible, notebook or laptop computer systems.

This also means that modern hardware will be favoured over hardware that is no longer shipped with computing systems as of 2019, and as such will dictate not supporting non-EFI compliant bootup, nor laptop hardware such as PCMCIA.

### Ease of Use

The **"Ease of Use"** principle means that AltimatOS will have graphical tooling for the most common desktop oriented system configuration tasks, but will also allow configuration management tooling the ability to enforce settings in the OS to allow AltimatOS' use in enterprise environments.

### Breaking With Tradition, Where it Makes Sense

The **"Breaking With Tradition, Where it Makes Sense"** principle means that AltimatOS will, at-times, deviate from how the system is organised or functions compared to other Linux distributions.

For example, most Linux distributions adhere to the [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html). AltimatOS, however, will not. The file system layout will more closely resemble Apple's macOS or Microsoft Windows desktop operating systems to ease end-user understanding of where components that make up applications or systems software resides on disk.

While tradition will be bucked in certain cases, other areas of AltimatOS will utilize traditional tooling, such as using many of the traditional GNU Foundation tools for the system's command line.

## Features

AltimatOS will have the following features:

- RPM-based, using the `apt-rpm` dependency manager for system software management
- Applications, such as FireFox, Chrome, etc., will use either AppImages or FlatPak packages instead of being bundled directly into AltimatOS
  - An App Store-like application will allow users to add and remove software
  - Discourage the use of downloading applications directly from third-parties
- CinC built-in
  - OS Configuration tools will leverage CinC via overrides that allow the configuration code to set the OS settings
  - Allow easy reconfiguration of computer to use a centralized configuration management server
- Adhere to an altered filesystem hierarchy layout, as discussed [here](wiki/Filesystem-Hierarchy.md)
- Only support UEFI boot so that in the future, Secure Boot will be the default, and required way to boot AltimatOS
- Utiliitze modern systems tools:
  - For now, use all components that ship with SystemD
    - Eventually replace components that are designed and promoted by AltimatOS' development team
    - Instead of GRUB, use `systemd-boot`
    - Instead of other networking tools, use `systemd-networkd`
    - Instead of the normal GLibC DNS resolver, use `systemd-resolved`
    - Instead of the `chrony` time sync daemon, use `systemd-timesyncd`
    - Instead of using `cron` for timer/batch tasks, use systemd's timer functionality
    - Instead of using the `/etc/fstab` for defining mountable filesystems, use systemd's mount unit functionality
    - Use `systemd-coredump` for managing application coredumps
    - Enable `systemd-storagetm` functionality if requested at boot
- By default, traditional TTY terminal consoles will not be enabled, as they are not needed in a typical end-user desktop or laptop system
- UFW will be used for management of the system's firewall
- KDE Plasma is the only desktop shipped with AltimatOS as part of the system software
- Local user accounts are managed through a local LDAP and Kerberos server, allowing for better local security and the ability to migrate from local to enterprise accounts if the machine is joined to an enterprise identity provider like Microsoft's Active Directory or the open source FreeIPA identity management services
  - To unify the authentication layer, use the SSSD service to manage authentication
- Use the ZSH shell by default for all interactive accounts, including the System Administrator (root) account
- Lock the System Administrator (root) account by default and encourage the use of sudo access for command line administrative tools, and policykit rules for all graphical administrative tools
- Establish two different tiers of interactive users: Power Users and Standard Users
  - Power Users are automatically allowed to use the sudo command, and are configured not to require authentication of policykit managed graphical administrative tools
  - Standard Users are not authorized for use of the sudo command by default, and also are required to authenticate as a privileged Power User or Administrator to use graphical administrative tools
- Use Wayland by default instead of X11
- Hide away as much of the underlying operating system console output as possible
  - By default all non-fatal kernel messages are hidden, etc.
- Offer easy file sharing via SMB for the local network
  - Default shares can be easily enabled for admin$ and system$ sharing
  - When enabled, also shares out /Users hierarchy
  - Discourage the use of NFS and AppleTalk
- Offer easy bluetooth file sharing via AppleDrop styled tools
- Offer easy media content sharing with or without a required password on the local network
  - Registers by default with the avahi mDNS provider for ease of discovery
- Offer easy remote desktop sharing with the abillity to restrict whom can login via users or groups
  - Uses RDP to allow sharing the graphical desktop to remote users
- Offer easy remote administration via SSH with the ability to restrict whom can login via users or groups
- Install system network discovery tools and offer easy configuration
  - wsdd (Windows Networking)
  - avahi (macOS Rendevous discovery)
- Enable auto-mounting of local usb storage devices
- Chromium will be the default web browser