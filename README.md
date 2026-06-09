**phosh-hwcomposer-session**

greetd session integration for running phosh on FuriOS via the wlroots
hwcomposer backend (Android HWC2) with a Mali GPU.

Tested on Furiphone FLX1 (Dimensity 900, Mali-G68 MC4) running FuriOS.

*Installs*

* /usr/libexec/phrog-greetd-session-wrapper-drmadapter
* /usr/share/wayland-sessions/phosh-drmadapter.desktop
* ~/.config/systemd/user/mobi.phosh.Shell.service.d/drmadapter.conf

*Session architecture*

```
greetd
  phrog-greetd-session-wrapper-drmadapter
    phoc -C phoc.ini &   (hwcomposer, no -S, HYBRIS_EGLPLATFORM=hwcomposer)
    gnome-session --session=phosh
      mobi.phosh.Shell.service
        EGL_PLATFORM=wayland
        HYBRIS_EGLPLATFORM=drmadapter
```

*Logs*

* /tmp/phoc-hwc.log
* /tmp/gnome-session-hwc.log

*See also*

* https://github.com/D0gg0Man/libseat-hwcomposer-shim
* https://github.com/D0gg0Man/drm-mali
* https://github.com/FuriLabs/libdrm-hybris
