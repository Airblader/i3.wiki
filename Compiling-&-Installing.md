# Important Note

Building i3-gaps from source is an advanced topic, and as such only users with appropriate knowledge should consider doing this. It is *not* a supported way just to install i3-gaps for everyday usage. If you are a regular user wanting to install i3-gaps, please refer to the [wiki](https://github.com/Airblader/i3/wiki).

Use any of these instructions at your own caution. Questions regarding the compilation will only be supported in the following cases:

1. You are working on providing a package for i3-gaps on some distribution.
2. You are in need to build from source in order to debug an issue.
3. You have asked package maintainers in your distribution to create a package for i3-gaps and can link to this request.
4. There's an actual compilation failure caused by i3-gaps.

Issues opened on this topic which do not clearly fall into one of these categories will be closed. We believe in a community, and as such we believe that each distribution's community should provide proper packages for their users.

# Building

```
cd /path/where/you/want/the/repository

# clone the repository
git clone https://www.github.com/Airblader/i3 i3-gaps
cd i3-gaps

# compile & install
autoreconf --force --install
rm -rf build/
mkdir -p build && cd build/

# Disabling sanitizers is important for release versions!
# The prefix and sysconfdir are, obviously, dependent on the distribution.
../configure --prefix=/usr --sysconfdir=/etc --disable-sanitizers
make
sudo make install
```

If you haven't installed i3 before, you will likely get compilation errors due to missing packages. To solve that, install all required dependencies as listed in the section below and rerun `make && sudo make install`.

# Dependencies

This is a list of packages needed to compile i3-gaps for different distributions. If you find that anything else is needed, please edit this page accordingly. Please note that i3-gaps does not add any dependencies to i3, so the packages listed here are the same needed to install i3 itself.

## Arch

### Community

i3-gaps is also available from the official Arch Community Repository as [i3-gaps](https://www.archlinux.org/packages/community/x86_64/i3-gaps/).

### AUR

The development version of i3-gaps is available from the AUR as [i3-gaps-next-git](https://aur.archlinux.org/packages/i3-gaps-next-git/). Please refer to the package's dependencies if you explicitly want to know the dependencies.

## Manjaro

Manjaro has a dedicated i3-gaps package provided by the Manjaro-i3 community spin. Of course you can also use the AUR packages mentioned above.

## NixOS

Starting with NixOS 16.09, you can configure i3-gaps as default window manager in your `/etc/nixos/configuration.nix`:

NixOS 16.09:
```
services.xserver.windowManager = {
  i3-gaps.enable = true;
  default = "i3-gaps";
};
```

NixOS unstable/master:
```
services.xserver.windowManager = {
  i3 = {
    enable = true;
    package = pkgs.i3-gaps;
  };
  default = "i3";
};
```
## Fedora 

### 28-29
i3gaps is available as community repo on [copr](https://copr.fedorainfracloud.org/coprs/gregw/i3desktop/)

### 22 +
```
libxcb-devel xcb-util-keysyms-devel xcb-util-devel xcb-util-wm-devel xcb-util-xrm-devel yajl-devel libXrandr-devel startup-notification-devel libev-devel xcb-util-cursor-devel libXinerama-devel libxkbcommon-devel libxkbcommon-x11-devel pcre-devel pango-devel git gcc automake
```

## Ubuntu 

### 14.04 - 16.04

```
libxcb1-dev libxcb-keysyms1-dev libpango1.0-dev \
libxcb-util0-dev libxcb-icccm4-dev libyajl-dev \
libstartup-notification0-dev libxcb-randr0-dev \
libev-dev libxcb-cursor-dev libxcb-xinerama0-dev \
libxcb-xkb-dev libxkbcommon-dev libxkbcommon-x11-dev \
autoconf libxcb-xrm-dev
```

You will also need libxcb-xrm-dev from a PPA

```shell-script
sudo add-apt-repository ppa:aguignard/ppa
sudo apt-get update
sudo apt-get install libxcb-xrm-dev
```

### 16.10 +

```Shell
libxcb1-dev libxcb-keysyms1-dev libpango1.0-dev \
libxcb-util0-dev libxcb-icccm4-dev libyajl-dev \
libstartup-notification0-dev libxcb-randr0-dev \
libev-dev libxcb-cursor-dev libxcb-xinerama0-dev \
libxcb-xkb-dev libxkbcommon-dev libxkbcommon-x11-dev \
autoconf libxcb-xrm0 libxcb-xrm-dev automake libxcb-shape0-dev
```

## Debian Stretch

```
gcc make dh-autoreconf libxcb-keysyms1-dev libpango1.0-dev libxcb-util0-dev xcb libxcb1-dev libxcb-icccm4-dev libyajl-dev libev-dev libxcb-xkb-dev libxcb-cursor-dev libxkbcommon-dev libxcb-xinerama0-dev libxkbcommon-x11-dev libstartup-notification0-dev libxcb-randr0-dev libxcb-xrm0 libxcb-xrm-dev libxcb-shape0-dev
```

## Solus

```
libxcb-devel libxkbcommon-devel xcb-util-keysyms xcb-util-keysyms-devel xcb-util-devel xcb-util-wm-devel xcb-util-xrm-devel yajl-devel libev-devel xcb-util-cursor-devel libpcre-devel libxrandr-devel libxinerama-devel libxkbcommon-devel libstartup-notification-devel libcairo-devel pango-devel git gcc automake
```

## OpenSUSE 

### Leap 
i3-gaps is available on [OBS](https://software.opensuse.org/package/i3-gaps), select your version and click on show unstable packages
### Tumbleweed 
i3-gaps is available in the official repo

## Gentoo
`emerge i3-gaps`

whit both source i3-gaps will replace i3 if already installed