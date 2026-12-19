# cachyos-compositor-settings

Shared defaults for Wayland desktops on CachyOS. The compositor starts the
graphical session and processes XDG autostart. UWSM and native sessions
such as `start-umbriel` can use the same entries.

## Dependencies

```sh
adw-gtk-theme bibata-cursor-theme gnome-keyring kanshi kitty noto-fonts \
  noto-fonts-emoji qt6ct xdg-desktop-portal xdg-desktop-portal-gtk xdg-terminal-exec
```

Install Noctalia with the shell preset. The Kitty and Fastfetch configuration
uses `ttf-jetbrains-mono-nerd` and `fastfetch`. Select the session manager and
file manager with the desktop preset. UWSM desktops can use `uwsm-app -T`.

## Repository tree

| File under [etc/skel/.config](etc/skel/.config/) | Purpose |
| --- | --- |
| [autostart](etc/skel/.config/autostart/) | Start Kanshi and Noctalia when their binaries are installed. Avoid duplicate compositor startup commands. |
| [Kanshi](etc/skel/.config/kanshi/config) | Prefer the native display mode. Leave placement and scale to the compositor. |
| [GTK 3](etc/skel/.config/gtk-3.0/settings.ini) and [GTK 4](etc/skel/.config/gtk-4.0/settings.ini) | Cursor and font settings |
| [Kitty](etc/skel/.config/kitty/kitty.conf) and [Fastfetch](etc/skel/.config/fastfetch/config.jsonc) | Terminal appearance and CachyOS system information |
| [UWSM](etc/skel/.config/uwsm/env.d/env) | Environment for UWSM sessions |
| [Portals](etc/skel/.config/xdg-desktop-portal/portals.conf) | GTK fallback. A desktop can ship its own `<desktop>-portals.conf`. |
| [Terminals](etc/skel/.config/xdg-terminals.list) | Fallback order for `xdg-terminal-exec` |
| [MIME associations](etc/skel/.config/mimeapps.list) | Thunar fallback for desktops without a desktop-specific file manager |

Use `<desktop>-mimeapps.list` and `<desktop>-xdg-terminals.list` in the
compositor preset for per-session defaults. Umbriel selects Luciole and Kitty
even when Thunar and Alacritty are installed.
