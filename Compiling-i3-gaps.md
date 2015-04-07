This is the list of packages needed to compile i3-gaps under different distributions so you don't have to spend time hunting down the required libraries:

## Fedora 21
libxcb-devel xcb-util-keysyms-devel xcb-util-devel xcb-util-wm-devel yajl-devel libXrandr-devel startup-notification-devel libev-devel xcb-util-cursor-devel libXinerama-devel libxkbcommon-x11-devel

Also, I will create a **Copr** repository for i3-gaps _stable_ - so stay tuned!

## Ubuntu 14.04 LTS
libxcb1-dev libxcb-keysyms1-dev libpango1.0-dev libxcb-util0-dev libxcb-icccm4-dev libyajl-dev libstartup-notification0-dev libxcb-randr0-dev libev-dev libxcb-cursor-dev libxcb-xinerama0-dev