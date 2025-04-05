## APT

- old versions (need to check whether it occurs on newer distro too)
- transitional package to snap

```
# Ubuntu 22.04
$ apt show chromium-browser
Package: chromium-browser
Version: 1:85.0.4183.83-0ubuntu2.22.04.1
Priority: optional
Section: universe/web
Origin: Ubuntu
Maintainer: Ubuntu Developers <ubuntu-devel-discuss@lists.ubuntu.com>
Bugs: https://bugs.launchpad.net/ubuntu/+filebug
Installed-Size: 165 kB
Provides: gnome-www-browser, www-browser, x-www-browser
Pre-Depends: debconf, snapd
Depends: debconf (>= 0.5) | debconf-2.0
Homepage: https://chromium.googlesource.com/chromium/src/
Task: xubuntu-desktop, ubuntustudio-photography
Download-Size: 49,2 kB
APT-Sources: http://id.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 Packages
Description: Transitional package - chromium-browser -> chromium snap
 This is a transitional dummy package. It can safely be removed.
 .
 chromium-browser is now replaced by the chromium snap.
```

## Snap

- loopback device

## Flatpak

https://flatpak.org/setup/