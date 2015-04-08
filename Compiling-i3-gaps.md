# Compile & Install

Please refer to the Dependencies section to see whether a package for i3-gaps is available for your distribution. If not, you can install i3-gaps as follows:

````
cd /path/where/you/want/the/repository
git clone git@github.com:Airblader/i3.git i3-gaps
cd i3-gaps
make
sudo make install
```

If you haven't installed i3 before, you will likely get compilation errors due to missing packages. To solve that, install all required dependencies as listed in the section below and rerun `make && sudo make install`.

# Dependencies

This is a list of packages needed to compile i3-gaps for different distributions. If you find that anything else is needed, please edit this page accordingly. Please note that i3-gaps does not add any dependencies to i3, so the packages listed here are the same needed to install i3 itself.

## Arch
i3-gaps is available from the AUR as [i3-gaps](https://aur.archlinux.org/packages/i3-gaps-git/) and [i3-gaps-next-git](https://aur.archlinux.org/packages/i3-gaps-next-git/). Please refer to the package's dependencies if you explicitly want to know the dependencies.

## Fedora 21

````
libxcb-devel xcb-util-keysyms-devel xcb-util-devel xcb-util-wm-devel yajl-devel libXrandr-devel startup-notification-devel libev-devel xcb-util-cursor-devel libXinerama-devel libxkbcommon-devel libxkbcommon-x11-devel
```

There is no Copr repository for i3-gaps yet, but there will be soon.

## Ubuntu (>= 14.04 LTS)

````
libxcb1-dev libxcb-keysyms1-dev libpango1.0-dev libxcb-util0-dev libxcb-icccm4-dev libyajl-dev libstartup-notification0-dev libxcb-randr0-dev libev-dev libxcb-cursor-dev libxcb-xinerama0-dev libxcb-xkb-dev libxkbcommon-dev libxkbcommon-x11-dev
```

## Other

If your distribution is not listed here, please simply try to compile i3-gaps. You will likely get errors for missing header files for which you can then figure out by which package they are provided. Alternatively, if your distribution has an i3 package, simply refer to its dependencies (or install it and then compile i3-gaps).