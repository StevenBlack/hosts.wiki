# Unbound
This wiki will be split in two, one for [linux](#linux) users and one for [Windows](#windows) users

# Linux
First you have to do the install of Unbound, and that can be done by the built-in package manager (apt, apt-get, yum etc)
But what would be better is to simply compile it your self by following this [guide](https://nlnetlabs.nl/documentation/unbound/howto-setup/). The rest of this guide is in reference from a Kubuntu 19.04 Disco.

# Linux file structure
The files and dirs of interest would be:

```
/etc/unbound/                     # Main config dir
/etc/unbound/unbound.conf         # Default config file
/etc/unbound/unbound.conf.d/      # Sub config dir for automatically include *.conf files
/etc/unbound/zones/               # Where we will put our files for blocking
/etc/unbound/zones/adblock.local  # Your own private rules
/etc/unbound/rpz.conf             # The place to add imported blocklist.
/var/lib/unbound/                 # Dir for imported hosts formated list to convert to rpz
/root/update_unbound.sh           # The import/update scripts to keep imported list up to date
```

Let's start with the worst possible to do in a linux, switch to root in your favorite terminal. default shortcut would be `alt+shift+t`

Next is switching to the root users with `sudu -s`

Install the Unbound in you preferred way and update the list above to fit yours.



# Windows

# About Unound

Unbound is a DNS recursor developed by NLnet Labs, who also have developed the NCD whick is used as root servers for the TLD .nl.

# Why this little wiki?
The idea is born in several ways, but from two more significance like the hosts files grows to be to big to be in the %path%/hosts files. Second this [thread](https://github.com/StevenBlack/hosts/issues/1057) started by [@tgy](https://github.com/tgy) and followed heavily by other like [@martii](https://github.com/Martii) and [@scriptTiger](https://github.com/ScriptTiger), shows that is could be a good idea to make simplified how to install and setup a very basic alternative to hosts-files and pi-hole which requires either a very powerful PC or a separate installation.

As I have found Unbound to be working well in simple setups on both `*nix` and `windows 10 Home` this might be a well alternative to refer to as the one "all round", which can be install on the default running computer in your household, which then will become the default DNS "server" you add to either the routers DHCP or better forced manually setup in every clients by hand.