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

### extrepo

Debian tool for additional external repo.

- https://manpages.debian.org/trixie/extrepo/extrepo.1p.en.html
- https://salsa.debian.org/extrepo-team/extrepo-data/-/tree/master/repos/debian?ref_type=heads

## dpkg

https://www.cyberciti.biz/faq/debian-ubuntu-linux-find-package-installed-updated-date/

## AppImage

- https://www.reddit.com/r/linux/comments/199w5vm/why_do_people_prefer_flatpaks_over_appimages/
- https://www.reddit.com/r/linux/comments/urlvao/why_do_a_lot_of_people_advocate_for_appimages/

## Snap

- loopback device

## Flatpak

https://flatpak.org/setup/

## Homebrew

- https://docs.brew.sh/Homebrew-on-Linux
- https://www.reddit.com/r/linux/comments/l0hrhe/maybe_homebrew_is_the_best_platform_independent/
- https://forums.linuxmint.com/viewtopic.php?t=378967