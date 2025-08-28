# Notes on setting up Japanese fonts/input/etc. on CachyOS

## Japanese keyboard layout
```bash
sudo localectl set-keymap jp106
```

## Fonts
copy conf to ~/.config/fontconfig/fonts.conf
unzip fonts.zip

Install in settings, or move all to ~/.fonts/ and run fc-cache -fv

## Kana input (KDE6 Wayland assumed)
```bash
paru -S fcitx5 fcitx5-mozc fcitx5-configtool
```

KDE settings -> Keyboard -> Virtual Keyboard
- Select fcitx5

KDE settings -> Input Editor
- Add japanese input, move to top, fix system layout, remove US keyboard if desired, apply changes.
