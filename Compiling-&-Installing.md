# Basics

Please refer to the Dependencies section to see whether a package for i3-gaps is available for your distribution. If not, you can install i3-gaps as follows:

````
cd /path/where/you/want/the/repository

# clone the repository
git clone https://www.github.com/Airblader/i3 i3-gaps
cd i3-gaps

# do this if you want the stable branch, skip it if you want the dev branch (gaps-next)
git checkout gaps && git pull

# compile & install
make
sudo make install
```

If you haven't installed i3 before, you will likely get compilation errors due to missing packages. To solve that, install all required dependencies as listed in the section below and rerun `make && sudo make install`.

# Dependencies

This is a list of packages needed to compile i3-gaps for different distributions. If you find that anything else is needed, please edit this page accordingly. Please note that i3-gaps does not add any dependencies to i3, so the packages listed here are the same needed to install i3 itself.

IMPORTANT NOTE: As of May 2016, i3 also relies on [xcb-util-xrm](https://github.com/Airblader/xcb-util-xrm) which is not yet available in most distributions. Once it is available in your distribution, please add the package name to the list(s) below. In the meantime, you might have to compile it from source.

## Arch
i3-gaps is available from the AUR as [i3-gaps-git](https://aur.archlinux.org/packages/i3-gaps-git/) and [i3-gaps-next-git](https://aur.archlinux.org/packages/i3-gaps-next-git/). Please refer to the package's dependencies if you explicitly want to know the dependencies.

## Manjaro

Manjaro has a dedicated i3-gaps package provided by the Manjaro-i3 community spin. Of course you can also use the AUR packages mentioned above.

## NixOS

Just configure i3-gaps as window manager in your `/etc/nixos/configuration.nix`:
```
services.xserver.windowManager = {
  i3-gaps.enable = true;
  default = "i3-gaps";
};
```
(Currently on [NixOS unstable](https://github.com/NixOS/nixpkgs/blob/master/nixos/modules/services/x11/window-managers/i3.nix) only)

## Fedora 22 - 24
````
libxcb-devel xcb-util-keysyms-devel xcb-util-devel xcb-util-wm-devel xcb-util-xrm-devel yajl-devel libXrandr-devel startup-notification-devel libev-devel xcb-util-cursor-devel libXinerama-devel libxkbcommon-devel libxkbcommon-x11-devel pcre-devel pango-devel git gcc
```

## Fedora 21

````
libxcb-devel xcb-util-keysyms-devel xcb-util-devel xcb-util-wm-devel yajl-devel libXrandr-devel startup-notification-devel libev-devel xcb-util-cursor-devel libXinerama-devel libxkbcommon-devel libxkbcommon-x11-devel
```

## Ubuntu (>= 14.04 LTS)

````
libxcb1-dev libxcb-keysyms1-dev libpango1.0-dev libxcb-util0-dev libxcb-icccm4-dev libyajl-dev libstartup-notification0-dev libxcb-randr0-dev libev-dev libxcb-cursor-dev libxcb-xinerama0-dev libxcb-xkb-dev libxkbcommon-dev libxkbcommon-x11-dev
```

## Debian Stretch

````
libxcb-keysyms1-dev libpango1.0-dev libxcb-util0-dev xcb libxcb1-dev libxcb-icccm4-dev libyajl-dev libev-dev libxcb-xkb-dev libxcb-cursor-dev libxkbcommon-dev libxcb-xinerama0-dev libxkbcommon-x11-dev libstartup-notification0-dev libxcb-randr0-dev libxcb-xrm-dev
```

## Other

If your distribution is not listed here, please simply try to compile i3-gaps. You will likely get errors for missing header files for which you can then figure out by which package they are provided. Alternatively, if your distribution has an i3 package, simply refer to its dependencies (or install it and then compile i3-gaps).